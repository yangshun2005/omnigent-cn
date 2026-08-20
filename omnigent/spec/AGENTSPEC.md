# Agent 镜像规范

**Agent 镜像**是一个目录，它完整描述了一个 Agent——其身份、指令、LLM 配置、工具、技能，以及可选的子 Agent。它是一个自包含、可移植的产物。服务器将其存储为 tarball；规范层将其解压并解析为类型化的 `AgentSpec`。

本文档定义了该格式。`spec/` 模块（`types.py`、`parser.py`、`validator.py`、`tar_utils.py`）是权威实现。

---

## 目录结构

```
my-agent/
├── config.yaml          必需 — LLM 配置、交互契约、工具
├── AGENTS.md            可选 — Agent 身份和行为指令
├── skills/              可选 — Agent 技能
│   └── <dir>/           自由形式；技能名称来自 SKILL.md
│       └── SKILL.md
├── tools/               可选 — 打包的工具
│   ├── python/          本地 Python 工具（自动发现）
│   │   └── *.py
│   ├── typescript/      本地 TypeScript 工具（自动发现）
│   │   └── *.ts
│   └── mcp/             MCP 服务器声明
│       └── *.yaml
└── agents/              可选 — 子 Agent 镜像（递归）
    └── <dir>/           自由形式；子 Agent 名称来自 config.yaml
        ├── config.yaml
        └── ...
```

解析器会忽略上述未列出的任何文件或目录。

---

## config.yaml

唯一必需的文件。除 `spec_version` 外，所有顶层键都是可选的。

```yaml
spec_version: 1               # 必需；必须为 1

name: my-agent                # 显示名称
description: 执行 X 和 Y。   # 可选的自由格式描述
instructions: AGENTS.md       # 内联文本或文件路径（默认：AGENTS.md）

llm:
  model: openai/gpt-5.4       # 如果存在 llm 块则必需；LiteLLM 格式
                              # 示例：openai/gpt-5.4, openai/o4-mini,
                              #   anthropic/claude-opus-4-6,
                              #   google/gemini-2.5-pro
  max_completion_tokens: 4096 # 可选；限制总输出，包括推理令牌
  reasoning_effort: medium    # 可选；low | medium | high

interaction:
  conversational: true        # 跨轮次维护历史记录（默认：true）
  modalities:
    input: [text, image, file]  # 默认：[text]
    output: [text]              # 默认：[text]

tools:
  agents:                     # 此 Agent 被允许调用的子 Agent
    - researcher              # 子 Agent 声明的名称（参见 agents/）

params:                       # 任意键值；技能和工具可读取
  max_results: 10             # 运行时不解释
  prefer_recent: true
```

### `interaction` 轴

| 字段 | 含义 | 作用方 |
|---|---|---|
| `conversational` | 运行时维护轮次历史；前端显示聊天线程 | 运行时 + 前端 |
| `modalities` | Agent 支持的输入/输出内容类型 | 前端 |

所有 Agent 都是可中断的并支持流式传输——无论 Agent 配置如何，运行时始终提供这两项功能。

### `interaction.modalities`

声明 Agent 接受和产生的内容类型。完全省略该块等同于 `input: [text], output: [text]`。省略一侧则将该侧默认为 `[text]`。

**支持的输入模态：**

| 值 | 含义 |
|---|---|
| `text` | 纯文本（始终是基线） |
| `image` | 图像（jpg、png 等），通过视觉处理 |
| `audio` | 音频输入 |
| `video` | 视频输入 |
| `file` | 文档/数据文件（PDF、docx、csv、代码），通过文档理解处理 |

**支持的输出模态：**

| 值 | 含义 |
|---|---|
| `text` | 文本响应（始终是基线） |
| `image` | 生成的图像 |
| `audio` | 生成的语音/音频 |

`file` 在 v1 中不是受支持的输出模态（参见“尚未实现”）。

前端使用模态来决定显示哪些 UI 功能——文件上传按钮、图像选择器、音频录制器等。运行时使用它们来验证底层模型是否实际支持所请求的模态。

### `tools.agents`

声明此 Agent 被允许调用哪些子 Agent。此处列出的任何名称必须与在 `agents/` 下发现的子 Agent 的 `name` 匹配。该名称是子 Agent 自身 `config.yaml` 中声明的名称，不必与其目录名相同——`agents/web-researcher/config.yaml` 可以声明 `name: researcher`，然后 `tools.agents` 列出 `researcher`。

子 Agent 的资源仍相对于其目录解析：其技能、本地工具和嵌套的 `agents/` 从其自身目录读取，而不是从父目录读取。在 `tools.agents` 中列出 Agent 就足以调用它——无需额外的内置声明。

### `tools.builtins`

启用 omnigent 提供的内置工具。每个条目要么是纯字符串（工具名称，无需配置），要么是包含 `name` 和工具特定配置字段（API 密钥、引擎 ID 等）的字典：

```yaml
tools:
  builtins:
    - web_search                           # 字符串 — 自动检测后端
    - name: web_search                     # 字典 — 显式 Google 配置
      api_key: ${GOOGLE_SEARCH_API_KEY}
      engine_id: ${GOOGLE_SEARCH_ENGINE_ID}
    - name: web_search                     # 字典 — 显式 Perplexity
      search_provider: perplexity
      api_key: ${PERPLEXITY_API_KEY}
    - name: web_search                     # 字典 — 显式 Nimble
      search_provider: nimble
      api_key: ${NIMBLE_API_KEY}
      # 可选：max_results (1-100, 默认 5)；search_depth (lite | deep)
```

键可以硬编码或使用 `${ENV_VAR}` 引用（由客户端在部署时解析，而非服务器在运行时解析——规范是自包含的）。

**`web_search` 后端选择：**

- **OpenAI 模型：** `web_search` 无需任何配置即可自动工作——它使用 OpenAI 原生的 `web_search_preview`（服务器端）。只需将 `- web_search` 添加到 builtins 即可。
- **其他模型：** 必须将 `search_provider` 设置为 `"google"`、`"perplexity"` 或 `"nimble"` 并提供凭据。所有配置均来自规范（无环境变量回退）。
- **Nimble**（`search_provider: nimble`）：从 Nimble 的 AI 搜索 API 返回标题、URL 和摘要的排名列表。需要 `api_key`；可选的 `max_results`（1-100，默认 5）和 `search_depth`（`lite` 默认，或 `deep`）。适用于任何非 OpenAI 模型。

**`web_fetch` — 零配置网络研究：** 生成一个带有 `terminal_run` 的内部子 Agent，使用纯 HTTP 搜索网络并抓取页面。无需 API 密钥——适用于任何模型提供商。子 Agent 继承父级的 LLM 模型和凭据。仅适用于默认的 `llm` 执行器。

```yaml
tools:
  builtins:
    - web_fetch                            # 无需配置
```

---

## 指令

注入系统提示符的自由格式文本。定义个性、约束和行为准则。

`config.yaml` 中的 `instructions` 键控制指令的来源：

| `instructions` 值 | 行为 |
|---|---|
| *(省略)* | 如果存在，则从 Agent 根目录读取 `AGENTS.md` |
| `path/to/file.md` | 读取相对于 Agent 根目录的该路径下的文件 |
| `"You are a helpful assistant."` | 将字符串用作内联指令 |

解析：如果该值匹配相对于 Agent 根目录的现有文件，则使用文件内容。否则，将该值视为内联文本。

```markdown
你是一名研究助理。始终引用来源。在深入之前先提出一个澄清性问题。不确定时，请说明。
```

不进行机器解析——整个内容（文件或内联）作为指令传递给模型。可选；如果不存在，模型不会收到 Agent 级别的系统提示符（API 的按请求 `instructions` 仍然适用）。

这是系统提示符中可移植的、用户编写的部分。在运行时，Omnigent 可能会在 Agent 级别和按请求的指令之后追加小的框架拥有的生命周期或元数据指令。这些附加内容不属于 `AgentSpec`，不得编码到 Agent 镜像中。

---

## 技能 — `skills/<dir>/SKILL.md`

技能是 Agent 可以按需加载的命名指令块。每个技能都位于 `skills/` 下的自己的子目录中。目录名是自由形式的；技能的身份来自其 frontmatter 中的 `name`，两者不必匹配。

```markdown
---
name: deep-search
description: 在网络上和 arxiv 上搜索某个主题的来源。
---

当被要求研究一个主题时：
1. 使用 search.web 获取一般上下文。
2. 使用 arxiv.search 获取学术论文。
3. 在综合之前至少收集 3 个来源。
```

**Frontmatter 字段：**

| 字段 | 必需 | 约束 |
|---|---|---|
| `name` | 是 | 最多 64 个字符；小写字母、数字、连字符；不必与目录名匹配 |
| `description` | 是 | 最多 1024 个字符；何时使用此技能的单行描述 |

frontmatter 之后的所有内容都是传递给模型的 markdown 内容。

---

## MCP 工具 — `tools/mcp/<name>.yaml`

声明 Agent 可以使用的 MCP 服务器。

仅支持 HTTP（SSE）传输。

```yaml
name: my-service
description: 内部服务工具。
url: http://localhost:9000/mcp
headers:                      # 可选标头
  Authorization: Bearer ${API_KEY}
```

**必需字段：** `name`、`transport`、`url`

**可选字段：**

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `description` | 字符串 | *(无)* | 人类可读的摘要 |
| `headers` | 映射 | `{}` | HTTP 标头；支持 `${ENV_VAR}` 展开 |
| `timeout` | 整数（秒） | *(见下文)* | 每个工具的超时覆盖；`None` 继承 `tools.timeout` |
| `retry` | 对象 | *(见下文)* | 每个工具的重试覆盖；`None` 继承 `tools.retry` |

**超时默认值：** 当省略 `timeout`（或为 `None`）时，应用 MCP SDK 默认值：初始 HTTP 连接握手为 **5 秒**，每次 SSE 事件读取为 **300 秒（5 分钟）**。设置显式的 `timeout` 会将两个值都覆盖为相同的秒数。

**安全说明 — 上传的捆绑包不会展开 `${VAR}`：**
`headers`、`env` 和连接块中的 ``${VAR}`` 引用在客户端/注册边界（`omnigent.cli._resolve_bundle_env_vars`）针对规范作者*自己*的环境解析，绝不会在运行时由服务器或运行器为租户上传的（会话范围的）捆绑包解析。针对服务器进程环境展开上传规范的 ``${VAR}`` 将允许任何租户通过引用指向攻击者 URL 的标头中的变量来窃取服务器端机密（W7-3）。只有操作员编写的模板 Agent（`--agent`、内置；`Agent.session_id is None`）在服务器端展开。

**安全说明 — SSRF 风险：** omnigent 服务器向配置的 `url` 发出出站 HTTP 请求。目前没有应用程序级别的 URL 验证（例如阻止私有 IP 或云元数据端点）。在多租户或不受信任的捆绑包环境中，使用网络级别的控制（出口代理、网络策略）来限制服务器进程可以访问的目的地。

---

## 本地工具 — `tools/python/*.py` / `tools/typescript/*.ts`

`tools/python/` 和 `tools/typescript/` 下的 Python 和 TypeScript 文件会被自动发现。工具名称源自文件名（`arxiv_search.py` → `arxiv.search`）。

运行时加载这些文件并将其公共函数公开为工具。Schema 从类型提示和文档字符串中推断。有关确切的加载约定，请参阅运行时文档。

---

## 子 Agent — `agents/<dir>/`

`agents/` 下的每个子目录本身都是一个完整的 Agent 镜像（递归）。父级通过 `tools.agents` 声明其被允许调用哪些子 Agent，使用每个子 Agent 声明的 `name`——其所在的目录可能不同。

```
parent/
├── config.yaml          tools.agents: [researcher, critic]
└── agents/
    ├── researcher/      config.yaml 声明 name: researcher
    │   ├── config.yaml
    │   └── skills/
    └── code-critic/     config.yaml 声明 name: critic
        ├── config.yaml  （目录和名称不同 — 两者都能正常解析）
        └── skills/
```

**解析规则：**

1. 被调用的名称必须出现在 `tools.agents` 中——未列出的名称在调用时会被拒绝。
2. 运行时根据调用 Agent 自身 `agents/` 下发现的子 Agent 来解析该名称——匹配每个子 Agent 声明的 `name`，该名称不必等于其目录名。其技能、本地工具和嵌套的 `agents/` 从其被解析的目录加载。没有全局注册表，也没有父级遍历。
3. 子 Agent 默认是隔离的——它们只能看到自己 `config.yaml` 中声明的工具。v1 不支持工具继承。
4. 每次子 Agent 调用都会在父级 span 下产生自己的跟踪 span。

---

## 验证规则

验证器（`validator.py`）强制执行：

- `spec_version` 必须为 `1`
- 如果存在 `llm` 块，则 `llm.model` 必须存在
- 技能 `name`：最多 64 个字符，模式 `[a-z0-9-]+`
- 技能 `description`：最多 1024 个字符
- MCP 配置必须具有 `transport: http` 和非空的 `url`（检查存在性，而非格式）
- `skills/` 下没有重复的技能名称
- `tools/mcp/`、`tools/python/` 和 `tools/typescript/` 下没有重复的工具名称
- `tools.agents` 中的每个名称必须是 `agents/` 下发现的子 Agent 的声明 `name`（目录名可能不同）

---

## 关键设计决策

- **纯文件系统层。** `spec/` 模块接收一个 `Path` 并返回一个 `AgentSpec`。无网络、无数据库、无存储感知。服务器（捆绑包上传/解压）与解析是分开的。

- **列出 Agent 就足以调用它。** 不需要显式的 `agent.call` 内置。如果名称出现在 `tools.agents` 中，运行时会自动将其公开为可调用工具。

- **仅允许列表。** 未在 `tools.agents` 中列出的 Agent 在调用时会被拒绝。v1 中没有拒绝列表，也没有通配符。

- **子 Agent 是隔离的。** 每个子 Agent 只能看到自己的工具。v1 中不继承父级工具。

- **纯数据类。** `AgentSpec` 和相关类型是数据类，不是 ORM 模型。此层没有数据库感知。

---

## 尚未实现

- **`interaction.schema`** — Agent 的结构化 I/O 契约。存在时，运行时根据声明的字段类型验证输入和输出。已推迟；目前所有 Agent 默认为非结构化聊天 I/O。

  计划形态：
  ```yaml
  interaction:
    schema:
      types:                    # 可重用的自定义类型定义
        my_type:
          field_a: string
          field_b: int?
      inputs:                   # 输入验证 schema（字段：类型）
        message: string
      outputs:                  # 输出验证 schema（字段：类型）
        reply: markdown
        sources: list[my_type]
  ```

  内置字段类型：`string`、`int`、`float`、`bool`、`markdown`、`url`、`datetime`、`code`、`json`（逃生舱）、`list[T]`、`T?`（可选）。在 `schema.types` 下定义的自定义类型可在任何内置类型有效的地方重用。嵌套在 `interaction` 下的理由：前端和运行时需要从一个块中读取执行语义和 I/O 形态。

- **类型继承** — `base: citation` 用于在 `schema.types` 中扩展内置类型。v1 中所有类型都是扁平的。

- **`agent.map` / `agent.spawn`** — 子 Agent 的批量和并行扇出。推迟到 v2。

- **内置工具：`search.web`、`code.execute`、`memory.*`** — 标准化的运行时提供的工具。接口和可用性将很快定义。

- **内存策略声明** — 用于同意提示和范围声明的 `memory:` 块。在 v1 中，内存纯粹是工具关注点。

- **子 Agent 上的 `when:` 路由提示** — `tools.agents` 条目中的声明性提示，描述何时调用每个子 Agent。v1 中由技能内容处理路由。

- **子 Agent 的工具继承** — `inherit_tools: true` 将受限的工具允许列表传递给子 Agent。隔离是 v1 中唯一的模型。

- **技能版本控制** — 技能或整个镜像的版本号，超出 `spec_version: 1`。

- **`interruptible` 标志** — v1 中所有 Agent 都是可中断的。可能会在以后添加具有部分结果语义和从检查点恢复的按 Agent 标志。

- **`streaming` 标志