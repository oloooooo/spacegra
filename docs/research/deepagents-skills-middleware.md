# deepagents 0.7.23 `SkillsMiddleware` 能力边界调研

调研日期 2026-12-01，deepagents 0.7.23，langchain 1.4.4，langgraph 1.2.14。

调研对象：`E:/code_/aegra-api/.venv/Lib/site-packages/deepagents/`（只读）。仓库：`E:/code_/aegra-api`。
文中所有 `文件路径:行号` 均相对于 `.venv/Lib/site-packages/`（deepagents / langchain / langgraph）或仓库根目录（`graphs/`、`custom/`）。

---

## 0. TL;DR（先看这五条）

1. **deepagents 0.7.23 完全没有 MCP 支持**。全包 grep `mcp` 只有 2 处命中，都在 `middleware/skills.py` 的 docstring 里（`deepagents/middleware/skills.py:180`、`deepagents/middleware/skills.py:194`），纯文字举例，**没有任何 MCP client / adapter / 配置项**。
2. **但 `SkillsMiddleware` 的 `include_tools` 机制恰好就是为 MCP 场景设计的**：`SkillToolResolver = Callable[[str, Runtime], Sequence[BaseTool]]`（`deepagents/middleware/skills.py:176`），一个 include 名可对应多个运行时才知道真名的工具（`deepagents/middleware/skills.py:177-204`）。我们要的「skill 声明依赖 → 运行时动态装配工具」= 自己写一个 resolver。
3. **「激活」语义 deepagents 不提供**：它没有「skill 被激活」这个状态，只有「本次模型调用里披露了哪些工具」`_skill_tools_disclosed`（`deepagents/middleware/skills.py:381`），且**每次模型调用都重写**（含 `{}`），仅对最新一次调用有效。
4. **「按 skill 动态追加工具」和「工具调用前授权判定」两个钩子都现成可用**：`wrap_model_call`（`langchain/agents/middleware/types.py:503`，可 `request.override(tools=...)`）与 `wrap_tool_call` / `awrap_tool_call`（`langchain/agents/middleware/types.py:674` / `:756`）。deepagents 自己就是用这两个钩子实现 skill 工具门控的（`deepagents/middleware/skills.py:1322-1342`、`1375-1393`）。
5. **扩展点选 middleware 层，不重写 middleware**：`SkillsMiddleware` 默认实例不带 `tools=`（`deepagents/graph.py:934`），所以默认没有任何 skill 工具；我们自己构造一个 `SkillsMiddleware(..., tools=resolver)` 并放进 `middleware=[...]`，凭 `.name == "SkillsMiddleware"` **原地替换**默认实例（`deepagents/graph.py:205-244`）。

---

## 1. `SkillsMiddleware` 的完整对外接口

### 1.1 构造函数签名与全部参数

`deepagents/middleware/skills.py:1028-1034`：

```python
def __init__(
    self,
    *,
    backend: BackendProtocol,
    sources: Sequence[SkillSource],
    system_prompt: str | None = SKILLS_SYSTEM_PROMPT,
    tools: Sequence[BaseTool | Callable[..., Any]] | SkillToolResolver | None = None,
) -> None:
```

| 参数 | 类型 | 默认值 | 含义与证据 |
|---|---|---|---|
| `backend` | `BackendProtocol` | 必填 | 技能目录的后端（`StateBackend` / `FilesystemBackend` / 自定义）。只走 backend API，不直接读磁盘（`deepagents/middleware/skills.py:1-95` 模块 docstring） |
| `sources` | `Sequence[SkillSource]` | 必填 | 技能根目录列表，`SkillSource = str \| tuple[str, str]`（`deepagents/middleware/skills.py:206`） |
| `system_prompt` | `str \| None` | `SKILLS_SYSTEM_PROMPT` | 提示词模板；必须是 `str` 或 `None`，且若为 `str` 必须包含 `{skills_locations}` `{skills_load_warnings}` `{skills_list}` 三个槽位，否则 `ValueError`（`deepagents/middleware/skills.py:1068-1074`）；`None` 表示完全不追加提示词，但技能仍会加载进 state（`deepagents/middleware/skills.py:1049-1051`） |
| `tools` | `Sequence[BaseTool \| Callable] \| SkillToolResolver \| None` | `None` | 「模型读过某 skill 后才可见」的工具列表，或一个 resolver 函数（`deepagents/middleware/skills.py:1060-1067`） |

内部状态（`deepagents/middleware/skills.py:1075-1086`）：

```python
self._backend = backend                                             # :1075
self.sources: list[str] = [_source_path(s) for s in sources]        # :1080  仅路径
self.source_labels: list[str] = [_derive_source_label(s) for s in sources]  # :1081
self.system_prompt_template = system_prompt                         # :1082
# Kept off `self.tools`, unlike other middleware's tools: `create_agent`
# registers those with the tool node, which would make skill tools
# callable without their skill.
self._skill_tool_resolver = _normalize_skill_tools(tools)            # :1086
```

类级别属性：
- `trace_policy = TracePolicy(process_inputs=omit_payload)` — `deepagents/middleware/skills.py:1024`
- `state_schema = SkillsState` — `deepagents/middleware/skills.py:1026`
- **没有 `self.tools`** — 因此这些工具**不会**被 `create_agent` 注册进 ToolNode，模型在读到 skill 之前调用会失败（这正是门控的实现方式）。对比基类 `AgentMiddleware.tools`（`langchain/agents/middleware/types.py:403-405`）与 `create_agent` 的注册逻辑 `middleware_tools = [t for m in middleware for t in getattr(m, "tools", [])]`（`langchain/agents/factory.py:1089`）、`available_tools = middleware_tools + regular_tools`（`langchain/agents/factory.py:1136`）。

### 1.2 skill 清单如何注入 system prompt

**注入的是「name + description 摘要」，不是全文**。流程：

1. `before_agent` / `abefore_agent`（`deepagents/middleware/skills.py:1168` / `:1214`）在每个 thread 首次运行时加载一次：遍历 `self.sources` → `_list_skills_with_errors(backend, source_path)`（`deepagents/middleware/skills.py:687`）→ 每个子目录下 `download_files(["<dir>/SKILL.md"])` → `_parse_skill_metadata`（`deepagents/middleware/skills.py:462`）解析 frontmatter。结果写进 state `skills_metadata`。同名 skill **后者覆盖前者（last one wins）**（`deepagents/middleware/skills.py:1198-1205`）。
2. `modify_request`（`deepagents/middleware/skills.py:1138`）在每次模型调用前格式化：

```python
skills_section = self.system_prompt_template.format(          # :1158
    skills_locations=..., skills_load_warnings=..., skills_list=...,
)
new_system_message = append_to_system_message(request.system_message, skills_section)  # :1164
return request.override(system_message=new_system_message)     # :1166
```

3. 清单本体格式（`_format_skills_list`，`deepagents/middleware/skills.py:1099-1116`）：

```
- **{name}**: {description}          # 可带 (License: ..., Compatibility: ...)
  -> Allowed tools: a, b              # 仅当 frontmatter 写了 allowed-tools
  -> Read `{path}` for full instructions
```

无技能时为 `(No skills available yet. You can create skills in ...)`（`deepagents/middleware/skills.py:1102`）。
根目录列表格式（`_format_skills_locations`，`deepagents/middleware/skills.py:1088-1097`）：`**{label} Skills**: `{path}``，最后一个标 `(higher priority)`。
加载失败告警用 `<skill_load_warnings>` 块，最多 20 条（`deepagents/middleware/skills.py:1118-1136`）。

**全文只在模型主动 `read_file` 该 skill 的 SKILL.md 时才进上下文**（progressive disclosure），或者被 `pinned_skills` 钉住时由 `before_model` 追加一条 `HumanMessage`（`_pinned_skill_message`，`deepagents/middleware/skills.py:849-858`，content 形如 `<skill name="..." path="...">…</skill>`，`additional_kwargs["lc_source"] = "pinned_skill"`）。

#### `SKILLS_SYSTEM_PROMPT` 原文（`deepagents/middleware/skills.py:873-914`）

```text
## Skills System

You have access to a skills library that provides specialized capabilities and domain knowledge.

{skills_locations}{skills_load_warnings}

Sources labeled "Deepagents" are specific to this agent tool; sources labeled "Agents" are shared across all agent tools on this machine.

**Available Skills:**

{skills_list}

**How to Use Skills (Progressive Disclosure):**

Skills follow a **progressive disclosure** pattern - you see their name and description above, but only read full instructions when needed:

1. **Recognize when a skill applies**: Check if the user's request matches a skill's description
2. **Read the skill's full instructions**: Use `read_file` on the path shown in the skill list above.
    Pass `limit=1000` since the default of 100 lines is too small for most skill files.
3. **Follow the skill's instructions**: SKILL.md contains step-by-step workflows, best practices, and examples
4. **Access supporting files**: Skills may include helper scripts, configs, or reference docs - use absolute paths

**When to Use Skills:**

- User's request matches a skill's domain (e.g., "research X" -> web-research skill)
- You need specialized knowledge or structured workflows
- A skill provides proven patterns for complex tasks

**Executing Skill Scripts:**
Skills may contain Python scripts or other executable files. Always use absolute paths from the skill list.

**Example Workflow:**

User: "Can you research the latest developments in quantum computing?"

1. Check available skills -> See "web-research" skill with its path
2. Read the full skill file: `read_file(file_path="...", limit=1000)`
3. Follow the skill's research workflow (search -> organize -> synthesize)
4. Use any helper scripts with absolute paths

Remember: Skills make you more capable and consistent. When in doubt, check if a skill exists for the task!
```

> 注意：这段常量**不在 `__all__` 里**（`deepagents/middleware/skills.py:1432` 的 `__all__` 只有 `SkillMetadata, SkillToolResolver, SkillsMiddleware, SkillsState, disclosed_skill_tool_names`），但可以直接 `from deepagents.middleware.skills import SKILLS_SYSTEM_PROMPT` 导入。**它是模块级常量，不是「构造 skill 提示词的公开函数」**——格式化逻辑是私有方法 `_format_skills_list` / `_format_skills_locations` / `_format_skills_load_warnings`（`deepagents/middleware/skills.py:1088/1099/1118`）。

### 1.3 skill 目录从哪来

- 参数名：`sources`（`deepagents/middleware/skills.py:1032`）。
- 路径约定：**POSIX 风格、相对于 backend root**（`deepagents/graph.py:466-474`：`skills: List of skill source paths (e.g., ["/skills/user/", "/skills/project/"])`；`"Paths must be specified using POSIX conventions (forward slashes) and are relative to the backend's root"`）。
- **支持多个根目录**：`Sequence[SkillSource]`；后加入的源覆盖同名 skill（`deepagents/middleware/skills.py:1198-1205`）。
- 每项可以是裸路径 `"/skills/user/"`，也可以是 `(path, label)` 元组，label 渲染为 `**{label} Skills**`（`deepagents/middleware/skills.py:206`、`:217`、`:249-286`）。默认 label 由路径推导（叶子目录名 title-case；`built_in_skills` → "Built-in"）。
- 目录内约定：每个 skill 是一个子目录，内含 `SKILL.md`（`deepagents/middleware/skills.py:687-747` `_list_skills_with_errors`）。
- 同一份 sources 也可用于 subagent：`create_deep_agent(skills=[...])` 会给主 agent 和 GP subagent 各建一个 `SkillsMiddleware`（`deepagents/graph.py:934`、`deepagents/graph.py:837`）。

### 1.4 `SkillsState` 的字段（`deepagents/middleware/skills.py:353-390`）

| 字段 | 类型 | 说明 |
|---|---|---|
| `pinned_skills` | `NotRequired[Annotated[list[str], OmitFromOutput, _append_skill_names]]`（`:357`） | 要在下一次模型调用前钉住的 skill 名。`before_model` 会把每个 skill 的 SKILL.md（去 frontmatter）作为独立 `HumanMessage` 追加进对话，消费后清空（`:1260-1281`、`:860-871`）。**这是目前唯一「显式声明我要用某个 skill」的入口** |
| `skills_metadata` | `NotRequired[Annotated[list[SkillMetadata] \| None, OmitFromOutput]]`（`:371`） | 已加载的 skill 清单。缺失/`None` = 未加载（`None` 表示请求重载）；`[]` = 已加载但没有 skill |
| `skills_load_errors` | `NotRequired[Annotated[list[str], PrivateStateAttr]]`（`:378`） | 源加载错误（私有，不传给父 agent） |
| `_skill_tools_disclosed` | `NotRequired[Annotated[dict[str, str], PrivateStateAttr]]`（`:381`） | **「已披露工具名 → 产出它的 include 名」**，键排序。**每次模型调用都写，包括写 `{}`**，所以它只反映「最新一次模型调用」的披露面，不跨调用累积 |

`SkillMetadata`（`deepagents/middleware/skills.py:288-345`）字段：`path`、`name`、`description`、`license`、`compatibility`、`metadata: dict[str, str]`、`allowed_tools: list[str]`（experimental）。

> **state 里没有「已激活 skill」这个概念。** 唯一近似的是 `_skill_tools_disclosed`，它是「本次调用可见了哪些工具」，不是「哪些 skill 被激活」。

### 1.5 `_skill_tools.py` 的 `include_tools` 机制

文件：`deepagents/middleware/_skill_tools.py`（434 行）。

**frontmatter 写法**（`deepagents/middleware/_skill_tools.py:46`、`deepagents/middleware/skills.py:562-596`）：

```yaml
---
name: my-skill
description: ...
metadata:
  include_tools: linear_search linear_create_issue   # 空格分隔的字符串
---
```

- 键名常量 `_INCLUDE_TOOLS_KEY = "include_tools"`（`deepagents/middleware/_skill_tools.py:46`）。
- 必须是**空格分隔的字符串**；写成 YAML list 或含逗号会打 warning（`deepagents/middleware/skills.py:588-595`）。
- 解析为 `skill["metadata"]["include_tools"].split()` 使用（`deepagents/middleware/_skill_tools.py:207`、`:224`）。
- 注意这是 **`metadata:` 子键**下的字段，不是顶层字段。顶层另有 `allowed-tools`（`_parse_allowed_tools`，`deepagents/middleware/skills.py:443`），语义不同：allowed-tools 只是**推荐**工具名，会显示在提示词里（`deepagents/middleware/skills.py:1110-1111`），**不会**做任何门控。

**工具从哪来**：`SkillsMiddleware(tools=...)` 的两种形态（`deepagents/middleware/_skill_tools.py:73-107`）

1. 列表 → 转成 `BaseTool` 列表后按**精确名字**索引（`resolve_by_exact_name`，`deepagents/middleware/_skill_tools.py:103-105`）。重名抛 `ValueError`。
2. `SkillToolResolver` 可调用对象 → `resolver(name, runtime) -> Sequence[BaseTool]`，名字 `name` 就是 include 名，`runtime` 是 LangGraph runtime。**这正是 MCP 场景**：include 名（`linear`）→ 运行时才知道真名的多个工具。契约与「同一个 name 在同一 thread 内要返回同一批工具，否则 prompt cache 失效」写在 `deepagents/middleware/skills.py:177-204`。

resolver 的调用时机（`deepagents/middleware/skills.py:1322-1342`）：

```python
def wrap_model_call(self, request, handler):
    request = self.modify_request(request)                                     # :1337
    reads  = _find_skill_reads(request.messages, request.state.get("skills_metadata") or [])  # :1338
    names  = _unclaimed_include_names(reads, request.tools)                     # :1339
    resolved = {name: _call_resolver(self._skill_tool_resolver, name, request.runtime) for name in names}  # :1340
    request, record = self._disclose_skill_tools(request, reads, resolved)      # :1342
    return ExtendedModelResponse(model_response=handler(request),
                                  command=Command(update={_SKILL_TOOLS_DISCLOSED_KEY: record}))
```

异步版 `awrap_model_call`（`deepagents/middleware/skills.py:1344-1365`）用 `asyncio.gather` 并发解析（`:1362`）。

**什么时候披露给模型**：

- 触发条件 = 模型**成功**读过某个 `SKILL.md`（`read_file` 的 ToolMessage 且 `status != "error"`），或该 skill 被 pinned（`_find_skill_reads`，`deepagents/middleware/_skill_tools.py:282-318`）。注意「读过」只认 `read_file` 这一个工具名（`deepagents/middleware/_skill_tools.py:305-310`）。
- 只有 include 名**不在当前 request 的工具列表里**时才算「未认领」（`_unclaimed_include_names`，`deepagents/middleware/_skill_tools.py:203-209`）。
- 分类（`_plan_disclosure` / `_classify`，`deepagents/middleware/_skill_tools.py:211-262`）：
  - include 名命中 request 里已有的工具 → 该工具**直接可见**（模型本来就看得见），不做门控；
  - 命中的是 deferred 工具（`extras["defer_loading"] is True`，`deepagents/middleware/_skill_tools.py:52`）→ 取消 defer，提前披露；
  - 否则 → 进入 `gated`：模型原本看不见，现在因为读了 skill 才看见。
- 落地方式（`deepagents/middleware/skills.py:1304-1320`）：
  - 模型支持「inline 工具块」（Anthropic claude-opus-5 / claude-fable-5 / claude-mythos-5 / claude-opus-4-8，见 `deepagents/middleware/_skill_tools.py:55`；OpenAI `gpt-6-` / `gpt-5.6-`，见 `:63`）→ `request.override(messages=_insert_disclosures(...))`（`deepagents/middleware/skills.py:1320`），把工具 schema 以消息形式插入；
  - 其他模型 → `request.override(tools=_bind_disclosures(request.tools, disclosure))`（`deepagents/middleware/skills.py:1319`），直接把 gated 工具追加进 `request.tools`。
- 执行时二次确认：`wrap_tool_call`（`deepagents/middleware/skills.py:1375-1393`）从 state 的 `_skill_tools_disclosed` 里查该工具名；查到才用 resolver 现场取回真正的 `BaseTool` 并 `request.override(tool=tool)`（`deepagents/middleware/skills.py:1373`）交给 handler 执行；查不到就直接 `handler(request)`，工具节点会报「未知工具」错误。

一句话：**deepagents 提供的是「skill → 工具可见性」的机制，不提供「skill → 工具授权」的机制**。它保证的是「没读 skill 就调不了这个工具」，不是「读了 skill 就获得某种权限」。

### 1.6 是否支持「模型读 SKILL.md 后记录激活状态」

**不支持。** 证据：

- state 里只有 `_skill_tools_disclosed`（工具名 → include 名），**没有 skill 级的激活标记**（`deepagents/middleware/skills.py:381`）。
- 「读过」是**每次模型调用从消息列表里重新推导**的：`_find_skill_reads(request.messages, ...)`（`deepagents/middleware/skills.py:1338`、`deepagents/middleware/_skill_tools.py:282`）。它读的是历史消息，所以「读过」这件事其实**隐式**存在（消息还在），但没有任何 API 暴露它、也没有任何持久化字段。
- 唯一对外的查询函数是 `disclosed_skill_tool_names(state) -> frozenset[str]`（`deepagents/middleware/skills.py:1416-1430`），返回**工具名**，不是 skill 名。docstring 明确写着「Use it in middleware that gates tool calls itself, so the gate admits the skill tools the model has been shown」。
- 唯一的「显式激活」入口是 `pinned_skills`（`deepagents/middleware/skills.py:357`）——但它语义是「钉住 skill 全文进上下文」，不是「激活」，且消费后即清空。

**当前判断「一个 skill 被使用」的逻辑**：= 「消息历史里存在一次成功的 `read_file(<该 skill 的 SKILL.md>)`，或存在一条 pinned_skill 消息」，且该 skill 的 `metadata.include_tools` 非空（`deepagents/middleware/_skill_tools.py:292-295` 只把有 include_tools 的 skill 纳入 `skills_by_path`）。

---

## 2. 能否把 `SkillsMiddleware` 扩展成我们想要的样子

### 2.1 「按已激活 skill 动态追加工具列表」

**可以，且钩子是现成的。**

- 钩子位置：`AgentMiddleware.wrap_model_call(self, request: ModelRequest[ContextT], handler: Callable[[ModelRequest[ContextT]], ModelResponse[ResponseT]]) -> ModelResponse[ResponseT] | ExtendedModelResponse[ResponseT]`（`langchain/agents/middleware/types.py:503`），异步版 `awrap_model_call`（`langchain/agents/middleware/types.py:598`）。
- 改工具的正规写法：`request.override(tools=...)`。`ModelRequest.override` 在 `langchain/agents/middleware/types.py:203`，允许覆盖的键见 `_ModelRequestOverrides`（`langchain/agents/middleware/types.py:74-86`）：`model, system_message, messages, tool_choice, tools, response_format, model_settings, state`。
- deepagents 自己的用法就是这一套（`deepagents/middleware/skills.py:1319`、`:1320`）。
- 也可以顺带改提示词：`request.override(system_message=...)`（`deepagents/middleware/skills.py:1166`）。

注意：**在 `wrap_model_call` 里 `override(tools=...)` 加进去的工具，如果不同时被 `wrap_tool_call` 处理，模型调用它时会报 `DYNAMIC_TOOL_ERROR_TEMPLATE`**（`langchain/agents/factory.py:127`，其 Option 2 明确要求用 `handler(request.override(tool=my_dynamic_tool))`）。deepagents 的 `SkillsMiddleware.wrap_tool_call` 正是干这个的（`deepagents/middleware/skills.py:1375-1393`）。所以「动态加工具」必须**成对**实现 model-call 侧和 tool-call 侧。

### 2.2 「工具调用前做一次授权判定」

**可以，钩子现成。**

- `AgentMiddleware.wrap_tool_call(self, request: ToolCallRequest, handler: Callable[[ToolCallRequest], ToolMessage | Command[Any]]) -> ToolMessage | Command[Any]`（`langchain/agents/middleware/types.py:674`），异步版 `awrap_tool_call`（`langchain/agents/middleware/types.py:756`）。
- `ToolCallRequest` 定义在 `langgraph/prebuilt/tool_node.py:133`，字段 `tool_call / tool / state / runtime`；`request.override(**overrides)` 在 `langgraph/prebuilt/tool_node.py:170`（可覆盖 `tool_call, tool, state`，见 `_ToolCallRequestOverrides`，`langgraph/prebuilt/tool_node.py:124`）。
- 判定时能拿到：工具名 `request.tool_call["name"]`、完整 state `request.state`、runtime `request.runtime`。
- 要放行「本次已被披露的 skill 工具」，直接用官方辅助函数 `disclosed_skill_tool_names(state)`（`deepagents/middleware/skills.py:1416`）。
- **human-in-the-loop 审批**是另一条现成路：`create_deep_agent(interrupt_on={...})`（`deepagents/graph.py:287`）→ 自动挂 `HumanInTheLoopMiddleware`（`deepagents/graph.py:946-951`），支持 `InterruptOnConfig`（`langchain/agents/middleware/human_in_the_loop.py:161`）含 `when: NotRequired[Callable[[ToolCallRequest], bool]]` 谓词（`:209`）。
- **注意**：`create_deep_agent(permissions=...)` 的 `FilesystemPermission`（`deepagents/middleware/filesystem.py:366-371`，`mode: "allow"|"deny"|"interrupt"`）**只作用于 FilesystemMiddleware 的内置文件工具**，不是通用授权机制（`deepagents/graph.py:499-503`：「`FilesystemMiddleware` applies these permissions at the tool level for its built-in filesystem tools, not at the backend level」）。我们今天在 `graphs/supervisor.py` 里用的 `FilesystemPermission(operations=["write"], paths=["/"], mode="deny")` 也只管文件写。

### 2.3 扩展点：middleware 层还是重写 middleware？

**在 middleware 层扩展即可，不需要重写 `SkillsMiddleware`。** 两条路：

- **路线 A（推荐）**：自己写一个 `SkillsMiddleware` 实例（带 `tools=` resolver），放进 `create_deep_agent(middleware=[...])`。`create_deep_agent` 会**按 `.name` 原地替换**默认实例：`if m.name in current_names: replacements[m.name] = m`（`deepagents/graph.py:210-244`，替换逻辑在 `:229-235`）。默认 `SkillsMiddleware` 的 `.name` 就是类名 `"SkillsMiddleware"`（`AgentMiddleware.name` 返回 `self.__class__.__name__`，`langchain/agents/middleware/types.py:424-429`）。
  - 额外好处：`_passed_skills_sources`（`deepagents/graph.py:205-207`）会把我们这个实例的 `sources` 也用作 **GP subagent 的技能源**（`deepagents/graph.py:678-679`）。
- **路线 B**：写一个自己的 middleware（名字随便，比如 `SkillActivationGate`），包在 SkillsMiddleware 外面/里面，实现激活记录 + 授权判定。栈顺序：`_apply_custom_middleware` 把新名字的 middleware 插到**最后一个 core middleware 之后、profile/prompt-caching/memory 之前**（`deepagents/graph.py:238-243`）；而 SkillsMiddleware 本身被刻意放在「最内层、cache 之前」（`deepagents/graph.py:929-934` 注释）。

无论哪条，**我们都必须自己提供 `SkillsMiddleware` 的 `tools=` 参数**：`create_deep_agent` 内建的默认实例是 `SkillsMiddleware(backend=backend, sources=skills)`，**不带 `tools=`**（`deepagents/graph.py:934`；GP subagent 同理 `deepagents/graph.py:837`；subagent 同理 `deepagents/graph.py:734`）。也就是说：**开箱即用的 `create_deep_agent(skills=[...])` 没有任何 skill 工具门控能力**。

### 2.4 有没有公开的「构造 skill 提示词」函数可复用？

**没有公开函数，只能整段替换或复用常量。**

- 公开可用的只有：`SKILLS_SYSTEM_PROMPT` 常量（`deepagents/middleware/skills.py:873`，可导入但不在 `__all__`）、`SkillMetadata` / `SkillsState` / `SkillToolResolver` / `disclosed_skill_tool_names`（`deepagents/middleware/skills.py:1432`）。
- 格式化函数全是私有：`_format_skills_locations`（`:1088`）、`_format_skills_list`（`:1099`）、`_format_skills_load_warnings`（`:1118`）、`_format_skill_annotations`（`:599`）。
- 定制方式只有两条：
  1. **整段替换**：`SkillsMiddleware(system_prompt=<你的模板>)`，但模板**必须**包含 `{skills_locations}` `{skills_load_warnings}` `{skills_list}` 三个槽位，否则 `ValueError`（`deepagents/middleware/skills.py:1068-1074`）。也就是说替换时得自己再实现这三个槽位的渲染。
  2. **不改提示词**：`system_prompt=None` 完全不追加（`deepagents/middleware/skills.py:1147-1149`），或者在 `wrap_model_call` 里额外 `request.override(system_message=...)` 追加我们自己的段落（`langchain/agents/middleware/types.py:74-86`）。

---

## 3. MCP 支持

### 3.1 deepagents 0.7.23 有没有 MCP？

**没有。**

- 全包 grep `mcp`（大小写不敏感）只有 2 处：
  - `deepagents/middleware/skills.py:180`：resolver docstring 里的 "such as generated MCP tool names, and lets one name stand for several tools."
  - `deepagents/middleware/skills.py:194`：示例注释 "e.g. every tool on a Linear MCP connection, whatever their generated names."
- 没有 `mcp` 目录、没有 client、没有 `mcp_servers` 参数、没有 `langchain-mcp-adapters` 依赖、没有 `MultiServerMCPClient` 引用。
- `create_deep_agent` 签名里没有任何 MCP 相关参数（`deepagents/graph.py:277-297`）。

**但文档明确把 MCP 当成 resolver 的目标场景**（`deepagents/middleware/skills.py:177-204`），说明 deepagents 的设计是「MCP 由使用者通过 `SkillToolResolver` 自行接入」。

### 3.2 deepagents 的工具是怎么注册的

- 入口是 `create_deep_agent(tools=...)`（`deepagents/graph.py:279`）：`tools` 是**追加**到内置工具（`ls/read_file/write_file/edit_file/glob/grep/execute/task`）之上，**不能移除内置工具**。
- 内置文件工具来自 `FilesystemMiddleware`（构造见 `deepagents/graph.py:826-832`，`:890-895` 传 `_permissions=permissions`）。
- middleware 自带的工具通过 `middleware.tools` 属性注册（基类定义 `langchain/agents/middleware/types.py:403-405`），`create_agent` 汇总为 `available_tools = middleware_tools + regular_tools`（`langchain/agents/factory.py:1089`、`:1136`），交给 ToolNode。
- `create_deep_agent` 最终就是调 `langchain.agents.create_agent(...)`（`deepagents/graph.py:12` 导入，`:989-1001` 调用），再 `.with_config({"recursion_limit": 9_999, ...})`（`deepagents/graph.py:1001-1011`）。

### 3.3 运行时动态加工具的正规途径

| 途径 | 机制 | 证据 |
|---|---|---|
| A. middleware 静态工具 | 把工具挂在 middleware 的 `.tools` 上 → 自动注册进 ToolNode | `langchain/agents/middleware/types.py:403-405`；`langchain/agents/factory.py:1089` |
| B. deferred tool（按需加载） | 工具带 `extras={"defer_loading": True}`，模型不主动加载时 schema 不下发；被加载后自动可见 | `langchain/agents/middleware/provider_tool_search.py:61-67`、`:215`、`:230` |
| C. `wrap_model_call` 里 `request.override(tools=...)` | 每次模型调用动态决定工具集；**必须**配 `wrap_tool_call` 里的 `request.override(tool=...)` 才能执行，否则报 `DYNAMIC_TOOL_ERROR_TEMPLATE` | `langchain/agents/middleware/types.py:503`/`:674`；`langchain/agents/factory.py:127` |
| D. `SkillsMiddleware(tools=SkillToolResolver)` | 本次调研的正路：include 名 → 运行时才知真名的一组工具 | `deepagents/middleware/skills.py:176-204`、`:1086` |

---

## 4. `create_deep_agent` 完整签名与要点

`deepagents/graph.py:277-297`：

```python
def create_deep_agent(  # noqa: C901, PLR0912, PLR0915
    model: str | BaseChatModel | None = None,
    tools: Sequence[BaseTool | Callable | dict[str, Any]] | None = None,
    *,
    system_prompt: str | SystemMessage | None = None,
    middleware: Sequence[AgentMiddleware[StateT_co, ContextT]] = (),
    subagents: Sequence[SubAgent | CompiledSubAgent | AsyncSubAgent] | None = None,
    skills: list[str] | None = None,
    memory: list[str] | None = None,
    permissions: list[FilesystemPermission] | None = None,
    backend: BackendProtocol | None = None,
    interrupt_on: dict[str, bool | InterruptOnConfig] | None = None,
    response_format: ResponseFormat[ResponseT] | type[ResponseT] | dict[str, Any] | None = None,
    state_schema: type[DeepAgentState] | None = None,
    context_schema: type[ContextT] | None = None,
    checkpointer: Checkpointer | None = None,
    store: BaseStore | None = None,
    debug: bool = False,
    name: str | None = None,
    cache: BaseCache | None = None,
) -> CompiledStateGraph[AgentState[ResponseT], ContextT, InputAgentState, OutputAgentState[ResponseT]]:
```

关键参数：

- **`middleware`**：用户中间件，**按 `.name` 替换同名内置中间件**，新名字的插在最后一个 core 中间件之后（profile / prompt-caching / memory 之前）（`deepagents/graph.py:210-244`、`:959`）。
- **`tools`**：追加到内置工具集（`ls/read_file/write_file/edit_file/glob/grep` + `execute` + `task`）（`deepagents/graph.py:300-306`）。
- **`skills`**：技能根目录列表（POSIX、相对 backend root、后者覆盖前者）（`deepagents/graph.py:466-474`）。**若为 `None`，会从用户 middleware 中名为 `SkillsMiddleware` 的实例取 `sources`**（`deepagents/graph.py:673-679`）。
- **`backend`**：默认 `StateBackend()`；可用 `FilesystemBackend`（从磁盘加载技能，`deepagents/graph.py:471-473`）。
- **`permissions`**：`list[FilesystemPermission]`，声明顺序、**先匹配者胜**，未匹配即放行；`mode` 可为 `allow/deny/interrupt`；`interrupt` 会自动装 `HumanInTheLoopMiddleware`；subagent 继承，除非自己指定 `permissions`（**整体替换**）（`deepagents/graph.py:480-503`）。
- **`interrupt_on`**：任意工具的人工审批（`deepagents/graph.py:511-514`），与 permissions 的 interrupt 合并，用户项按工具名优先（`deepagents/graph.py:946-951`）。
- **`subagents`**：同步 `SubAgent` / `CompiledSubAgent` / 远端 `AsyncSubAgent`（`deepagents/graph.py:284`）。
- **middleware 栈顺序**：FilesystemMiddleware → SubAgentMiddleware → SummarizationMiddleware → PatchToolCallsMiddleware → AsyncSubAgentMiddleware → profile extra → **SkillsMiddleware** → prompt caching → MemoryMiddleware → HumanInTheLoopMiddleware → UnsupportedContentMiddleware → 用户 middleware（按名替换）→ ToolExclusion（`deepagents/graph.py:820-970`）。
- **`FilesystemMiddleware` 与 `SubAgentMiddleware` 不可被 profile 剔除**（`deepagents/graph.py:249-260` `_REQUIRED_MIDDLEWARE`）。

**与 `langchain.agents.create_agent` 的关系**：`create_deep_agent` 是**上层封装**，最终调用 `create_agent`（`deepagents/graph.py:12`、`:989-1001`），只多了：内置文件工具 + `task` 工具 + 默认 subagent + skill/memory 加载 + 权限 + prompt caching。`langchain.agents.create_agent` 的签名在 `langchain/agents/factory.py:824-908`（三个重载），参数为 `model, tools, *, system_prompt, middleware, response_format, state_schema, context_schema, checkpointer, store, interrupt_before, interrupt_after, debug, name, cache, transformers`。deepagents 没有 `interrupt_before/after`、`transformers` 参数。

---

## 5. `AsyncSubAgent` 机制

`deepagents/middleware/async_subagents.py:34-79`：

```python
class AsyncSubAgent(TypedDict):
    name: str            # :61
    description: str     # :63
    graph_id: str        # :68
    url: NotRequired[str]          # :70
    headers: NotRequired[dict[str, str]]  # :77
```

- 语义：**远端 Agent Protocol server 上的子 agent**，通过 LangGraph SDK 跑成后台任务；主 agent 可以 monitor / update / cancel（`deepagents/middleware/async_subagents.py:36-58`）。
- 认证：平台端读 `LANGGRAPH_API_KEY` / `LANGSMITH_API_KEY` / `LANGCHAIN_API_KEY`；自建服务用 `headers`（`deepagents/middleware/async_subagents.py:44-48`）。
- 不给 `url` 时走进程内 ASGI transport，**只能从异步入口调用**（`ainvoke`）（`deepagents/middleware/async_subagents.py:50-57`）。
- 中间件：`AsyncSubAgentMiddleware(AgentMiddleware)`（`deepagents/middleware/async_subagents.py:840`），`__init__(self, *, async_subagents: list[AsyncSubAgent], system_prompt: str | None = None)`，其 `self.tools` 是自动生成的 5 个任务管理工具（start / check / update / cancel / list）。

**能否给子 agent 单独挂 middleware / 工具？**

| 子 agent 类型 | 单独 middleware | 单独工具 | 单独 skills | 证据 |
|---|---|---|---|---|
| `AsyncSubAgent`（远端） | ❌ | ❌ | ❌ | spec 只有 5 个字段（`deepagents/middleware/async_subagents.py:61-77`），没有 `middleware`/`tools`/`skills` 键；这些能力由**远端那个 agent 自己**决定 |
| `SubAgent`（本地声明式） | ✅ `middleware: NotRequired[list[AgentMiddleware]]` | ✅ `tools`（不给则继承父 agent 的） | ✅ `skills: NotRequired[list[str]]`（fork 模式禁止） | `deepagents/middleware/subagents.py:103`、`:115`、`:125` |
| `CompiledSubAgent` | 自行编译的 graph | 自己定 | 自己定 | `deepagents/middleware/subagents.py:199` |

本地 subagent 的 middleware 栈里也会插一个 `SkillsMiddleware(backend=backend, sources=subagent_skills)`（`deepagents/graph.py:730-734`），同样**不带 `tools=`**。

**我们仓库现状**（`graphs/supervisor.py`）：

```python
from deepagents import AsyncSubAgent, create_deep_agent        # :6
specs[name] = AsyncSubAgent(                                    # :102
    name=space, description=..., graph_id="domain_agent",
    url=_SERVER_URL, headers={"Authorization": f"Bearer {_service_token}"}, space=name,
)
create_deep_agent(                                              # :143
    model=model, system_prompt=MAIN_SYSTEM_PROMPT, tools=[*MAIN_TOOLS],
    backend=backend, context_schema=deepAgentContext,
    middleware=[TodoListMiddleware(), AsyncTaskGuard(specs), upload_manifest()],  # :154
    subagents=[*specs.values()],
    permissions=[FilesystemPermission(operations=["write"], paths=["/"], mode="deny")],
)
```

今天**没有传 `skills=`**，也没有任何 `SkillsMiddleware` 实例 → 技能机制目前完全没启用。

---

## 6. 结论分类：deepagents 已提供 vs 需要我们自己写

### 6.1 deepagents 已提供（可直接用）

| 能力 | 证据 |
|---|---|
| SKILL.md + frontmatter 的发现、解析、校验（name/description 规范、license/compatibility、allowed-tools） | `deepagents/middleware/skills.py:462`、`:562`、`:288-345` |
| 多根目录、后覆盖前、POSIX 路径、backend 抽象 | `deepagents/middleware/skills.py:206`、`:1080`、`:1198-1205`；`deepagents/graph.py:466-474` |
| 「name + description 摘要」注入 system prompt（渐进披露） | `deepagents/middleware/skills.py:1099-1116`、`:1138-1166`、`:873-914` |
| 全文按需加载（`read_file`）/ 主动钉住（`pinned_skills`） | `deepagents/middleware/_skill_tools.py:282-318`；`deepagents/middleware/skills.py:357`、`:1260-1281` |
| **skill → 工具可见性门控**（`include_tools` + `SkillToolResolver` + 披露记录 + 执行期二次确认） | `deepagents/middleware/skills.py:176-204`、`:1304-1420`；`deepagents/middleware/_skill_tools.py:203-262` |
| 动态加工具钩子 `wrap_model_call` / `request.override(tools=...)` | `langchain/agents/middleware/types.py:503`、`:203`、`:75-86` |
| 工具调用前判定钩子 `wrap_tool_call` / `awrap_tool_call` / `ToolCallRequest.override` | `langchain/agents/middleware/types.py:674`、`:756`；`langgraph/prebuilt/tool_node.py:133`、`:170` |
| 人工审批（任意工具） | `create_deep_agent(interrupt_on=...)` `deepagents/graph.py:287`、`:946-951`；`langchain/agents/middleware/human_in_the_loop.py:161`、`:209` |
| 供门控使用的公开查询函数 `disclosed_skill_tool_names` | `deepagents/middleware/skills.py:1416-1430` |
| 通过 middleware `.name` 原地替换内置中间件 | `deepagents/graph.py:210-244`、`:959` |

### 6.2 需要我们自己写（deepagents 不提供）

| 缺口 | 说明 |
|---|---|
| **MCP client / 工具装配** | deepagents 全包无 MCP（仅 2 处 docstring 文字，`deepagents/middleware/skills.py:180`、`:194`）。需要自己引入 `langchain-mcp-adapters` 或 MCP SDK，把 server → `BaseTool` 列表 |
| **skill → MCP 依赖的声明格式** | deepagents 只认 `metadata.include_tools`（空格分隔字符串，`deepagents/middleware/_skill_tools.py:46`）。「skill 声明 mcp_dependencies → 服务器名 + 工具名」需要自定义约定（可塞进 `metadata` 的另一个键，如 `mcp_dependencies`，因为 `metadata` 是自由 dict，`deepagents/middleware/skills.py:332-339`、`:562-596`），并自己解析 |
| **「激活」状态** | 无 skill 级激活字段。`_skill_tools_disclosed` 只覆盖最近一次模型调用的工具名，且每次重写（`deepagents/middleware/skills.py:381`、`:1342`、`:1365`） |
| **激活即授权的判定逻辑** | deepagents 只保证「没读过 skill 就看不见/调不了这个工具」（`deepagents/middleware/_skill_tools.py:282`、`:211-262`），**不保证**「读了就获得某项授权」。授权判定必须自己写 `wrap_tool_call` |
| **提示词的公开构造函数** | 只有常量 `SKILLS_SYSTEM_PROMPT`；三个槽位的渲染函数是私有的（`:1088`、`:1099`、`:1118`）。要定制只能整段替换模板并自己实现三个槽位 |
| **resolver 稳定性 / 缓存** | resolver 每次模型调用 + 每次工具调用都会跑（`deepagents/middleware/skills.py:1340`、`:1392`）；MCP session 生命周期、连接复用、失败降级都得自己管（docstring 还要求同一 thread 返回同一批工具以免破 prompt cache，`deepagents/middleware/skills.py:177-204`） |
| **权限模型** | `FilesystemPermission` 只管内置文件工具（`deepagents/graph.py:499-503`），不覆盖 MCP 工具 |
| **技能目录与运行时的接线** | 仓库现状 `graphs/supervisor.py:143` 未传 `skills=`、无 `SkillsMiddleware` 实例；`.agents/skills/*/SKILL.md` 目前只有 `name`/`description`（如 `.agents/skills/aegra/SKILL.md:1-8`、`.agents/skills/deep-agents-core/SKILL.md:1-4`），**没有 `metadata.include_tools`** |

---

## 7. 要支持「yuxi 式 skill 声明 `mcp_dependencies` → 运行时动态装配 MCP 工具 + 激活即授权」，我们至少要写多少代码、改哪里

### 7.1 最小可行方案（推荐）

**核心洞察：deepagents 的 `SkillToolResolver` 已经白送我们「动态装配工具」这一半**，我们只需要补三件事：MCP 连接管理、`mcp_dependencies` 解析、激活/授权判定。

按 AGENTS.md 的代码布局约束（只改 `custom/`、`graphs/`、`shared/`，测试放 `tests/`），建议这样切：

| # | 要写的东西 | 放哪 | 大致规模 | 关键点 |
|---|---|---|---|---|
| 1 | **MCP 工具装配器**：`(server, tool_names) -> list[BaseTool]`，负责建立/复用 MCP session、拉取 tool schema、转换成 `BaseTool` | 新建 `graphs/mcp/tool_loader.py`（或 `custom/mcp/loader.py`） | ~120-180 行 + 依赖 `langchain-mcp-adapters`（**需按 AGENTS.md 第 2 条用 ask-user-question 询问用户安装**） | 必须处理：连接超时、server 不可达时的降级（返回空列表而不是炸掉整轮）、按 server+session 复用连接、缓存 `tools/list` 结果 |
| 2 | **skill 依赖解析**：从 `SkillMetadata["metadata"]` 里读我们自定义的 `mcp_dependencies`（例如 `"linear:search,create_issue notion:search"`），映射成 resolver 的 include 名 → 工具清单 | `graphs/mcp/deps.py`（纯函数，无 IO） | ~40-60 行 | deepagents 只把 `metadata.include_tools` 当 include 名（`deepagents/middleware/_skill_tools.py:207`），所以我们有两个选择：(a) 沿用 `include_tools` 的名字空间，把 `mcp_dependencies` 解析成 include 名；(b) 自定义 include 名如 `mcp:linear` |
| 3 | **`SkillToolResolver` 实现**：`resolver(name, runtime) -> Sequence[BaseTool]`，把 include 名解析成实际工具（调 #1 + #2） | `graphs/mcp/resolver.py` | ~40-60 行 | 契约：同 name 同 thread 返回同一批工具（`deepagents/middleware/skills.py:177-204`）；必须返回 `BaseTool` 序列，否则 `TypeError`（`deepagents/middleware/_skill_tools.py:138-153`） |
| 4 | **激活状态记录 middleware**：`before_model`/`after_model` 里检测模型是否真的读了某个 skill（或 pinned），写进自定义 state 字段（如 `activated_skills: list[str]`） | `graphs/middleware/skill_activation.py` | ~60-100 行 | 复用 `_find_skill_reads` 的判据（成功的 `read_file` + `lc_source == "pinned_skill"`），但那是私有函数（`deepagents/middleware/_skill_tools.py:282`），所以要**自己重写一遍**（读 state 的 `skills_metadata` → 匹配 `read_file` 的 `file_path`） |
| 5 | **授权判定 middleware**：`wrap_tool_call` 里检查该工具是否属于已激活 skill；不属于 → 返回拒绝 ToolMessage | `graphs/middleware/skill_activation.py`（与 #4 同文件更省） | ~40-80 行 | 用 `request.tool_call["name"]`、`request.state`；签名见 `langchain/agents/middleware/types.py:674`；可以配合 `disclosed_skill_tool_names(state)`（`deepagents/middleware/skills.py:1416`）做二次确认 |
| 6 | **接线**：在 `create_deep_agent` 里传 `skills=[...]` + `middleware=[SkillsMiddleware(backend=..., sources=..., tools=resolver), SkillActivationMiddleware(...)]` | `graphs/supervisor.py`（当前 `create_deep_agent` 调用在 `:143`，`middleware=[...]` 在 `:154`） | ~15-30 行 | 必须自己构造 `SkillsMiddleware`（名字要等于 `"SkillsMiddleware"`）才会**原地替换**默认实例（`deepagents/graph.py:210-244`）；默认实例不带 `tools=`（`deepagents/graph.py:934`） |
| 7 | **测试** | `tests/unit/test_skill_mcp.py`（+ 必要时 `tests/unit/test_skill_activation.py`） | ~100-150 行 | 必须 mock MCP server 或用假 resolver；**不能**连真实 MCP 服务 |

**合计：约 400-700 行新代码 + 1 个新依赖 + 5-6 个文件。** 核心复杂度不在 deepagents 集成（那部分几乎免费），而在 **MCP 连接生命周期**、**失败降级**和**并发/幂等**（AGENTS.md 第 5 条：后端要考虑安全性、幂等性、并发）——尤其是 resolver 在**每次模型调用和每次工具调用**都会被调用（`deepagents/middleware/skills.py:1340`、`:1392`），绝不能每次都重新连 MCP。

### 7.2 更省事的备选（如果不需要 MCP）

如果只想要「skill → 授权一批本地工具（不接 MCP）」，那 **#1、#2 都可以省掉**：直接把工具名写进 frontmatter 的 `metadata.include_tools`（deepagents 原生支持，`deepagents/middleware/_skill_tools.py:46`），自建一个 `SkillsMiddleware(tools=[...])` 实例即可，**几乎零新代码**。代价是工具集是静态的、必须启动时就知道全部工具名。

### 7.3 建议的实现顺序（每步可独立验收）

1. 先做 #6 的最小接线：传 `skills=[...]`，确认 `SKILL.md` 能被 `read_file` 读到并出现在 system prompt 摘要里（只验证 `deepagents/middleware/skills.py:1099-1116` 这条链路）。
2. 再做 #3 + 一个假 resolver（返回硬编码工具列表），验证「读了 skill 才看得见工具、调了才执行」的门控生效（`deepagents/middleware/skills.py:1304-1393`）。
3. 然后做 #4 + #5，把「激活」语义和授权判定补上——这一步才需要自己重写 `_find_skill_reads` 的判据。
4. 最后做 #1 + #2，接真 MCP。

### 7.4 需要用户拍板的问题

1. **是否允许新增依赖**（`langchain-mcp-adapters` 或官方 MCP SDK）？AGENTS.md 第 2 条要求用 ask-user-question 询问。
2. **`mcp_dependencies` 放 frontmatter 的哪里**？建议 `metadata.mcp_dependencies`，理由：`metadata` 是自由 dict（`deepagents/middleware/skills.py:332-339`），不会与 deepagents 的 `include_tools` 解析冲突（`deepagents/middleware/_skill_tools.py:46`）。
3. **MCP server 地址/凭据从哪来**？需要一份配置（`shared/config.py`）+ 凭据托管（不能进 git；后端安全性要求）。
4. **MCP 工具是否要落 `permissions` 体系**？现有 `FilesystemPermission` 管不到它们（`deepagents/graph.py:499-503`），是另起一套还是统一到一个 `ToolPermission` 模型，需要决策。

---

## 8. 本次调研没有覆盖 / 未验证的点

- 没有实际跑起来验证（纯静态读码），「`wrap_model_call` 里 `override(tools=...)` 加的工具必须配 `wrap_tool_call`」这条是从 `langchain/agents/factory.py:127` 的错误文案推断的，**建议在实现时用一个最小 agent 实测**。
- 没有验证 `SkillToolResolver` 返回的 MCP 工具在 **Anthropic inline 工具块** 模型（`deepagents/middleware/_skill_tools.py:55`）上的 schema 兼容性路径（`_discard_rejected_schemas`，`:372`；`_anthropic_tool_addition`，`:422`）。
- 没有评估 MCP server 数量多时的连接池规模与超时策略。
- 没有核对 `deepagents` 0.7.x 后续版本是否已加入 MCP 支持（本次只看 0.7.23 的本地安装）。
