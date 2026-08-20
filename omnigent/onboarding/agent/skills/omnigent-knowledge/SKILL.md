---
name: omnigent-knowledge
description: 关于 Omnigent 配置格式、执行器类型、技能/工具结构及约定的深度参考。当需要查阅平台工作原理时加载。
---

# Omnigent 知识库

## 什么是 Omnigent？

Agent plane 是一个服务器，通过 OpenResponses 兼容 API 来托管、管理和执行代理。用户可以创建**代理目录**（也称为代理镜像），其中包含配置、指令、技能和工具。服务器会加载这些目录并通过 HTTP 提供服务。

## 代理目录结构

```
my-agent/
├── config.yaml          # 必需 — 代理规范
├── AGENTS.md            # 推荐 — 指令/人格
├── skills/              # 可选 — 按需加载的技能
│   └── <dir>/           # 自由格式；技能名称来自 SKILL.md
│       └── SKILL.md
├── tools/               # 可选 — 打包的工具
│   ├── python/          # 本地 Python 工具（自动发现 *.py）
│   ├── typescript/      # 本地 TypeScript 工具（自动发现 *.ts）
│   └── mcp/             # MCP 服务器声明（*.yaml）
└── agents/              # 可选 — 子代理目录（递归）
    └── <dir>/           # 自由格式；子代理名称来自 config.yaml
        ├── config.yaml
        └── ...
```

## config.yaml 参考

唯一必需的文件。除 `spec_version` 外，所有字段均为可选。

```yaml
spec_version: 1               # 必需，必须为 1

name: my-agent                # 显示名称
description: Does X and Y.    # 单行摘要

# 指令 — 文件路径或内联文本。
# 默认：在代理目录中查找 AGENTS.md。
instructions: AGENTS.md

executor:
  # 必需区域。type 必须是以下之一：claude_sdk | agents_sdk | omnigent。
  # 不存在 `llm` 执行器类型。
  type: claude_sdk     # Anthropic Claude SDK，进程内（最简单）
  # type: agents_sdk   — OpenAI Agents SDK，进程内
  # type: omnigent     — 子进程 harness；需要下面的 config.harness

  # 仅适用于 type: omnigent — 选择运行循环的 harness。
  # 可选值：claude-native | claude-sdk | codex-native | codex |
  #         openai-agents | open-responses | pi
  # config:
  #   harness: claude-native
  #   permission_mode: bypassPermissions   # claude-native 无头模式
  #   yolo: true                           # codex-native 无头模式

  # 模型是可选的 — 省略则使用所配置提供商的默认模型。
  # 需要时可直接在 executor 上固定一个：
  # model: anthropic/claude-sonnet-4-20250514   # LiteLLM 提供商/模型
  # model: databricks-claude-opus-4-7           # 或服务端点名称
  # connection:                                 # 提供商凭据
  #   api_key: ${ANTHROPIC_API_KEY}
  # auth:                                        # 或 Databricks 配置文件认证
  #   type: databricks
  #   profile: oss

  timeout: 3600        # 任务截止时间（秒）（默认：3600）
  max_iterations: 1000 # 每个任务的最大 LLM 调用次数（默认：1000）

# os_env — 授予文件系统/Shell 访问权限（harness 代理）。暴露
# sys_os_read / sys_os_write / sys_os_edit / sys_os_shell。
os_env:
  type: caller_process
  cwd: .
  sandbox:
    type: none         # 或 linux_bwrap / darwin_seatbelt 进行沙箱化

# guardrails — 运行时策略门控（可选）。
guardrails:
  ask_timeout: 86400   # 等待审批提示的秒数
  policies:
    blast_radius:
      type: function
      function:
        path: omnigent.inner.nessie.policies.blast_radius

interaction:
  conversational: true   # 维护对话历史（默认：true）
  modalities:
    input: [text, image, file]   # 默认：[text]
    output: [text]               # 默认：[text]

tools:
  # 此代理可以生成的子代理（agents/ 子代理的声明名称）
  agents:
    - researcher
    - summarizer

  # 内置工具 — 字符串名称或带配置的字典
  builtins:
    - web_search                 # 根据模型提供商自动检测后端
    - terminal_run               # 作用域限定于对话的持久 bash shell
    - upload_file
    - search_conversations

  timeout: 60          # 默认工具超时时间（秒）

params:                # 任意键值对（技能/工具可读取）
  max_results: 10
```

## 执行器类型

| 类型 | 使用时机 | 工作原理 |
|------|------------|--------------|
| `claude_sdk` | 新的简单代理；现有 Claude SDK 代码 | 进程内 Anthropic Claude SDK；自行管理循环 |
| `agents_sdk` | 新的简单代理；现有 OpenAI Agents SDK 代码 | 进程内 OpenAI Agents SDK 运行器 |
| `omnigent` | 编码/CLI harness、Shell + 文件工具、子代理 | 生成由 `config.harness` 选择的子进程 harness |

**不存在 `llm` 执行器类型** — 唯一有效的值是 `claude_sdk`、`agents_sdk` 和 `omnigent`。对于**大多数新的简单代理**，使用 `claude_sdk`（或 `agents_sdk`）— 进程内，无需额外配置。当代理需要特定 harness、Shell/文件访问或子代理时，使用 `omnigent`；它**需要** `config.harness`：

| `config.harness` | 说明 |
|------------------|------------|
| `claude-native`（别名 `claude`） | Claude Code — 完整的编码工具，原生权限 |
| `claude-sdk` | Claude Agent SDK 循环 |
| `codex-native` / `codex` | Codex CLI / harness |
| `openai-agents` | OpenAI Agents harness（任何网关模型） |
| `open-responses` | OpenResponses 兼容 harness |
| `pi` | 无头多模型工作器（桥接 `sys_os_*` 工具） |

## AGENTS.md 格式

自由格式的 Markdown。这将成为系统提示中由代理编写的部分；Omnigent 可能在运行时追加框架拥有的生命周期或元数据指令。最佳实践：

- 以清晰的身份陈述开头（“你是一个……”）
- 列出能力和约束
- 按名称引用技能（“你有一个名为 deep-research 的技能”）
- 如有子代理则引用（“你可以生成 fact_checker 代理”）
- 保持聚焦 — 模型在每一轮都会读取此内容

## 技能格式

每个技能位于 `skills/<dir>/SKILL.md` 中（目录名称是自由格式的，不必与技能的 `name` 匹配）：

```markdown
---
name: deep-research
description: 使用网络搜索和来源综合深入调查一个主题。
---

研究一个主题时：

1. 首先使用网络搜索进行广泛搜索...
2. 交叉引用多个来源...
```

规则：
- 带有 `name` 和 `description` 的 YAML frontmatter（两者均必需）
- `name` 必须为小写，并使用 `[a-z0-9-]+`；不必与目录名称匹配（目录是技能文件加载的位置）
- 正文是代理按需加载的 Markdown 指令
- 在 AGENTS.md 或 config.yaml 中引用

## 工具

### 内置工具

调用 `list_builtin_tools` 获取当前可用的内置工具集及其描述。不要依赖硬编码列表 — 随时可能添加新工具。

**工具推荐指南：**

- “我想要一个研究代理” → `web_search` + `web_fetch`
- “我想要一个编码代理” → `terminal_run` + `upload_file`
- “我想要一个数据分析代理” → `terminal_run` + `upload_file` + `download_file`
- “我想要一个对话助手” → 无需工具（或使用 `web_search` 获取最新信息）
- “我想要一个可以访问外部 API 的代理” → 考虑 MCP 服务器（见下文）

### MCP 服务器（外部工具集成）

MCP（模型上下文协议）允许代理连接到外部服务 — 数据库、API、Slack、GitHub 等。每个 MCP 服务器在 `tools/mcp/` 中声明为一个 YAML 文件：

```
my-agent/
  tools/
    mcp/
      github.yaml
      slack.yaml
```

**MCP 服务器配置格式**（`tools/mcp/github.yaml`）：

```yaml
transport: http
url: https://mcp-server.example.com/sse
headers:
  Authorization: Bearer ${GITHUB_TOKEN}
```

- `transport`：必须为 `http`
- `url`：MCP 服务器的 SSE 端点 URL
- `headers`：可选的认证头（使用 `${ENV_VAR}` 处理密钥）

**何时推荐 MCP：**

- 用户想要连接到外部服务（数据库、API、SaaS 工具）
- 用户提到 Slack、GitHub、Jira、Postgres 等
- 内置工具未涵盖该集成

**查找 MCP 服务器：** 使用 `web_search`（如果可用）或 `web_fetch` 搜索可用的 MCP 服务器。好的起点：
- https://modelcontextprotocol.io — 官方 MCP 目录
- https://github.com/modelcontextprotocol — 官方 GitHub 组织
- 搜索“<服务名称> MCP server”（例如“Slack MCP server”、“Postgres MCP server”）

如果用户提到他们想要连接的特定服务，请使用 `web_search` 或 `web_fetch` 查找是否存在对应的 MCP 服务器以及如何配置。

**告知用户的内容：** MCP 服务器是通过 HTTP 暴露工具的外部进程。用户需要单独运行 MCP 服务器（或使用托管的服务器），并在配置中提供 URL。

### 本地工具（自定义 Python/TypeScript）

`tools/python/` 中的 Python 文件会被自动发现。这些文件中每个带有 `@tool` 装饰器的模块级函数都会成为一个单独的工具 — 一个文件可以导出多个工具。装饰器从函数的类型提示和 Google 风格 docstring 中派生 JSON Schema。

```python
# tools/python/my_tools.py
from omnigent.tools import tool


@tool
def my_tool(text: str, count: int = 1) -> str:
    """
    将文本重复 count 次。

    Args:
        text: 要重复的文本。
        count: 重复次数（默认 1）。
    """
    return text * count
```

编写规则：

- 装饰**模块级**函数 — 不能是类方法、lambda 或嵌套函数（装饰器在装饰时以清晰错误拒绝这些情况）。
- 参数的类型提示驱动面向 LLM 的 JSON Schema。使用具体类型 — `Any` 和 `object` 会产生无验证的宽松 Schema。
- 函数名称成为面向 LLM 的工具名称。名称不能与内置工具或同一代理中的其他自定义工具冲突（冲突会在代理加载时大声失败）。
- 支持 `def` 和 `async def`。同步 `def` 函数体会自动包装在 `asyncio.to_thread` 中，以免阻塞事件循环。
- Pydantic `BaseModel` 参数是一等公民 — 它们会被正确展开到 Schema 中，并带有完整验证。

**何时推荐本地工具：** 当用户需要内置工具或 MCP 服务器未涵盖的自定义逻辑时。

## 示例：最小代理

```yaml
spec_version: 1
name: my-assistant
description: 一个乐于助人的助手。
executor:
  type: claude_sdk
instructions: |
  你是一个乐于助人的助手。清晰简洁地回答问题。
```

这是最简单的有效代理 — 一个名称、一个执行器和指令。没有固定模型，因此使用所配置提供商的默认模型。没有技能、没有工具、没有子代理。

## 示例：带工具和技能的研究代理

```yaml
spec_version: 1
name: researcher
description: 一个搜索网络并综合研究结果的研究代理。
executor:
  type: agents_sdk
tools:
  builtins:
    - web_search
    - upload_file
interaction:
  modalities:
    input: [text, file]
    output: [text]
instructions: AGENTS.md
```

## 子代理（多代理系统）

代理可以生成子代理来委派任务。子代理是拥有自己 config.yaml 的完整代理，位于 `agents/` 目录中：

```
my-agent/
  config.yaml
  AGENTS.md
  agents/
    researcher/
      config.yaml        # 子代理规范 — 声明 name: researcher
    fact-check-worker/
      config.yaml        # 声明 name: fact-checker（目录可以不同）
```

### 声明子代理

父代理的 config.yaml 在 `tools.agents` 下列出子代理名称：

```yaml
tools:
  agents:
    - researcher
    - fact-checker
  builtins:
    - web_search
```

每个名称必须是 `agents/` 下子代理声明的 `name`；其所在目录可以不同。**父代理**必须使用 `executor.type: omnigent` — 这提供了生成工具。每个子代理都是完整的代理，可以使用任何执行器（`claude_sdk`、`agents_sdk` 或 `omnigent`）。

### 子代理配置

每个子代理都有自己的完整 config.yaml：

```yaml
# agents/researcher/config.yaml
spec_version: 1
name: researcher
description: 在网络上搜索信息的子代理。
executor:
  type: claude_sdk
tools:
  builtins:
    - web_search
    - web_fetch
instructions: |
  你是一个研究员。当给定一个主题时，搜索网络
  并返回带有来源的摘要。
```

### 生成机制

当声明了子代理时，父代理会自动获得 `sys_session_send`（单数）、`check_task` 和 `sys_cancel_task` 工具。父代理的 AGENTS.md 应引用它们：

```markdown
你有两个可以委派任务的子代理：
- **researcher** — 在网络上搜索信息
- **fact-checker** — 用证据验证声明

调用 `sys_session_send(type="<name>", input="<task>")` 来
派发一个。在同一响应中发出多个 `sys_session_send` 工具调用
可以并行运行子代理。每个结果在就绪时自动作为系统消息
送达 — `check_task` 用于轮询，`sys_cancel_task` 用于中止。
```

### 何时推荐子代理

- 用户想要专业化角色（研究员 + 摘要器 + 审查员）
- 用户想要并行执行（同时搜索多个来源）
- 用户想要关注点分离（每个子代理有聚焦的指令）

**对于简单代理，子代理是过度设计。** 仅当用户描述了具有不同步骤或角色的工作流时才建议使用。

## 运行代理

创建代理目录后：

```bash
# 启动服务器并预注册代理
ap server --agent ./my-agent/

# 或部署到正在运行的服务器
ap deploy ./my-agent/ --server http://localhost:6767
```