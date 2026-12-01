# 决定记录

本文件是本仓库的决策记录（ADR）合集。原先分散在 `docs/adr/` 的单篇文件已全部并入这里。

**编号永不复用**：代码注释里写着 `ADR-0013` 这类编号，改布局、合文档都不改号——
要查某条决定，先在这张表里按编号找对应小节。

- 现行决定（12 条）：**仍然约束当前代码**，见下面的索引与各小节。
- 历史决定（4 条）：已被取代、或已固化进代码与其它文档，只留结论，见文末「历史决定」。

状态行是唯一必须跟着代码更新的字段；正文里的模块路径、env 名、行号都是**当时的布局**，
别照着找文件（当前布局见 [`../CONTEXT.md`](../CONTEXT.md) 的「代码布局」）。

## 索引

| # | 决定 | 一句话 | 代码落点 |
|---|---|---|---|
| [0004](#adr-0004) | 静态服务身份 | 子 agent 用构建期铸的长效 token 跑，`custom` 的 Auth handler 对它免查库放行 | `shared/token.py`、`custom/middleware/auth.py` |
| [0005](#adr-0005) | spaces 经 run config 转发 | 子 agent 只拿到"本任务那一个 space"，权限收窄不在子 agent 里判 | `graphs/access/spaces.py`、`graphs/middleware/async_task_guard.py` |
| [0007](#adr-0007) | 子 agent 的流/状态经代理暴露 | 子线程属主是服务账号，浏览器读不到，所以带鉴权代理一次，不放开 ownership | `custom/api/tasks.py` |
| [0010](#adr-0010) | 事务性发件箱 + 单一分发者 | 结果投递只有一条写入路径：`pending → delivered` 单行条件 UPDATE 就是幂等键 | `custom/service/outbox_dispatcher.py`、`custom/api/delivery.py`、`graphs/middleware/async_task_guard.py` |
| [0011](#adr-0011) | 空间子 agent 动态化 | 一个 `domain_agent` 图服务所有 space，名单每次 run 现算，加空间不改代码 | `graphs/supervisor.py`、`graphs/space_agent.py`、`shared/knowledge/spec.py` |
| [0012](#adr-0012) | thread 配额取代派活上限 | 限的是"账号能有几个会话"（子线程计入所属主管），不是并发算力 | `custom/service/quota.py`、`custom/middleware/auth.py` |
| [0014](#adr-0014) | 不做 eval 的 HITL 审批 | 子任务只支持取消与状态通知；取消不占发件箱行、不唤醒主管 | `custom/api/tasks.py`、`graphs/middleware/async_task_guard.py` |
| [0016](#adr-0016) | 空间知识进 S3 | `okf.backend` 二选一，`s3` 读本地镜像（不重写 14 个 backend 方法） | `shared/knowledge/root.py`、`scripts/okf_{push,pull}_s3.py` |
| [0017](#adr-0017) | 本地 backend 一趟 scandir | 每次调用只 `resolve` 一次、`os.scandir` 枚举、不跟符号链接；`glob` 快 50×、`grep` 仍交给 ripgrep | `graphs/access/local_backend.py` |
| [0018](#adr-0018) | 不做自助注册 | 只有用户表为空时能建第一个账号（即超管，pg advisory 事务锁防并发），之后账号全由超管开 | `custom/api/account.py`、`custom/service/account.py` |
| [0019](#adr-0019) | 登录限流两层 | 账号连续 5 次失败锁 300 秒存库；IP 的失败次数进 Redis 滑动窗口（IP+账号 10 / IP 30，窗口 600s） | `custom/db/models.py`、`custom/service/login_limits.py`、`custom/api/account.py` |
| [0020](#adr-0020) | 上传重建：对象存储是唯一真相，读路径全走 Mirage | `uploads/<owner>/<thread>/` + `okf/` 两个前缀；每 run 新建一个 Mirage Workspace，可见性用 profile 白名单，不继承 `SandboxBackendProtocol`；上传仍 boto3 直写，台账只做归属与 `target_agent` | `graphs/access/mirage_backend.py`、`graphs/xlsx_agent.py`、`custom/api/uploads.py`、`custom/service/uploads.py`、`shared/session/upload_rule.py` |

### 按主题该读哪几篇

| 想了解 | 读 |
|---|---|
| 谁能看哪个 space、子 agent 拿到什么权限 | 0005 → 0004 → 0011 |
| 子任务结果怎么回到主管、为什么不会投两次 | 0010（+ 0014 讲"取消不是结果"） |
| 前端怎么看子任务进度、为什么不能直连 | 0007（+ 0014） |
| 空间知识放哪、多副本怎么读同一份 | 0016 |
| 上传文件放哪、agent 怎么读、谁能看见谁 | 0020 |
| 账号能开多少会话 | 0012 |
| 账号从哪来、为什么没有注册 | 0018 |
| 登录为什么会被锁、几次就锁、锁了谁能解 | 0019 |
| 部署成多副本要注意什么 | [`configuration.md`](./configuration.md) §3.1（原 ADR-0009） |

---

<a id="adr-0004"></a>

## ADR-0004 静态服务身份

**状态**：已实现。

### 决定

- deepagents 的 async subagent 通信只带构建期写死的 headers，不带终端用户 JWT（`runs.create` 只发 `thread_id`/`assistant_id`/`input`）。
- 因此给子 agent 一枚**构建期用 `JWT_SECRET` 铸造的长期静态 token**，身份固定为服务账号 `subagent_service`（`auth.service_identity` 可覆盖）。
- `custom/middleware/auth.py` 对该身份**免 DB 查询直接放行**：只读、不关联任何 Space。

### 理由

- per-user token 做不到：deepagents 按 `(url, headers)` 缓存 client，且 spec 构建期就固定。
- patch deepagents 转发用户身份升级即碎，也违反「只改 `custom/`、`graphs/`」的约束。

### 落点

`shared/token.py`、`custom/middleware/auth.py`。

### 已知问题

- token 泄露即可冒充服务账号读知识空间根（限于子 agent 图自身工具范围）；轮换靠改 `auth.service_identity` 或铸造逻辑。
- per-user 空间隔离不依赖此身份，见 ADR-0005。

<a id="adr-0005"></a>

## ADR-0005 spaces 经 run config 转发

**状态**：已实现。

### 决定

- 权威来源是主管 run 的 `configurable["langgraph_auth_user"].user_spaces`（服务端注入，客户端伪造不了）。
- deepagents 0.7 的 `start_async_task` 不带 config（AsyncSubAgent spec 无 config 字段），但 aegra 原样透传客户端 body 的 `config.configurable` 任意键。故在 `graphs/` 写自定义 middleware，用 `wrap_tool_call` 拦截 `start_async_task`，跳过 deepagents handler，自行用服务 token（ADR-0004）建 thread 并 `runs.create(..., config={"configurable": {"user_spaces": [主管当时的真实 spaces]}})`。
- 子 agent 图侧从 `configurable["user_spaces"]` 读允许集，**缺失即 fail-closed 空集**；文件访问由共享 `SpaceBackend` 单点兜底，只有绕过后端的 XLSX_TOOLS 在 tool 层校验。

### 理由

- spaces 写进任务描述文本会被 prompt injection 操纵（假隔离）。
- monkey-patch `_build_start_tool` 升级即碎。
- 服务账号拥有全部 spaces 等于把攻击面留给「诱导主管替你读别的空间」。

### 落点

`graphs/access/spaces.py`、`graphs/middleware/async_task_guard.py`。

### 已知问题

- 原文中「活动任务 ≥3 拒绝」的并发上限已被 ADR-0012 取代。

<a id="adr-0007"></a>

## ADR-0007 前端访问异步任务

**状态**：已实现。

### 决定

1. 子 agent 的流/状态走 `custom/` 带鉴权代理，**不放开 ownership**：`GET /custom/tasks/{task_id}`、`GET /custom/tasks/{task_id}/stream?parent_thread_id=...`。授权条件＝父线程属于当前用户（借原生接口 ownership 校验）**且**父 state 的 `async_tasks` 里确有该 `task_id`；通过后才用服务 token 读子线程、订阅子 run。服务 token 不下发浏览器。
2. 派活前向子 run 核实真实状态，**不信** state 里的 `async_tasks.status` 快照：`_start_sync`/`_astart` 先查一次子 run 真实 `status`，变化随本次 Command 落库；查询失败保持原状态、不阻断派活。

### 理由

- 子 run 在独立线程、属主是服务身份 `subagent_service`，用户直连原生流实测 `GET /threads/{子线程}/state` → 404 not_found（aegra 每个 thread 查询带 `user_id == user.identity` 过滤）。
- 放开 ownership 改动最小，但把「按用户隔离」换成「按调用链推导」，漏判即跨用户读数据，且要改 `src/`。
- 经 `runtime.stream_writer` 转发父流要改 deepagents 且父 run 多已结束；只轮询父 state 看不到中间输出。
- 走完成回写路径不经 check，实测出现 `async_tasks: {'d9eb5ea6': 'running'}` 而子 run 早已 success，僵尸占满名额导致派活被拒。

### 落点

`custom/api/tasks.py`、`graphs/middleware/async_task_guard.py`。

### 已知问题

- 核实逻辑有**三份**重复实现（`custom/api/tasks.py::_fresh_status` 与 `graphs/middleware/async_task_guard.py::_refreshed_sync`/`_refreshed_async`），口径一致但应收敛成一处。
- 前端多一跳，且必须带 `parent_thread_id`（它就是授权凭证）；代理是单次 Run 订阅，`update_async_task` 再跑会换 `run_id`，要重连；子 run 必须声明 `stream_mode=["messages","custom"]`（aegra 默认只产 `values`）才订得到 token 流。

<a id="adr-0010"></a>

## ADR-0010 任务投递幂等（事务性发件箱 + 单一分发者）

**状态**：已实现。

### 决定

三段式，取代旧的「认领表 + 时间窗口」。

1. **产生**：`finalize_run` 在同一事务插 `async_task_outbox`（`INSERT ... ON CONFLICT (task_id, run_id) DO NOTHING`）。不存结果正文（子 run 不流 `values`，`output` 是空字典），正文由投递方现查子线程。`interrupted` 不入账（取消或被顶掉这轮不完整）。
2. **分发**：只有 `custom/service/outbox_dispatcher.py` 开唤醒 run。每 1s `SELECT ... WHERE status='pending' AND next_attempt_at<=now() AND (lease_expires_at IS NULL OR lease_expires_at<now()) ORDER BY next_attempt_at FOR UPDATE SKIP LOCKED LIMIT 50` 领批并写 `lease_expires_at = now()+30s`，按 `parent_thread_id` 分组；每组 `SELECT thread FOR UPDATE` 锁线程行，有 pending/running run 则退避 2s 让路，否则建**一个**唤醒 run（input = 这批结果消息）并把行标 delivered。唤醒 run 用确定性 `run_id = uuid5(parent + 排序后的 (task,run))`，崩在「建 run 成功、未标 delivered」之间时重试撞主键，据此认定已建过。不依赖 Redis（Redis 只在 `executor.submit` 用到，挂了退避重试；旧版是「只试一次然后永久丢失」）。
3. **消费**：父 run 的 `AsyncTaskGuard.abefore_agent` 写 state 前先 `POST /custom/tasks/{id}/deliver-claim`，`UPDATE async_task_outbox SET status='delivered' WHERE task_id=:t AND run_id=:r AND status IN ('pending','failed') RETURNING task_id`。0 行＝别人已投，放弃；单行条件 UPDATE 即原子，一行一判，同批 N 个互不影响。写 state 失败则 DELETE 退回 pending。

claim 三种结果：`True` → 投；`False` → 跳过并把 `delivered_run_id` 写回 state（自校准，下次 O(1) 跳过）；`None`（服务不可达/超时、不知道）→ **不投**，行还在 pending，下一轮再试（误差只允许朝「晚」）。

### 理由

- 旧设计（`async_task_delivery` 认领表 + `_IN_FLIGHT_SECONDS=8` / `_STALE_SECONDS=15`）三个毛病：用时间窗口冒充状态；一张表干两件不相关的事（`(task_id, run_id)` 主键管幂等 vs `parent_thread_id + claimed_at` 管调度）→ 同一次 hook 里第 1 个任务认领后把同批后面全卡住，实测三个子 agent 几乎同时完成时漏投 1/3（日志 `task_delivery_skipped_claim`）；认领与投递不原子，「15 秒过期」是猜崩溃。
- 外部结论：Azure Idempotent Consumer 指出消息投递只能 at-least-once，正确做法是消费者侧持久去重键；Stripe 把幂等放在「写」这一层。
- **只有 `before_agent` 没有 `after_agent`**：run 结束时写进 state 的结果模型这一轮已答完、没机会转述（用户看到「答案 + 一张谁也解释不了的卡片」），且它一 ack 发件箱行就 `delivered`，分发者再不开唤醒 run，「模型能对结果说一句话」的机会被永久放弃。`check_async_task` 命中也要 ack（`_amark_checked` 记 `delivered_run_id` 并 ack），否则确定性重复。
- 不再扫 messages 找投递痕迹：`create_deep_agent` 默认挂 `SummarizationMiddleware`，`before_model` 用 `RemoveMessage(id=REMOVE_ALL_MESSAGES)` 重写历史会把卡片变成自然语言总结（前缀与 `task_id:` 都没了，会话越长越扫不到）；且扫描不分角色，`AIMessage` 也在 messages 里，模型复述一段带 `[Async subagent …`/`task_id:`/`run_id:` 的文本就被当成已投。
- 判重两层：发件箱行状态（跨进程跨 run 唯一真相）+ `delivered_run_id`（父 state 键控字段、随 checkpoint 走、兼本地缓存）。

### 落点

`custom/service/outbox_dispatcher.py`、`custom/api/delivery.py`、`custom/db/models.py`（`async_task_outbox`）、`graphs/middleware/async_task_guard.py`。

验收脚本：`scripts/check_task_delivery.py`（纯函数/单进程）、`scripts/check_outbox_multiprocess.py`（真服务 + 多 worker，需 `docker start redis6` + `uvicorn aegra_api.main:app --workers 2 --loop "asyncio:SelectorEventLoop"`）。

<a id="adr-0010-issues"></a>

### 已知问题

1. 超级用户 space 语义两套（`allowed_spaces()` 只读 `user_space` 表，`frontend_api._own_space_names()` 按 write 权限放行全部）→ is_super 但无 `user_space` 行时前端能看到全部 Space，主管算出 `specs = {}` → `Available types:` 空、`check_async_task` 不在工具表。
2. 唤醒 run 用「投递时」权限而非「派活时」（`_parent_user` 现查库）。
3. 发件箱不存正文，服务自调失败时卡片退化 `(no output)`（现查 `_child_summary`/`_summary_async`，5s 超时）。
4. 结果过长无上限（只 `task_result_long` 告警 >3000 字，不静默切）。
5. 分发者不知道父线程长期 busy（行长期 pending，晚到不丢）。
6. `_claim_batch` 无 `claimed_by` 列，极小窗口可能开两轮唤醒 run（已留 `shortcut:` 注释）。
7. ack 与 state 写入不同事务，kill -9/OOM 窗口内可能永久丢（已把慢 await 前置到 claim 之前、claim 后无 await，仍剩理论缺口）。
8. `failed` 行不再被分发者重试（guard 仍可抢）。
9. 用户手动 run 无幂等键（前端重复提交/多标签页）。
10. 子线程当父线程（嵌套派活）会缺 spaces（当前禁止嵌套）。
11. guard 的 spec 必须带 `headers`，401 与连不上一样归为 `None`。
12. HITL 等待期间结果一直 pending（`next_attempt_at` 每 2s 后移）。
13. claim 端点长期不可用时结果一直推迟（日志 `task_delivery_claim_undetermined`）。

<a id="adr-0011"></a>

## ADR-0011 空间子 agent 动态化

**状态**：已实现。

### 决定

- 一个 Space 就是一个领域子 agent，但**一份空间文件夹即子 agent**：prompt 与「何时派给我」都放在 `<space>/AGENT.md`（frontmatter `description` + 正文 prompt）。
- 子 agent 的图只有一个 `domain_agent`，space 经 run config 绑定；可用名单**每次 run 现算**（主管自己的 spaces → 各空间 AGENT.md 的 description）。
- 子 agent 名 = space 名原样（`cbam-reporting`，不做 `-`→`_`）；主管提示词不再列名单（`start_async_task` 工具描述由 `ASYNC_TASK_TOOL_DESCRIPTION.format(available_agents=…)` 已带 name + description）。
- 单一来源落在 `shared/knowledge/spec.py`（目录解析、AGENT.md 解析与兜底、脚手架、xlsx 探测），图工厂与 HTTP 路由都从那里取。

### 理由

- 内容跟文件夹走：prompt 正文就是「这个空间有哪些文档、先读哪份」，必须与文档一起改。放库里必然漂移，改一次 prompt 要发一次 SQL。兜底是 AGENT.md 缺失/无 description 时，description 退到正文首行、prompt 退到通用说明。
- 工厂图：名单依赖本次 run 的调用者，静态图只能 import 时定死；aegra 支持 1 参数 `config` 的工厂图且不缓存、按 run 重建（`graph_factory.py:184-208`），建图不查库（`allowed_spaces(config)` + 读 N 个 AGENT.md）。代价是 `create_deep_agent` 每次 run 重建一次（毫秒到几十毫秒）。
- 共用一图：`aegra.json` 启动时读，「每 space 一个 graph key」意味着加 space 要重启服务。

### 落点

`graphs/supervisor.py`（`domain_specs`）、`graphs/space_agent.py`、`shared/knowledge/spec.py`、`custom/api/spaces.py`。

### 已知问题

- run 中途新增的 space 要等下一次 run 才可选；一个 space 只能一个子 agent prompt，要两套行为得拆两个 space。
- 目前没有「编辑 prompt」的 HTTP 接口，改就改文件。
- **删 Space 的语义**：已派出任务保留当时授权的 space（spaces 在派活那一刻写进子 run config），新任务选不到它；投递侧无需特殊分支（guard 解析 spec 时 agent_name 不在当前名单，就借任一 spec 拼 url/headers 轮询子 run 取摘要，这些请求与 space 无关）。
- **权限**：建 space 原本就要 `write` 权限；`space.path` 改为由名字派生（POSIX 分隔），请求体的 `path` 只为老客户端兼容保留、不参与判定；`valid_space_name` 校验字母/数字/下划线/点/短横线、1–64 字符。

<a id="adr-0012"></a>

## ADR-0012 thread 配额取代派活上限

**状态**：已实现（2026-10-19 起删除 `MAX_ACTIVE_TASKS` 与进程内账本）。

### 决定

限的是「一个账号最多拥有 N 个会话（thread）」，子 agent 的线程也计入。

1. 派活时子线程建时带 metadata `owner_identity`（终端用户 identity）+ `parent_thread_id`。
2. `@auth.on.threads.create` 数 `metadata->>'owner_identity' = 调用者 AND metadata->>'parent_thread_id' IS NULL`（只数主管线程，否则建 1 主管 + 3 子被算成 4），超管不限。上限 `custom/service/quota.py::MAX_THREADS_PER_USER`（`config.yaml` 的 `quota.max_threads_per_user`，env `MAX_THREADS_PER_USER` 可覆盖）。
3. `@auth.on.threads.delete` 级联删子线程（先删 checkpoint 再删行，顺序不能反：先删行则 `adelete_thread` 一失败就留下永远找不到的孤儿 checkpoint）。

删掉：`graphs/limits.py` 整文件、`async_task_guard.py` 的 `_LEDGER`/`_LEDGER_LOCK`/`_active_count`/`_over_limit`/`_reserve`/`_settle`/`_start_args`/`_parent_key`、`graphs/prompts/__init__.py` 的 `{max_active_tasks}` 替换、`graphs/prompts/main.md` 的「同时最多 N 个后台任务」改为「可以同时派多个，它们在服务端排队执行」。

保留：`_refreshed_sync`/`_refreshed_async`（现服务于 `_deliver` 判断子任务是否已终态，不核实会漏投）、`spec_name()`。

### 理由

- 旧机制（并发名额账本，编号 ADR-0008 已删除）要判「读活跃数 → 判上限 → 占名额」原子，账本在进程内存里，多 worker 下降退化成 `N × MAX_ACTIVE_TASKS`。
- 新约束计数对象天然唯一（数据库 `thread` 表），跨进程准确；判在 HTTP 层 `@auth.on.threads.create`，超额 403 让用户自己删会话；算力由 worker 队列承接而非限额。

### 落点

`custom/service/quota.py`、`custom/middleware/auth.py`、`custom/db/repositories.py`。

### 已知问题

- 超额是硬拒 403；子 agent 算力不再有业务上限（worker 队列 `WORKER_COUNT × N_JOBS_PER_WORKER`，当前 2×10=20）。
- 配额不严格：count 与 insert 不在同一事务，aegra 在 handler 之后才 insert，毫秒内并发建 N 个可能多建几个，要严格得改 `src/`。
- 子线程仍属服务账号，前端看子 agent 输出必须经 `custom/api/` 代理（ADR-0007 不变）。
- 删会话连带删子线程 checkpoint 可能更慢；某子线程删失败则整次 500，但父线程仍在、可重试。
- 旧数据没有 `parent_thread_id` metadata 不会被级联删，需按 `user_id='subagent_service'` 找孤儿。

<a id="adr-0014"></a>

## ADR-0014 不做 eval 的 HITL 审批

**状态**：已实现（原设计的 HITL 审批链路整条不做了）。

### 决定

- **只做取消**：取消 = 主管用内置 `cancel_async_task`，用户在侧栏任务卡点「停止」→ `POST /custom/tasks/{tid}/cancel` 由后端以服务身份代理 `runs.cancel`。
- **不做**暂停/继续/审批。
- 崩溃通知 = `lease_reaper` 重试用尽时补写发件箱行（`status='error'`；此前只置 `runs.status=error`，主管永远等一个再也不会来的结果）。
- 状态通知 = 子 run 落 `cancelled` 时主管下一轮 `abefore_agent` 发 `[Async subagent 'x' was cancelled]`（不带 `Result:`，前端渲染成灰色状态条）。
- 三个关键决定：
  1. `interrupted` 在父 state 落成两个词：`interrupted_by='cancel'` → 父 state 写 `cancelled`；`interrupted_by='hitl'` → 写 `interrupted`。不映射会一个状态两个词、判重与通知按不同键算。
  2. 结果与状态走两条路各用各的判重键：结果走发件箱行 + claim（键 `delivered_run_id`）；状态直接写 state、无 channel（键 `notified_run_id`）。`_amark_checked` 只对结果记账（check 到 `cancelled` 不算已入上下文，没有内容可看）。
  3. 取消之后不主动唤醒主管（`interrupted` 不写发件箱行，主管在下一轮 `before_agent` 通过 `_refreshed_*` 看到 `cancelled`）。代价是用户不再说话主管就不知道——有意接受。
- 2026-10-25 复审维持「只做取消」：LangGraph 不能原地暂停（只能停 run、以后开 `input=None` 新 run，未完成那步重跑，省的是已完成的上下文重建不是全部重来）；真正代价在父 state（新 run 的 `run_id` 必须写回 `async_tasks[tid]`，否则投递/判重/`check_async_task` 全按旧 run_id 算，结果永远投不出来；今天没有任何代码从外部写父 state）；跑偏场景续跑是错的（用户停下来的典型理由是「它理解歪了」，该丢掉被污染上下文重派）。
- 本轮改动（无新状态、无新端点）：任务卡「停止」→「取消」；子任务状态映射收进 `shared/outbox.py::task_status_of_run`；前端代理不再把 `interrupted` 冒充成取消；取消后前端立刻拉一次真实状态。

### 理由

唯一的理由：**`eval` 没有需要保护的东西**。

- `eval` 沙箱是 QuickJS（`quickjs_rs`，导出只有 `Runtime`/`Context`/`JSError`，`langchain_quickjs/_repl.py` 没有 `open`/`socket`/`requests`）做不了文件与网络 IO。
- `ptc` 能调的 `XLSX_TOOLS = xlsx_info/xlsx_query/xlsx_search/xlsx_profile` 四个全只读；文件写 `FilesystemPermission(write, "/", deny)`；空间隔离只读。
- 审批只该用在退款/删数据/发邮件/改生产配置这类有真实影响的动作上。

### 落点

`custom/api/tasks.py`、`graphs/middleware/async_task_guard.py`。

### 已知问题

- 未来若放开写（`write_file` 或新增 `xlsx_write`）审批就是必需的，还要连带解决「两个子 agent 同时写同一个 Excel」「写前备份」「审计轨迹」，届时另起一条决定。

<a id="adr-0016"></a>

## ADR-0016 空间知识进对象存储，backend 由 env 二选一

**状态**：已实现（决定 2026-10-25，2026-10-26 复核代码后订正状态行）。

### 决定

1. 空间内容进 S3，前缀 `okf/<space>/...`；`graphs/okf/` 降级为开发副本与上传源。
2. `OKF_BACKEND` 二选一 `local`（缺省，直接读 `graphs/okf/`）| `s3`（读 S3 `okf/` 前缀的本地镜像，目录 `OKF_MIRROR_DIR` 缺省 `.cache/okf`，镜像缺失或 `OKF_MIRROR_TTL_SECONDS` 到期自动拉一次）。两条实现共用同一个 `SpaceBackend` 与同一套路径判定（`_check_read`/`_check_write`/内部驱逐前缀仍是单点），差别只在 `root_dir` 指向哪里。
3. **只读**（不变）：`SpaceObjectBackend` 的 `write_file`/`edit_file`/`delete` 一律拒绝，与 `permissions=[FilesystemPermission(operations=["write"], paths=["/"], mode="deny")]` 一致。
4. 两个脚本：`scripts/okf_push_s3.py`（graphs/okf → S3 okf/，幂等，大小相同跳过，`--dry-run`/`--prune`）、`scripts/okf_pull_s3.py`（S3 → 本地镜像，幂等，`knowledge_root()` 自动调）。

**布局变更**：2026-10 起本地数据目录从 `graphs/okf/` 移到仓库根 `knowledge/`（`okf.dir: knowledge`），正文里的 `graphs/okf/` 指同一处；S3 前缀仍是 `okf/`，不用重传。

### 理由

- 空间知识原在 `graphs/okf/<space>/`（145 K），由 `SpaceBackend` 继承 deepagents 的 `FilesystemBackend` 读，8 个 fs 工具全经它。两个问题：多副本不一致（本地盘挂载在多实例下每台看到不同内容）、上传的 xlsx 无处安放（ADR-0015 把字节放进对象存储，空间这边还是盘，两套来源）。
- **为什么自己写**：deepagents 0.7.23 的 `backends/` 里没有 S3，PyPI 0.7.32 依赖里也没有 s3/boto，上游 PR #1913（remote backend）、#6325（BlobStorageMiddleware）均 closed 未合入；社区包 `deepagents-backends` 有 S3 实现但按「逐次 GET」设计，且我们要复用 `SpaceBackend` 的路径判定（访问控制的单点），自己写薄类更省。
- **决定变更（实现时）**：初稿写「手写一个 `BackendProtocol` 的只读 S3 实现」，实现时否掉——协议有 14 个方法（ls/read/grep/glob/write/edit/delete/upload/download + 各自 async 版），`ls` 的 virtual_mode 语义、`grep` 的 glob 契约、`read` 的分页与二进制判定都很细，重写正确性风险远大于收益，且任何偏差会**静默**改变 agent 行为（读到少一行、漏一个命中，没人会报错）；镜像方案换来同样性质（多副本看到同一份）且零语义风险。升级触发：空间大到不能整体镜像（~100 MB）或要求改完立即对所有副本生效。

### 落点

`shared/knowledge/root.py`（local 直读 / s3 拉本地镜像）、`scripts/okf_push_s3.py` 与 `scripts/okf_pull_s3.py`、`config.yaml` 的 `okf.backend`。

### 已知问题

- 多一个拉取步骤（s3 模式镜像不存在时第一次构图阻塞拉一次，或显式跑 pull 脚本；改了内容要重新拉或调 TTL）。
- 镜像占本地磁盘（145 K）且**不是**实时同步。
- `has_tables()`（决定装不装 xlsx 四件套）跟着镜像走，无需改代码。

被否决：保留 FilesystemBackend 靠同步盘（多副本不一致 + 多一个部署依赖）；引社区 deepagents-backends（判定单点裂成两处 + 依赖面大 aioboto3）；FUSE 挂载（Windows 无 FUSE 需 WinFsp，且把可靠 HTTP 层换成不可靠内核层）；彻底删 local（本地开发要跑 SeaweedFS 才能看文档）。

验证：`.venv/Scripts/python.exe scripts/okf_push_s3.py --dry-run` / `scripts/okf_push_s3.py` / `OKF_BACKEND=s3 .venv/Scripts/python.exe -m pytest tests/unit/test_space_backend.py -q`。

<a id="adr-0017"></a>

## ADR-0017 本地 backend 改成「一趟 scandir」，不再逐条 resolve

**状态**：已实现（2026-10-31）；**接入状态：暂不接生产**——`graphs/access/backend.py` 的 `SpaceBackend` 与 `graphs/supervisor.py` 保持原样，本类目前只被基准脚本与 `tests/unit/test_local_backend.py` 使用。启用最省事的一步是让 `SpaceBackend` 继承 `LocalBackend`（ACL 逻辑不动），代价是多一层继承。

### 决定

1. `LocalBackend` 是 `FilesystemBackend` 子类，**只覆盖同步方法**（`BackendProtocol` 的 als/aread/aglob/awrite/aedit/adelete 默认都是 `asyncio.to_thread(同步方法)`，deepagents 0.7.23 里只有 `agrep` 有异步特化，因为它要跑 ripgrep 子进程）。
2. 每次调用**只 resolve 一次**（`_resolve_path` 一次，保留父类越界判定含 `..` 与根外路径），之后纯 `os.scandir` + 显式栈 DFS；`entry.is_dir(follow_symlinks=False)`/`entry.stat(follow_symlinks=False)` 读目录枚举时已拿到的数据不再触发新 syscall；虚拟路径用 `_prefix_of(fs_path)` 拿一次目录前缀 + `_display(rel)` 拼 `/xxx`，不再逐条 `relative_to`。glob 语义完全复用父类 `compile_grep_include_glob(pattern)`（裸模式匹配 basename、含 `/` 匹配相对路径、`..` 报错），只换遍历方式，保留 `glob_timeout` 预算截断。
3. **不跟随符号链接**（`is_symlink()` 为真直接跳过）——不只安全，父类逐条 `resolve()` 会把 `/link.md` 透明成 `/a.md`，同一文件在 ls/glob 出现两次（实测），本类结果更干净。
4. `grep` 一行不改继续用父类 ripgrep（基准三档 fs ≈ space ≈ local，L 档 350 ms/1020 命中，远快于 Mirage 13.4 s，ripgrep 已是天花板）。
5. 默认**只读** `allow_write=False`（write/edit/delete/upload_files 一律返回 `read-only local backend: … rejected`；需要可写时显式 `LocalBackend(root, allow_write=True)`，此时委托父类）。
6. 越界与二进制从异常改成错误字符串——父类 `_resolve_path` 越界/`..` 抛 `ValueError` 而父类 ls/read/glob 只 catch `(OSError, RuntimeError)` → 异常冒泡到中间件；本类三入口补 catch `ValueError` 返回 `Error reading file '/../etc/passwd': Path traversal not allowed`。父类 `_get_file_type` 把 `.xlsx` 判成 text，read 拿到 GBK 字节抛 `UnicodeDecodeError`，本类改为 utf-8 解码失败或前 8 KiB 含 NUL → 返回 `File '…' is binary (N bytes, …); read() only returns UTF-8 text — use a dedicated tool (e.g. read_xlsx) instead`。
7. read 先 `stat` 拿 size（顺带 `max_read_bytes` 上限）再 `handle.read(size)`——第一版写 `handle.read(max_read_bytes + 1)`（32 MB+1），CPython 会分配 32 MB 缓冲 + 一次大尺寸 IO，把 1.5 KB 的读从 0.02 ms 拖到 5.7 ms（比父类慢 20 倍）。

### 理由

2026-10-31 backend 基准（fs/space/mirage-ram/mirage-redis，S=25/M=1020/L=10040 文件，独立进程，warmup 3 + N 30）暴露：本地臂 `glob` 是全场最慢一环——L 档 `glob(**/*.md)` 3.86 s、`glob(**/*)` 3.94 s，比 Mirage 2.45 s 还慢 1.5 倍。cProfile（5 s 样本）热点：`nt._getfinalpathname` 36998 次 2.06 s（41%）、`Path.relative_to` 28343 次 0.86 s、`Path.is_file` 9844、`Path.stat` 9249。`FilesystemBackend` 每条目走两次 `Path.resolve()` 做「不许越界」校验——慢的不是磁盘（裸 `rglob('*')` 遍历同量 10759 条目 52.8 ms，`os.scandir` 手写 24.1 ms，`rg --files` 29.4 ms），是每条约 0.14 ms 的安全校验。

拿到（L 档 p50 对 FilesystemBackend）：`glob **/*.md` 184.18→3.74 ms（0.02×，49×）、`glob **/*` 3770.93→72.24 ms（0.02×，52×）、`grep` 34.72→35.50 ms（1.02×）、`read` 0.47→0.46 ms（0.98×）、冷启动 6.1→1.1 ms（0.18×）、工具层 `ls` 26.07→0.67 ms（0.03×）、工具层 `glob` 25.98→0.91 ms（0.04×）。

被否决：直接改 deepagents 的 `FilesystemBackend`（上游行为受 virtual_mode 兼容性约束，fork 后每次升级要重新对账）；`rg --files` + 自己匹配（每调用多一进程 20–30 ms，S 档 25 文件反而更慢，且 rg 匹配语义与 deepagents matcher 不一致）；缓存目录树 + mtime 失效（要处理失效竞态与内存上限，收益只有 ms 级）；换 Mirage（基准已否定：grep 慢 19–38×、delete 未实现、glob 虽快于 fs 仍比本类慢 33×）。

### 落点

`graphs/access/local_backend.py`（`LocalBackend`）、`tests/unit/test_local_backend.py`。

### 已知问题

- 符号链接不再可见（含指向根内的链接）。
- 目录项 `modified_at` 取自 scandir 枚举快照，NTFS 延迟刷新目录时间戳，与 `Path.stat()` 可能差几百微秒（测试里只对文件比时间戳）。
- 仍是虚拟路径语义（`virtual_mode=False` 时回落父类绝对路径）。
- 哪天直接对 S3 做 glob，这里的 scandir 假设不成立。

验证：`pytest tests/unit/test_local_backend.py -q`（28 passed）、`pytest tests/unit/test_layout.py tests/unit/test_xlsx_scope.py -q`；基准脚本在系统 temp（`bench.py run --arm local --ds L --n 30`），不入库。

<a id="adr-0018"></a>

## ADR-0018 不做自助注册：首个账号即超级用户，之后由超管开号

**状态**：已实现（2026-11-18 起 `POST /custom/register` 删除）。

### 决定

只有用户表为空时（第一次访问）能建第一个账号，它自动是超级用户；之后所有账号由超管在界面创建/重置密码/删除。

1. **首访可建超管**（`custom/api/account.py`）：`GET /custom/first-run` → `{"first_run": count(user_tables) == 0}`（不鉴权，登录页要用）；`POST /custom/bootstrap` → 建 `is_super=True` 账号并直接返回 access token，用户表非空时 403 `{"detail": "系统已初始化，请直接登录"}`。「数用户 → 插入」必须原子，否则两个并发首访各数到 0 各建一个超管，用 `await session.execute(text("SELECT pg_advisory_xact_lock(:key)"), {"key": _BOOTSTRAP_LOCK_KEY})` 后再 count。锁是事务级的（commit/rollback 自动释放），锁键是常数 `0x41454752`，同库所有副本共用，要求 Postgres。
2. **超管开号**（`custom/api/account.py`）：`GET /custom/users`（列表）、`POST /custom/users`（`{identity, display_name, password, is_super}`）、`POST /custom/users/{identity}/password`（重置密码，没有找回密码流程）、`DELETE /custom/users/{identity}`（不能删自己）。全部要求 `permissions` 含 `write`（`require_super`），普通用户 403；分配空间仍走既有 `POST /custom/spaces/{name}/users`。
3. 规则：账号名 `^[A-Za-z0-9_]{3,20}$`，保留名 `subagent_service`（服务身份在 Auth handler 免查库放行，占用了就能绕过鉴权）与 `local`（run config 缺身份时的兜底）；显示名 ≤10 字（`user_tables.display_name` 是 `String(10)`）；密码 8–72 字节（bcrypt 5.x 对 >72 字节直接抛 `ValueError`，登录侧 catch 成「密码错误」而不是 500）。

### 理由

参考 yuxi 0.8.0 的 `POST /auth/initialize` + `check-first-run` + 用户管理，但**不做** OAuth/OIDC/CLI device code。旧自助注册三个毛病：任何能访问服务的人都能注册（服务通常直接暴露在内网/VPN，等于谁都能拿 read 权限：建会话、跑图、烧模型额度）；权限只按 `user_tables.is_super` 分而 `is_super` 只能直接改库 → 注册出来的人永远平级，没有「管理员」角色可落地；没有禁用/删除入口 → 账号只增不减，离职的人 token 到期前一直能用。「第一次访问建超管」是 yuxi 已验证形态：把「系统是否已初始化」当显式状态，初装由第一个访问者完成，之后这条路径永久关闭。

被否决：保留注册 + 邀请码（多一张表、多一套码的签发/过期）；保留注册 + 首个注册者自动超管（与 bootstrap 等价但把「抢注」窗口留着）；接入 OAuth/OIDC（用户明确不要）。

### 落点

`custom/api/account.py`、`custom/service/account.py`。

### 已知问题

- **没有找回密码**（忘了只能另一个超管重置；只剩一个超管又忘了就得直接改库）。
- **删账号不清理该用户的 thread/checkpoint**（`thread` 表没有指向 `user_tables` 的 FK；行还在、checkpoint 还在，只是没人能再看到，按属主过滤，要清理得手工）。
- **没有登录限速**（密码错误只返回统一 401，不锁账号，真要防爆破得在反向代理层做——ADR-0019 补上了限流）。
- **`first_run` 泄露「系统是否已初始化」**（登录页必须知道，接受）。

前端：登录页先查 `GET /custom/first-run`，true 显示「初始化超级用户」表单、false 显示登录表单，初始化成功直接进主界面（后端返回 token）；超管界面在 `SidePanel.vue` 的「用户」tab（普通用户看不到）。

<a id="adr-0019"></a>

## ADR-0019 登录限流：账号级锁定 + IP 滑动窗口

**状态**：已实现（2026-11-18 起 `POST /custom/login` 两层限流）。

### 决定

- **账号连续 5 次失败锁 300 秒**（`403`），**同一 IP 的失败次数进 Redis 滑动窗口**（`IP+账号` 10 次、`IP` 30 次，窗口 600 秒，`429`）。规格照抄 yuxi 0.8.0 的 `login_limits.py` + `UserTables` 锁定字段。
- **账号维度状态落库**（跨副本、跨重启共享），**IP 维度计数落 Redis**（滑动窗口，跨副本共享）；两道阈值故意不同（5 vs 10）：正常用户先撞到「账号被锁定 N 秒」这个明确提示，而不是含混的「太频繁」。

机制：

1. **账号级锁定**（`custom/db/models.py`，`user_tables` 三列：`login_failed_count` int not null default 0、`last_failed_login` timestamptz、`login_locked_until` timestamptz）。常量 `MAX_LOGIN_FAILED_ATTEMPTS = 5`、`LOGIN_LOCK_DURATION_SECONDS = 300`；状态机是 `UserTables` 上的方法（`increment_failed_login` / `is_login_locked` / `lock_remaining_seconds` / `reset_failed_login`），路由只负责编排。达到阈值时把 `login_locked_until` 设成「这次失败 + 300s」，锁定期间**不验密码**（否则锁定只是给爆破加延迟，攻击者照样能从响应读出密码对不对）；锁定**过期后先清零再验密码**（否则解锁后第一次失误会立刻重新锁上）；成功登录清零且只在计数非 0 时写库；账号不存在也记一笔失败，且返回与密码错误完全相同的 `401 账号或密码错误`（错误文案与错误计数都不能成为账号枚举探针）。
2. **IP 滑动窗口**（`custom/service/login_limits.py`）两个 Redis zset（score = 失败时间戳）：`aegra:login-failure:ip:<ip>`、`aegra:login-failure:ipacct:sha1(<ip>|<账号>)`；拦截时 `Retry-After = 最早那笔失败 + 窗口 - now`（clamp 到 `[1, 600]`）；成功登录只清 `ipacct` 那一格——同 IP 下别人账号的失败记录必须留着，否则一个合法用户登录成功就能把攻击者的记录洗白；Redis 连不上时 **fail-open**（放行 + warning），限流是附加防线不能变成登录的单点故障，代价是 Redis 故障期间只剩账号锁定那一层。
3. **客户端 IP** 取 `X-Forwarded-For` 首段，没有则用 TCP 对端；**这是信任前提**：生产必须由反向代理覆盖/剥离客户端自带的 XFF，否则伪造一个头就能绕过 IP 维度；与访问日志用同一份取值规则。

响应契约：账号被锁定 → `403` + 头 `Retry-After`、`X-Lock-Remaining`（秒）+ body `{"error":"forbidden","message":"由于多次登录失败，账户已被锁定 N 秒","details":null}`；IP 窗口打满 → `429` + `Retry-After` + `{"error":"too_many_requests","message":"登录尝试过于频繁，请稍后再试","details":null}`；账号或密码错 → `401` + `{"detail":"账号或密码错误"}`（FastAPI 默认形状）。

### 理由

- 只有账号锁定挡不住「密码喷洒」（换账号名试，每个只失败 1 次）与「一个 IP 扫一片弱口令」；只有 IP 限流挡不住换 IP（代理池）盯一个账号。
- 被否决：只做账号锁定；只做 IP 限流；进程内计数 cachetools（多副本下阈值变成 5×副本数，重启即清零）；令牌桶 + 全局配额（登录不是稳态流量，滑动窗口「最近 N 秒失败次数」语义更贴需求）；验证码/强制 2FA（内网工具先不上，留给「真的被打过」之后）。

### 落点

`custom/db/models.py`、`custom/service/login_limits.py`、`custom/api/account.py`（迁移 `d4e5f6a7b8c9`）、前端 `web/src/api/client.ts` 与 `web/src/components/LoginView.vue`。

### 已知问题

- **没有按账号名的全局锁定**（换 IP 打同一账号靠「5 次就锁」那层跨 IP 生效）。
- **没有信任名单**（内网 NAT 出口共用 IP 时 30 次/IP 可能误伤同办公室的人，真遇到就调 `LOGIN_FAILURE_IP_MAX` 或让反代传真实客户端 IP）。
- Redis 掉了只剩账号锁定。
- **不做账号解锁接口**（超管改密码不解锁，锁的是登录尝试不是密码，等 300 秒自己解，急救直接改库 `login_locked_until = NULL`）。
- 限流计数不做审计日志，只有 structlog warning（Redis 故障时）。

**实现坑**：aegra 全局 `HTTPException` handler 重建 `JSONResponse` 但**丢掉 `exc.headers`**（`src/aegra_api/main.py` 的 `agent_protocol_exception_handler`），所以这两个响应不能 `raise HTTPException(headers=...)`，要直接 `return JSONResponse(..., headers=...)`（`custom/api/account.py` 的 `_rate_limited`）；浏览器要能读到这两个头，`aegra.json` 的 `http.cors.expose_headers` 必须显式列出（默认只暴露 `Content-Location, Location`）。`X-Lock-Remaining` 只是跟 yuxi 对齐的别名，前端只读标准 `Retry-After`。

<a id="adr-0020"></a>

## ADR-0020 上传重建：字节与读路径都可切，集群走 Mirage

**状态**：已实现（决定 2026-11-01）。取代已删的 ADR-0013（会话文件在 Store）与 ADR-0015 的 key 布局；`feat/unified-files-s3` 分支上的另一份 ADR-0017（与本仓库 ADR-0017 同号不同内容）不采用。

### 决定

1. **对象存储是唯一真相**，前缀只有两个：`okf/<space>/...`（沿用 ADR-0016）与 `uploads/<owner>/<thread>/<文件名>`。owner/thread 直接进 key 不摘要（这个前缀同时是 S3 mount 的 `key_prefix`，摘要会让人对不上号）；同名上传即覆盖（PUT 语义非版本链）。
2. **读路径只有一个实现**：每 run 新建一个 Mirage Workspace（`graphs/access/mirage_backend.py::build_workspace`）挂两个目录——`/` = `S3VFS(key_prefix="okf")`、`/uploads` = `S3VFS(key_prefix="uploads/<owner>/<thread>")`，`mode=MountMode.READ`，缓存/索引用 Redis（`mirage.redis_url`，空则进程内）。`MirageBackend` **只继承 `BackendProtocol`，不继承 `SandboxBackendProtocol`**（后者多出 execute/aexecute/id，deepagents 会把 `execute` 当工具交给模型＝把 shell 含 python3/js 解释器开给 agent；`__getattr__` 对这三个名字抛 `AttributeError` 兜底，其余属性透传 `LangchainWorkspace`）。Workspace 由 `run_scope` 挂在图的 `async with` 上，run 结束即关（`close_all_workspaces` 在进程退出时统一关）。
3. **可见性用 profile 不用代码判断**：每个 agent 一个具名 profile，`hide ["/"]` + `show ["/<自己的 space>", "/uploads"]`，主 agent 额外 `show ["/process.md"]`；未 show 的路径整个消失（`ls` 抛 `TypeError`、`read` 返回 `None`，适配层归一成空列表与「找不到文件: `/x`」）。**不能**写 inline `permissions`（Mirage 只允许 inline 加 ask/deny/hide，`show` 必须来自 profile，否则 `PolicyError: inline permissions may add ask and deny rules and hides, not show entries`）。
4. **台账只做归属与配额，读路径零查询**：`session_object(owner, thread, name)` 回答「这个会话里有哪些文件、该派给谁」，镜像直接按前缀列对象不查这张表；新增 `target_agent` 列存上传那一刻算好的投递目标（`shared/session/upload_rule.route_upload`：`<空间名>_xxx.xlsx` 且空间在授权内 → 该空间 agent；其余 xlsx 含越权前缀 → 通用 `xlsx` agent；md 等 → 主 agent），读路径不重算，避免上传者权限变化后同一份文件被换个 agent 处理；删会话靠外键 `ON DELETE CASCADE` 删行（`b8c9d0e1f2a3`），对象字节由 `scripts/reap_upload_orphans.py` 按「前缀没有台账行 + 对象超过 24h」清掉（不在删除事务里做网络 IO）。
5. **写路径仍是 boto3 直写**，Mirage 不参与：`POST /custom/uploads` → `blobs.put_stream`（边写边算 sha256，超限自己 abort 分片）→ upsert 台账行；顺序不可换（先字节后行，崩在中间只会多一个没人认领的对象，反过来会出现台账指向不存在的字节），行写失败时尽力把刚写的对象删掉让状态回到「两边都没有」。
6. **表格分析从主 agent 挪进子 agent**：主 agent 不再持有 xlsx 工具（看得见所有上传文件但不分析表格），命中失败或越权的表格一律派给通用 `xlsx` 子 agent（`graphs/xlsx_agent.py`，profile 只 `show /uploads`，工具 = `XLSX_TOOLS` + 量子解释器），空间 agent 保留自己空间的表格工具（`has_tables(space)`）；子 run 身份是服务账号、线程是子线程，直接用看不到父会话上传目录，`_config_for` 把父会话 `upload_owner`/`upload_thread` 转发进子 run config，`spaces.upload_scope(config)` 优先读它们。
7. **表格解析一次存 Parquet，查询交给 DuckDB（介质可配）**：xlsx 是 zip 里的 XML，每查一次都要重新解压解析（80k×10×3 的表一次全读 41.7 s）；早先塞进 SQLite 建索引留下三个问题——索引键「路径 + mtime + size」跨机器不通用、**SQLite 依赖文件锁语义**（`cache_dir` 指向共享卷就不成立）、只剩一种执行器跨表 join 要手工搬数据。所以**删掉 SQLite**，任何表第一次被查时解析一次（解析器是 DuckDB 的 `excel` 扩展：openpyxl 只读 `<dimension>` 拿 sheet 名与行列数，`read_xlsx(range=…)` 直接流式读出，不过 pandas 整本物化），每 sheet 一份 Parquet（本地 `<cache_dir>/derived/<sha256>/h<header>/<sheet>.parquet`，远端 `<xlsx.cache_prefix>/<sha256>/h<header>/<sheet>.parquet`），之后所有 `xlsx_info/query/search/profile` 都走 `read_parquet`（列裁剪 + 谓词下推），四个工具只有一条实现。小表（几百行）解析 20 ms，为它留「不物化」分支不值得。
8. **四道约束**：①按内容和表头命名 `sha256(xlsx 字节) + header` 决定目录名 `<sha256>/h<header>/`，同一份表在任何实例解析结果一致可跨机共享，表改了或换表头行号自然换新目录不用失效逻辑；②介质用配置切 `xlsx.cache_mode` = `local`（默认，只落本机）/ `s3`（多实例共享，查询时 DuckDB 直接 `read_parquet('s3://…')` 边读边算；配了 s3 但没对象存储时自动降级 local；**没有 `off`**，不建缓存意味着每次查询重新解析 40 s 级）；③落盘必须原子 `store.write_atomic`（同目录临时文件 + `os.replace` + 冲突重试；两个 worker 同时建同一张表时字节相同但直接 `write_bytes` 会让读者拿到半截 Parquet，Windows 上 `os.replace` 并发替换同一目标还会 `PermissionError`，所以「对方已写完就接受」；清单 `manifest.json` 最后写，看到清单就说明 parquet 齐全）；④闸门不放松：`where` 仍是模型写的 SQL 谓词，两道——`_check_where` 先禁分号、注释与 `read_*`/`glob`/`attach` 这类名字（字符串字面量先屏蔽，`备注 = 'a--b'` 是数据不是注释），`_check_predicate` 再让 DuckDB 把谓词解析成语法树按节点白名单放行（列引用、字面量、`CASE`、比较/逻辑运算、少数纯函数如 `date_part`/`starts_with`/`nullif`），**子查询、表函数、陌生函数一律拒**；`local` 模式另关 `enable_external_access` 并把 `allowed_directories` 限定到派生目录，`s3` 模式要直读对象存储外部访问必须开着，此时注入面全压在语法树白名单上；`columns` 只按清单里的列名过滤，标识符统一 `_ident` 转义。
9. **PRD 5.5/5.6 对齐后的四件**：①转换从「第一次查询」挪到「上传完成」——`custom/service/uploads.py` 写完对象字节后同步调 `duck.convert_upload`，失败或超时（`xlsx.convert_timeout_seconds`，默认 120 s）就回滚字节、不落台账、整次上传按失败返回；懒转换 `duck.ensure` 保留给历史文件与直接塞进 S3 的对象兜底；②派生多一列 `行号`（Excel 真实行号 = 数据行 + header），`xlsx_query`/`xlsx_search` 输出都带它（PRD 5.6 要的「命中行区间」不再只是 offset）；manifest `version` 2→3，`reload_manifest` 见到老版本直接当不存在；③删会话即清派生——`custom/middleware/auth.py` 的 `@auth.on.threads.delete` 按该会话台账里的 `sha256` 整组删（本机目录 + 远端前缀），派生可重建故**先删派生、后删线程**（原生删除失败时最坏代价是下次查询重转一遍），原件仍在 `uploads/<owner>/<thread>/` 由 `scripts/reap_upload_orphans.py` 按 TTL 回收；④清单每轮注入——`graphs/middleware/upload_manifest.py` 用 `dynamic_prompt` 拼「当前系统提示 + 本会话文件清单」，不进 checkpoint（写进 messages 每轮留一条、历史越滚越长），文件名先抹控制字符并声明「只当数据」，超 `session_files.manifest_max_entries` 只留最近 N 条并提示 `ls /uploads`，任何异常都退回原提示。
10. PRD 5.5.13「签名凭据」不另做：agent 读文件走 Mirage Workspace，凭据在服务端不进提示/日志/浏览器，浏览器只经服务端 API，没有直连对象存储的 URL 可签。

### 理由

- main 上原上传能力被整体摘掉（`POST /custom/uploads`、`session_object` 读写、`SessionFilesMiddleware`），底座留下 `shared/session/blobs.py`、`session_object` 表、`s3.*`/`session_files.*` 配置；两个 `feat/unified-files-*` 分支各自重做读路径（`_ObjectTree` 把 ls/read/glob/grep 写成「给一份 {vpath: 对象} 就能算出来」的纯函数，要同时维护路径判定、权限、对象存储调用、缓存，四个方法各自演化）。
- `mirage-ai` 进依赖（`mirage-ai[s3]==0.0.7`），提供 VFS 层（`S3VFS`）、find/grep/ls 命令、缓存与索引、按会话可见性策略。2026-11-01 基准（fs/space/mirage-ram/mirage-redis/mirage-s3）：**S3 上 Mirage 明显更快，本地盘上反而更慢**——列举类 S3 快 5–8×（`glob_all` L 档 479 ms vs 3771 ms），单文件读快 2×（0.22 vs 0.53 ms），但 `grep` 是 Python 逐对象扫，比宿主 ripgrep 慢 5×（`grep_all` L 档 1839 ms vs 351 ms）。
- 被否决：沿用 `_ObjectTree`（要自己维护四套语义 + 缓存失效，且基准显示 S3 上比 Mirage 慢）；把 Mirage 当上传写入口（上传要配额、sha、台账、分片清理，Mirage 写路径 `NotImplementedError`（delete）/`already exists`（write）不适合 HTTP 入口）；Deep Agents 的 `StoreBackend`（文件进 PG 的 Store，大对象不合适）；每 run 复用 Workspace 的 TTL 池（拿不到 run 收尾钩子时泄漏的连接比池化更难排查）。

### 落点

`graphs/access/mirage_backend.py`、`custom/service/uploads.py`、`graphs/xlsx_agent.py`、`graphs/prompts/xlsx.md`、`graphs/supervisor.py`、`graphs/space_agent.py`、`graphs/access/spaces.py`（`upload_scope`）、`graphs/middleware/async_task_guard.py`（`_config_for`）、`custom/api/uploads.py`、`shared/session/upload_rule.py`、`shared/session/blobs.py`、`custom/db/models.py`（`target_agent`）、迁移 `a7b8c9d0e1f2`/`b8c9d0e1f2a3`、`scripts/reap_upload_orphans.py`、`config.yaml` 的 `mirage.*` 与 `xlsx.cache_mode`。`custom` 破例 import `graphs.tools.xlsx`（转换与清理），`tests/unit/test_layout.py` 的 `CUSTOM_ALLOWED` 钉住这一条。

### 已知问题

- `grep` 慢（L 档全库 1839 ms S3 vs 宿主 ripgrep 351 ms；大范围检索应绕开 Mirage 用宿主 ripgrep 再把命中文件交给 Mirage 读）。
- 每 run 新建 Workspace：进程内第一个 run 仍付 ~200 ms botocore 冷启 + 首次 LIST，非首个 run 约 12 ms；池已删除，代价是每 run 重建一次索引缓存，Redis 旧条目按 TTL 过期不阻塞。
- 每 run 一次同步 Redis 往返（`mirage.redis_url` 非空时 `build_workspace` 建 3 个 Redis store，实测中位 5.4 ms，每 run 一条新 TCP）。**为什么不修**：`RedisIndexConfig`/`RedisCacheConfig` 只有 url + key_prefix，`build_index`/`build_file_cache` 不透传 client，`Workspace(cache=…)` 收的是配置而非实例，只能改 mirage 或猴补 `RedisStore.__init__`（版本升级会静默失效），0.4 ms/run 换不来这个风险。**重看条件**：Redis 变远程（RTT 1–3 ms）或出现高并发批量建 Workspace。
- 没有 `execute`（刻意，见决定 2），要跑代码只能靠 `CodeInterpreterMiddleware` 的量子解释器（拿不到 shell）。
- 两个 `S3VFS` 共用一份进程级 aioboto3 client（连接池默认上限 10），两个 VFS 的 `close()` 都不关它，由 `shared/lifecycle.py` 在进程退出时统一关。
- 只有异步方法（Mirage 适配层不实现同步 ls/read，deepagents 侧一律走 `a*`）。
- 上传字节一律进对象存储（没有 `uploads.store` 旋钮，单机部署也要有 S3 兼容端点，SeaweedFS/MinIO 见 `compose.yaml`）。
- 派生缓存占第二份存储（Parquet 通常比 xlsx 小，列裁剪 + ZSTD，但 80k 行级仍 MB 级）。
- 首次查询付解析费（任何实例没建过这份派生时要解析 + 上传；s3 模式每次走对象存储 Range GET，小结果集比读本机盘慢一截，但没有「本地副本过期」这种状态）。
- DuckDB 没有细粒度 authorizer（`allowed_directories` 挡不住所有表函数，s3 模式外部访问还必须开着，真正的护栏是 `_check_predicate` 语法树白名单，改这块要一起改测试）。
- 升级后旧的 `<cache_dir>/*.sqlite` 没人读可直接删。

---

## 历史决定

已被取代、或已固化进代码与其它文档的旧决定。只留结论供追溯，不再约束当前代码。

<a id="adr-0001"></a>

### ADR-0001 ACP 内置于 aegra-api，不再抽独立包

不抽独立服务，只改 aegra-api：deepagents async subagent 的通信面直接落在 aegra-api 既有 `/threads`、`/threads/{tid}/runs` 等端点上，不新增路由、不做适配层；子 agent 图与其它图一样在 `aegra.json` 的 `graphs` 注册（graph 名即 deepagents 的 `assistant_id`）；独立包 `aegra-protocol` 及其文档不再维护。定位性结论，已完成。

<a id="adr-0002"></a>

### ADR-0002 服务端不引入 `cancelled`，取消与 HITL 共用 `interrupted`

服务端 `Run.status` 保持规范枚举（`[pending, running, error, success, timeout, interrupted]`），不引入 `cancelled`；取消与 HITL 都落 `interrupted`，新增非规范字段 `interrupted_by: "cancel" | "hitl" | null` 归因；cancel 动作词表取 `{interrupt, rollback}`，`cancel` 作为 `interrupt` 别名保留。`rollback` 维持 422 不实现（官方 checkpointer 没有按-run 删除的实现）。词表已进 `CONTEXT.md`。

<a id="adr-0003"></a>

### ADR-0003 `multitask_strategy="interrupt"` 真执行 Supersede

建新 run 之前对该线程所有 `pending | running` 的 run 走一次标准取消（无主 → DB 落 `interrupted`；有主 → broker 信号 + 执行器落 `interrupted`，`interrupted_by="cancel"`），checkpoint / 线程历史不动，再照常建新 run；其余策略值（`reject`/`enqueue`/`rollback`）仍收下不执行。取消必须在建新 run **之前**完成，活动态守卫兜底，迟到的旧 run 完成写入不会复活它。已实现并固化进代码与 e2e（`tests/e2e/test_runs/test_supersede_e2e.py`）。

<a id="adr-0009"></a>

### ADR-0009 worker / 多副本模式必须开 Redis broker

不开 Redis 时跨进程取消**静默失效**：worker 模式下 run 可能被 A 进程执行、取消请求落到 B 进程（B 收到 `POST /runs/cancel` → `interrupt_unowned_run()` 直接把 DB 写成 interrupted → `request_cancel()` 在 B 的 `active_runs` 里找不到 → 静默 return），实测取消约 50% 丢失（2 个 worker）。故 worker/多副本部署一律 `REDIS_BROKER_ENABLED=true`：队列用 Redis List 由 worker 循环认领，每个 run 带 `claimed_by` + `lease_expires_at`，别的进程取消时能看到「有主」走 broker 广播而不是直接改 DB；取消用 `RedisRunBroker.request_cancel()` 发 pub/sub；事件流进 Redis，SSE 不再依赖「连到属主进程」。结论与实测证据已并入 [`configuration.md`](./configuration.md) §3.1「Redis 与 worker」。
