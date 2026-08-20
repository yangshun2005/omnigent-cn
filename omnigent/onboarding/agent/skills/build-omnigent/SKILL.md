---
name: build-omnigent
description: 用于生成有效 Omnigent 代理目录的模式和模板。准备创建文件时加载。
---

# 代理生成

使用这些模式来生成有效的代理目录。始终生成所需的最少文件集——不要过度设计。

以下每个模板都已使用与 `omnigent server` 相同的解析器/验证器进行了验证。如果你的环境暴露了 `validate_agent` 工具（专门的代理编写环境会暴露），请在生成文件后运行它以确认规范能加载。如果你需要更深入的字段参考（执行器类型、os_env、防护栏、沙箱），请加载 **`omnigent-knowledge`** 技能。

## 步骤 1：选择目录名称

使用 kebab-case 格式的代理名称：`my-research-agent/`

## 步骤 2：生成 config.yaml

始终包含：
- `spec_version: 1`
- `name`（小写，允许连字符）
- `description`（一句话）
- `instructions` — 指向文件的路径（默认为 `AGENTS.md`）或内联文本。（`prompt:` 是接受的别名；如果两者都设置，`instructions:` 优先。）
- `executor` — 代理如何运行。参见步骤 2a。

如果需要，包含：
- `tools.builtins` — 内置工具。当前集合为 `download_file`、`export_agent`、`list_files`、`search_conversations`、`upload_file`、`web_fetch`、`web_search`。如果 `list_builtin_tools` 工具可用，请调用它以获取权威的实时集合，而不是依赖此列表。
- `tools.agents` — 子代理，按其各自在 `agents/` 下声明的 `name` 引用（子代理的目录名称可能与其名称不同）。
- `os_env` — 为 harness 代理提供文件系统/Shell 访问权限（参见支持 shell 的模板）。
- `interaction.modalities` — 如果代理处理图像或文件。
- `guardrails` — 运行时策略门控（参见 `omnigent-knowledge`）。

## 步骤 2a：选择执行器

`executor.type` 必须是 **`claude_sdk`**、**`agents_sdk`** 或 **`omnigent`** 之一。**没有 `llm` 执行器** — 不要使用它。

| 需求 | executor |
|------|----------|
| 一个全新的、简单的 LLM 代理（默认） | `claude_sdk`（Anthropic）或 `agents_sdk`（OpenAI），进程内 |
| 现有的 Claude SDK / OpenAI Agents SDK 代码 | `claude_sdk` / `agents_sdk` |
| CLI/编码 harness、shell + 文件工具、子代理 | `omnigent` + 一个 `config.harness` |

当 `executor.type: omnigent` 时，**`config.harness` 是必需的**，并且必须是以下之一：`claude-native`（Claude Code，完整的编码工具）、`claude-sdk`、`codex-native`、`codex`、`openai-agents`、`open-responses`、`pi`。（`claude` 是 `claude-native` 的别名。）

模型选择是可选的——如果省略，执行器会根据配置的凭据（例如 Anthropic 密钥、Claude 订阅或 Databricks 配置文件）解析提供商的默认模型。仅在要求时固定一个；有关 `executor.model` / `auth`，请参见 `omnigent-knowledge`。

## 步骤 3：生成 AGENTS.md

编写一个重点突出的系统提示：
- 身份：“你是一个[角色]，负责[做什么]。”
- 能力：有哪些工具/技能可用
- 约束：不要做什么
- 风格：如何沟通

对于入门代理，请控制在 500 字以内。用户之后可以扩展。

## 步骤 4：生成技能（可选）

仅当代理具有不同的操作模式时才生成技能。每个技能需要：

```
skills/<dir>/SKILL.md
```

目录名称是自由格式的，不必与技能的 `name` 匹配——运行时通过其 frontmatter `name` 识别技能，并从其所在的任何目录加载其文件。

使用 YAML frontmatter：
```markdown
---
name: skill-name
description: 该技能功能的一行描述。
---

加载此技能时的详细说明...
```

## 模板

### 最小化代理（最简单 — 进程内 SDK）

**config.yaml:**
```yaml
spec_version: 1
name: {agent_name}
description: {description}
executor:
  type: claude_sdk      # 或 agents_sdk 用于 OpenAI
instructions: AGENTS.md
```

**AGENTS.md:**
```markdown
你是 {agent_name}，{description}。

清晰简洁地回答问题。如果你不知道某些事情，
请直接说明，而不是猜测。
```

### 带网络搜索的代理

**config.yaml:**
```yaml
spec_version: 1
name: {agent_name}
description: {description}
executor:
  type: claude_sdk
tools:
  builtins:
    - web_search        # 步骤 2 中列出的内置工具之一
interaction:
  modalities:
    input: [text]
    output: [text]
instructions: AGENTS.md
```

### 带 Shell + 文件系统访问权限的 Harness 代理

当代理需要运行命令和读写文件时，使用带编码 harness 的 `omnigent` 执行器。`os_env` 授予操作系统访问权限；harness 暴露 `sys_os_read` / `sys_os_write` / `sys_os_edit` / `sys_os_shell`。

**config.yaml:**
```yaml
spec_version: 1
name: {agent_name}
description: {description}
executor:
  type: omnigent
  config:
    harness: claude-native
    # 无头运行无法回答批准提示 — 绕过它们。与
    # 只读提示和/或 blast_radius 防护栏配合使用以确保安全。
    permission_mode: bypassPermissions   # codex-native 使用 `yolo: true`
os_env:
  type: caller_process
  cwd: .
  sandbox:
    type: none          # 或 linux_bwrap / darwin_seatbelt 用于沙箱
instructions: AGENTS.md
```

### 带 MCP 服务器集成的代理

**目录结构：**
```
{agent_name}/
  config.yaml
  AGENTS.md
  tools/
    mcp/
      github.yaml
```

**config.yaml:**
```yaml
spec_version: 1
name: {agent_name}
description: {description}
executor:
  type: claude_sdk
instructions: AGENTS.md
```

**tools/mcp/github.yaml:**
```yaml
transport: http
url: https://your-mcp-server.example.com/sse
headers:
  Authorization: Bearer ${{{mcp_token_var}}}
```

### 带子代理的多代理系统

**父代理**需要 `omnigent` 执行器——这是提供生成工具的方式。每个子代理都是一个完整的代理，可以使用任何执行器。

**目录结构：**
```
{agent_name}/
  config.yaml
  AGENTS.md
  agents/
    {sub_agent_1_dir}/
      config.yaml
    {sub_agent_2_dir}/
      config.yaml
```

目录名称是自由格式的。子代理的身份是其自身 `config.yaml` 中的 `name`，父代理在 `tools.agents` 中列出的是这个名称——`{sub_agent_1_dir}` 和 `{sub_agent_1}` 可能不同。

**父代理 config.yaml:**
```yaml
spec_version: 1
name: {agent_name}
description: {description}
executor:
  type: omnigent
  config:
    harness: claude-sdk
tools:
  agents:
    - {sub_agent_1}
    - {sub_agent_2}
instructions: AGENTS.md
```

**子代理配置 (agents/{sub_agent_1_dir}/config.yaml):**
```yaml
spec_version: 1
name: {sub_agent_1}
description: {sub_agent_1_description}
executor:            # 任何执行器都可以在这里工作——只有父代理需要 omnigent
  type: omnigent
  config:
    harness: claude-sdk
instructions: |
  你是 {sub_agent_1}。{sub_agent_1_instructions}
```

**父代理 AGENTS.md 应引用子代理：**
```markdown
你有可以委派任务的子代理：
- **{sub_agent_1}** — {sub_agent_1_description}
- **{sub_agent_2}** — {sub_agent_2_description}

调用 `sys_session_send(type="<name>", input="<task>")` 来调度一个
已声明的子代理。在同一响应中发出多个 `sys_session_send` 工具调用
以并行运行它们；结果通过收件箱到达。
```

## 环境变量命名约定

使用 `${ENV_VAR}` 固定凭据时，将提供商映射到其标准环境变量名称：
- `openai` → `OPENAI_API_KEY`
- `anthropic` → `ANTHROPIC_API_KEY`
- `gemini` → `GEMINI_API_KEY` 或 `GOOGLE_API_KEY`
- `groq` → `GROQ_API_KEY`
- `deepseek` → `DEEPSEEK_API_KEY`
- `xai` → `XAI_API_KEY`
- `mistral` → `MISTRAL_API_KEY`
- `databricks` → `DATABRICKS_TOKEN`（或 `auth.profile`）

## 验证清单

在向用户展示生成的文件之前，请验证（如果 `validate_agent` 可用，请运行它以确认）：
- [ ] 存在 `spec_version: 1`
- [ ] 已设置 `name` 并使用小写 + 连字符
- [ ] `executor.type` 是 `claude_sdk`、`agents_sdk`、`omnigent` 之一
- [ ] 如果 `executor.type: omnigent`，则 `executor.config.harness` 设置为有效的 harness
- [ ] `instructions`（或 `prompt`）指向存在的文件或为内联文本
- [ ] 声明 `tools.agents` 时，父代理使用 `executor.type: omnigent`，并且每个条目都是 `agents/` 下子代理声明的 `name`（其目录名称可能不同；子代理可以使用任何执行器）
- [ ] `tools.builtins` 名称来自已知集合（步骤 2）——或者，如果 `list_builtin_tools` 可用，则已与其确认
- [ ] 技能名称使用 `[a-z0-9-]+` 模式（它们不必与其目录名称匹配）