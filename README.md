

> **[中文化] omnigent**
>
> 此项目是 [omnigent-ai/omnigent](https://github.com/omnigent-ai/omnigent) 的中文翻译版本。
> - 原项目 Stars: 9068
> - 主语言: Python
> - 许可证: Apache-2.0
> - 翻译日期: 2026-08-20
> - 原始 README: [README_en.md](README_en.md)
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


---

<div align="center">

# <img src="https://raw.githubusercontent.com/omnigent-ai/omnigent/main/docs/images/omnigent-logo.svg" alt="" height="38" valign="middle" /> Omnigent

### 面向所有 AI 代理的开源元框架。

Omnigent 是一个开源**元框架**，为 Claude Code、Codex、Cursor、OpenCode、Hermes、Pi 以及您自己编写的代理提供统一的编排层：无需重写即可切换或组合框架，强制执行策略和沙箱隔离，并可从任何设备（终端、浏览器、手机或原生桌面应用）实时协作。

[![PyPI version](https://img.shields.io/pypi/v/omnigent.svg)](https://pypi.org/project/omnigent/)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/omnigent-ai/omnigent/blob/main/LICENSE)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/omnigent)
![Status: alpha](https://img.shields.io/badge/status-alpha-orange.svg)

[omnigent.ai](https://omnigent.ai) · **[⬇️ 下载 macOS 桌面应用](https://omnigent.ai/download/mac)**

</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/omnigent-ai/omnigent/main/docs/images/omnigent-desktop.png" alt="Omnigent 桌面应用：启动新会话，侧边栏中显示固定和按项目分组的会话" width="720" />
</p>

---

## 为什么选择 Omnigent？

Omnigent 让您可以：

- **📱 从任何设备（包括手机）使用代理。** 会话随身而行：在终端中开始，在浏览器中继续，在手机上接着处理。消息、子代理、终端和文件保持同步。

- **🤖 监督多个代理。** 在同一个会话中混合使用 Claude Code、Codex、Cursor、OpenCode、Hermes、Pi 以及自定义代理（用 YAML 定义）。让一个代理审查另一个代理的工作，或将任务拆分给各有所长的不同代理。

- **🔌 使用任何模型。** 第一方 API 密钥、Claude/ChatGPT 订阅，或任何兼容的网关。全都是一等公民。

- **🤝 协作。** 共享会话，让队友可以与您的代理聊天并实时观看其工作，在您的机器上共同驾驶，或 Fork 对话以自行继续。

- **☁️ 在云端沙箱中运行代理。** 无需笔记本电脑：在可随时创建的 [Modal](https://modal.com)、[Daytona](https://www.daytona.io)、[Blaxel](https://blaxel.ai)、[Islo](https://islo.dev)、[E2B](https://e2b.dev)、[CoreWeave](https://docs.coreweave.com/products/sandboxes)、[Kubernetes](https://kubernetes.io)、[OpenShell](https://github.com/NVIDIA/OpenShell)、[Boxlite](https://github.com/boxlite-ai/boxlite) 或 [Databricks](https://www.databricks.com) 沙箱中运行会话，可从 CLI 启动或由服务器按会话配置（*托管主机*）。

- **🛡️ 治理您的代理。** 创建[策略](#6-使用策略治理您的代理)，在风险操作前暂停等待您的批准、限制支出或限制代理可访问的工具。它们适用于整个服务器、单个代理或单个聊天。

---

## 快速开始

### 1. 安装

一条命令即可安装 Omnigent 及其所需的一切：

```bash
curl -fsSL https://raw.githubusercontent.com/omnigent-ai/omnigent/main/scripts/install_oss.sh | sh
```

<details>
<summary>可选集成和附加组件</summary>

需要可选集成？向安装程序传递一个或多个附加组件：

```bash
curl -fsSL https://raw.githubusercontent.com/omnigent-ai/omnigent/main/scripts/install_oss.sh | sh -s -- --extra databricks
curl -fsSL https://raw.githubusercontent.com/omnigent-ai/omnigent/main/scripts/install_oss.sh | sh -s -- --extra modal,e2b
```

可用的面向用户的附加组件包括：

- **模型提供商：** `databricks`、`bedrock`、`vertex`
- **沙箱提供商：** `modal`、`daytona`、`blaxel`、`boxlite`、`cwsandbox`、`e2b`、`openshell`、`kubernetes`
- **SDK 框架：** `antigravity`、`copilot`、`cursor`、`agents-sdk`
- **存储和记忆：** `s3`、`hindsight`

</details>

<details>
<summary>更喜欢手动安装？</summary>

Omnigent 需要 **Python 3.12+**。安装 `omnigent` 包：

```bash
uv tool install omnigent        # 或： pip install "omnigent"
```

手动安装使用相同的附加组件语法，例如：

```bash
uv tool install "omnigent[databricks,modal]"
```

或使用 [Homebrew](https://github.com/omnigent-ai/homebrew-tap)：

```bash
brew install omnigent-ai/tap/omnigent
```

或直接从仓库安装：

```bash
uv tool install -q --python 3.12 git+https://github.com/omnigent-ai/omnigent.git
```

</details>

<details>
<summary>工具链和先决条件（如果安装程序报告缺少工具）</summary>

- **`uv`**（必需）。https://docs.astral.sh/uv/getting-started/installation/
  安装程序会为您设置。
- **`git`**（必需）。
- **Node.js 22 LTS 或更新版本**，包含 **`npm`**（用于 `omnigent run` 安装的编码框架 CLI）和 **`pnpm`**（用于 Web UI）。您可以通过一次 Node 安装获得两者；pnpm 可通过 `corepack enable` 或 `npm install -g pnpm` 获得。
- **Kiro CLI**（可选），用于 `omnigent kiro`：使用 `curl -fsSL https://cli.kiro.dev/install | bash` 安装，然后使用 Kiro 登录。Kiro 工具审批可在嵌入式终端中回复；支持的一次性审批也会作为聊天卡片出现。参见 `docs/kiro-native-elicitation.md`。
- **`tmux`**，原生 `omnigent <harness>` 终端包装器（`claude`、`codex`、`cursor`、`hermes`、`kiro`、`pi`）所需（`brew install tmux` / `apt install tmux`；安装程序会为您安装）。
- **`bubblewrap`**（`bwrap`），**仅限 Linux**。原生 `omnigent <harness>` 终端包装器和 `pi` 框架会将每个代理终端包装在 `bwrap` 操作系统沙箱中；在 Linux 上这种隔离是强制性的，因此缺少 `bwrap` 二进制文件会导致这些终端无法启动（`apt install bubblewrap`；安装程序会为您安装）。macOS 使用内置的 `seatbelt` 沙箱，无需额外安装。
- **Databricks**（可选）。要将 Databricks 工作区用作模型提供商，请使用 `databricks` 附加组件安装 Omnigent：`uv tool install "omnigent[databricks]"` — 或通过 `... | sh -s -- --extra databricks` 传递给引导安装程序。登录工作区还需要使用 [Databricks CLI](https://docs.databricks.com/aws/en/dev-tools/cli/install)。

</details>

<details>
<summary>Windows（原生）</summary>

Omnigent 可以在 Windows 上以降级模式原生运行。`install_oss.sh` 引导程序仅支持 POSIX，因此请直接使用 `uv` 安装：

```powershell
uv tool install --python 3.12 omnigent
# 或从仓库安装：
uv tool install --python 3.12 git+https://github.com/omnigent-ai/omnigent.git
```

Windows 上可用的功能：`omnigent server`、Web UI 以及基于 SDK 的框架（`omnigent run <agent.yaml>` 配合 claude-sdk / cursor / codex 框架）。代理在 Windows **Job Object** 下运行以实现进程树隔离。

Windows 上**不**可用的功能（请使用 Linux/macOS 或 WSL）：

- 原生 `omnigent claude` / `omnigent codex` / `omnigent cursor` tmux/PTY 终端包装器（请改用 SDK 框架或 Web UI）；
- `bwrap`/`seatbelt` 文件系统和网络沙箱以及 L7 出口代理 — Job Object 后端包含进程树并强制执行资源限制，但**不**隔离文件系统或网络。

</details>

<details>
<summary>更新到新版本</summary>

当 PyPI 上有新版本时，Omnigent 会显示一行通知（每个版本一次），指向此处。要更新：

```bash
omni upgrade            # 检测您的安装方式，排空并停止本地服务器，
                        # 然后运行匹配的升级命令
omni upgrade --check    # 仅报告是否有可用的新版本
```

`omni upgrade` 会等待正在进行的代理会话完成后再停止本地服务器（传递 `--force` 可立即停止）；下一条 `omni` 命令会以新版本重新启动服务器。源码检出请改用 `git pull` 更新。使用 `OMNIGENT_NO_UPDATE_CHECK=1` 可静默该通知。

检查会查询您配置的软件包索引 — 遵循 `UV_INDEX_URL` / `PIP_INDEX_URL` 以及您的 `uv.toml` / `pip.conf`（默认为 PyPI），因此私有镜像开箱即用；如有需要，可使用 `OMNIGENT_INDEX_URL` 覆盖。

</details>

<details>
<summary>卸载 Omnigent</summary>

预览默认会执行的 CLI/配置文件清理：

```bash
omnigent uninstall
```

移除 CLI 和安装程序管理的 PATH 条目，同时保留您的本地历史、凭据和项目：

```bash
omnigent uninstall --yes
```

要同时删除 `~/.omnigent` 下的 Omnigent 状态，请传递 `--purge`；Omnigent 会在删除前将其备份到目标位置之外。除非您明确添加 `--purge-workspace`，否则您的 `~/omnigent` 工作区会被保留。

```bash
omnigent uninstall --purge --yes
```

如果安装的 wheel 已损坏或 `omnigent` 不在 `PATH` 中，请改用独立脚本运行：

```bash
curl -fsSL https://raw.githubusercontent.com/omnigent-ai/omnigent/main/scripts/uninstall_oss.sh | sh
```

向独立脚本添加 `--yes` 以执行预览的 CLI 清理。

</details>

### 2. 启动您的第一个代理

`omnigent` 会与您一起选择模型并在终端中启动会话。它还会在 `http://localhost:6767` 启动一个本地 Web UI，在浏览器中显示相同的会话，或在您网络中的手机上显示（第 4 步）。[桌面应用](https://omnigent.ai/docs/interact/desktop)将相同的 UI 包装在原生窗口中，并添加操作系统通知（可配置声音）和 Dock 徽标 — [为 macOS 下载](https://omnigent.ai/download/mac)。

> [!NOTE]
> 安装会在您的 PATH 中放置同一 CLI 的两个名称：`omnigent` 和更短的 `omni`。它们可以互换使用。

> [!TIP]
> 首次运行时，Omnigent 会检测您环境中已有的模型凭据（`ANTHROPIC_API_KEY` / `OPENAI_API_KEY`，或您已登录的 `claude` / `codex` CLI）并提供其中一个作为默认值。

```bash
omnigent
```

或启动特定的代理运行时：

```bash
omnigent claude                      # Claude Code，在您的团队可加入的会话中
omnigent codex                       # Codex
omnigent cursor                      # Cursor
omnigent opencode                    # OpenCode
omnigent hermes                      # Hermes Agent (Nous Research)
omnigent pi                          # Pi
```

使用 OpenClaw？请参阅 [OpenClaw 集成指南](docs/openclaw.md) 以导入其编码代理或通过 ACP 驱动实时 OpenClaw Gateway 会话。

#### 🐙 Polly 和 🟠🔵 Debby

仓库附带两个示例代理，它们是很好的首次会话：

```bash
omnigent run examples/polly/
omnigent run examples/debby/
omnigent run examples/deep-research/

# ...或在不同的框架上运行（子代理保持自己的框架）：
omnigent run examples/polly/ --harness <harness>
omnigent run examples/debby/ --harness <harness>
```

**🐙 Polly** 是一个多代理编码编排器，她自己不编写代码。她是技术负责人：她进行规划，将工作委派给并行 git worktree 中的编码子代理（Claude Code、Codex 或 Pi），然后将每个 diff 路由给与编写者不同供应商的审查者。您负责合并。

**🟠🔵 Debby** 是一个双头头脑风暴伙伴，一个头是 Claude，另一个是 GPT。您提出的每个问题都会发送给两个头，她会将两个答案并排展示。输入 `/debate`，两个头会互相批评几轮，然后趋于一致。（她需要 Claude 和 OpenAI 凭据；参见第 3 步。）

**🔎 Deep Research** 是一个单一代理，用带引用的、交叉验证的报告回答问题。它规划子查询，通过 MCP 搜索服务器搜索实时网页并阅读完整页面，并跨独立来源验证每个声明。它也是最简单的复制示例：一个代理加一个 `tools/mcp/*.yaml` 服务器，没有子代理。

**更喜欢浏览器？** 一条命令即可启动本地服务器并将此机器注册为主机：

```bash
omnigent start   # 启动本地服务器并将此机器注册为主机
```

打开它打印的服务器 URL，点击 **New Chat**，选择您的机器，然后开始。使用 `omnigent server status` 检查状态；使用 `omnigent stop` 停止所有内容。

### 3. 选择与切换模型

```bash
omnigent setup
```

按代理分组添加凭据、设置默认值或删除凭据。Omnigent 支持四种凭据：

| | 类型 | 说明 |
|---|---|---|
| 🔑 | **API 密钥** | Anthropic、OpenAI 等提供商的第一方供应商密钥 |
| 🎟️ | **订阅** | Claude Pro/Max 或 ChatGPT 套餐，通过官方 `claude` / `codex` CLI |
| 🌐 | **网关** | 任何兼容 OpenAI 或 Anthropic 的 `base_url` 和密钥（OpenRouter、LiteLLM、Ollama、vLLM、Azure） |
| 🧱 | **Databricks** | Databricks 工作区配置文件（需要 `databricks` 附加组件） |

默认值按代理设置，因此 Claude 默认值和 Codex 默认值可以共存。您还可以在会话中途使用 `/model` 命令切换模型。

<details>
<summary>网关基础 URL（OpenRouter、Ollama）</summary>

当您添加**网关**凭据时，`omnigent setup` 会询问基础 URL 和密钥。基础 URL 取决于您将其指向哪个代理：

| 提供商 | 用于 | 基础 URL | 密钥 |
|---|---|---|---|
| **OpenRouter** | Claude Code | `https://openrouter.ai/api` | 您的 OpenRouter 密钥（`sk-or-…`） |
| **OpenRouter** | Codex / OpenAI 代理 | `https://openrouter.ai/api/v1` | 您的 OpenRouter 密钥（`sk-or-…`） |
| **Ollama**（本地） | Codex / OpenAI 代理 | `http://localhost:11434/v1` | 任意值（Ollama 会忽略） |

对于 Claude Code，请指向 OpenRouter 的 Anthropic 兼容端点（`…/api`，**不是** `…/api/v1`）。对于 Codex 和 OpenAI-agents 框架，请使用 OpenAI 兼容的 `…/api/v1`。

</details>

### 4. 部署服务器（并从手机使用📱）

在具有稳定 URL 的服务器上运行 Omnigent（[`deploy/README.md`](https://github.com/omnigent-ai/omnigent/blob/main/deploy/README.md) 是完整指南），您的会话就可以从任何地方访问，包括您的手机。Web UI 专为移动端设计，因此您可以获得相同的聊天、子代理、终端和文件，并与您的笔记本电脑保持同步。

一个 `docker compose up` 即可在您拥有的任何主机（VPS、家庭服务器）上运行服务器；**Render** 和 **Railway** 可一键部署；**Fly.io**、**Hugging Face Spaces**、**Modal**、**Cloudflare**（无服务器，缩放到零）和 **Databricks Apps**（由 Lakebase Postgres 和 Unity Catalog Volumes 支持）也涵盖在内 — 并且 **Cloudflare 快速隧道**（公共）或 **Tailscale**（私有）可以访问您自己笔记本电脑上运行的服务器，无需部署。服务器还可以按会话配置云沙箱（*托管主机*），因此无需笔记本电脑保持在线。完整的目标列表、数据库选项、沙箱设置和[品牌/白标](https://github.com/omnigent-ai/omnigent/blob/main/deploy/README.md#branding-white-labeling)位于 [`deploy/README.md`](https://github.com/omnigent-ai/omnigent/blob/main/deploy/README.md)。

服务器启动后，登录并将您的笔记本电脑注册为主机：

```bash
omnigent login https://your
```