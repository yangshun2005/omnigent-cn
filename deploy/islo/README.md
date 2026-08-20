# Omnigent 在 Islo 上

[Islo](https://islo.dev) 沙箱为您提供可随时使用的云端机器，用于运行 Omnigent 主机，有两种方式：

- **CLI 启动**：`omnigent sandbox create` / `connect` 从您的终端配置一个沙箱，将您的本地代码副本传输到其中，并将其注册为您服务器上的一个主机。
- **服务器管理**：当使用 `"host_type": "managed"` 创建会话时，服务器会自动配置一个沙箱，并在会话删除时终止它。

沙箱从官方预构建的主机镜像启动。Islo 启动器使用 Islo Python SDK（通过可选的 `omnigent[islo]` 附加组件安装），并使用 API 密钥进行身份验证。

Islo 与其他提供商的不同之处，以及本指南其余部分的结构：

- **凭证网关。** Islo 可以在网络层将 LLM/API 密钥注入沙箱的出站流量中，因此原始密钥永远不会到达沙箱进程。这是模型凭证的一等公民、推荐路径（请参阅 [模型凭证](#模型凭证-llm-密钥)），在 Modal 或 Daytona 上没有等效功能。
- **无本地端口转发。** Islo 无法转发沙箱→笔记本电脑的回调端口，因此沙箱内的交互式 `omnigent login` / App OAuth 步骤会被自动跳过（与 Modal 和 Daytona 相同）。
- **无生命周期上限。** Islo 沙箱会一直运行直到被删除（与 Daytona 相同，不同于 Modal 的 24 小时限制）。

## 先决条件

使用 Islo 附加组件安装 Omnigent，安装 [Islo CLI](https://docs.islo.dev)，并创建 API 密钥。确保启动器运行的环境（CLI 流程的 shell，托管沙箱的**服务器**进程）可以访问该密钥：

```bash
pip install 'omnigent[islo]'                   # 或：uv tool install 'omnigent[islo]'
curl -fsSL https://islo.dev/install.sh | sh   # 安装 islo CLI
islo login                                     # 浏览器 OAuth（一次性）
islo api-key create omnigent --show            # 打印一个 islo_key_… 值
export ISLO_API_KEY=islo_key_…
# 可选：非默认 API 端点
# export ISLO_BASE_URL=https://api.islo.dev
```

SDK 会将 `ISLO_API_KEY` 交换为短期会话令牌，并自动刷新。该密钥是唯一需要的运行时凭证；启动器运行的环境不需要 `~/.config` 文件。

> [!NOTE]
> **Islo 无法将本地回调端口转发到沙箱中。** 交互式 `omnigent login` 浏览器流程（以及沙箱内的 App OAuth 回调）需要沙箱→笔记本电脑的端口转发，而 Islo 不提供此功能——因此 CLI 会自动跳过该步骤，与 Modal 和 Daytona 的处理方式完全相同。对于需要身份验证的服务器，请改为注入凭证（请参阅 [连接到需要身份验证的服务器](#连接到需要身份验证的服务器)）。

## 主机镜像

沙箱从 `ghcr.io/omnigent-ai/omnigent-host:latest` 启动，该镜像由 CI 从 [`deploy/docker/Dockerfile`](../docker/Dockerfile) 的 `host` 目标发布，预装了 Omnigent 及其依赖项——包括编码工具链 CLI（`claude`、`codex`、`pi`、`kiro-cli`），因此任何工具链上的代理都无需在沙箱内安装即可运行。

要使用不同的镜像（例如 Fork 或预装了额外工具），请构建相同的目标并将其推送到 Islo 可以拉取的任何位置：

```bash
docker build -f deploy/docker/Dockerfile --target host \
  --platform linux/amd64 \
  -t docker.io/<you>/omnigent-host:latest .
docker push docker.io/<you>/omnigent-host:latest
```

然后让 Omnigent 指向它——CLI 流程使用 `OMNIGENT_ISLO_HOST_IMAGE`，托管流程在服务器配置中使用 `sandbox.islo.image`。对于私有镜像仓库，请在 Islo 侧配置拉取凭证（镜像由 Islo 拉取，而非 Omnigent）。

> [!IMPORTANT]
> **原生终端需要 `bubblewrap`。** `claude-native` / `codex-native` / `kiro-native` / `pi` 工具链会将每个代理终端包装在 bubblewrap（`bwrap`）操作系统沙箱中，在 Linux 上这种隔离是强制性的，并且会大声报错——没有 `bwrap` 二进制文件的主机镜像会导致这些终端无法启动（`linux_bwrap sandbox requires the 'bwrap' binary on PATH`）。`host` Dockerfile 目标会安装 `bubblewrap`；如果您使用自己的镜像，请也安装它。请参阅 [故障排除](#故障排除)。

## CLI 启动的沙箱

配置一个沙箱并将您的本地代码副本传输到其中：

```bash
omnigent sandbox create --provider islo --server https://your-host
```

这会拉取主机镜像，从您的本地代码副本构建 wheel 包，并将它们覆盖在镜像之上——因此沙箱运行的是*您的*代码，而不是镜像构建时的代码。然后将其注册为您服务器上的一个主机：

```bash
omnigent sandbox connect --provider islo \
  --sandbox-id <id-printed-by-create> \
  --server https://your-host
```

`connect` 会在沙箱内运行 `omnigent host`，并在您的终端中保持连接打开——按 Ctrl-C 可将其拆除。针对该主机的新会话现在将在沙箱中运行。

在一个服务器上运行多个沙箱？为每个 `connect` 传递唯一的 `--host-name <label>`——服务器以（所有者，名称）为键来标识主机，共享主机名的沙箱会发生冲突。

沙箱是一次性的。当您的代码更改时，创建一个新的沙箱——并删除旧的（Islo 沙箱没有生命周期上限，因此废弃的沙箱会持续计费，直到通过 `islo rm <id>` 或 [仪表板](https://app.islo.dev) 删除）。

### 实时冒烟检查清单

在提交提供商更改 PR 之前，或验证新的 Islo 账户/密钥时，请使用此清单。它假定您的 Omnigent 服务器可从 Islo 的云环境通过 `https://your-host` 访问（对于本地测试，请使用隧道暴露它并使用公共 URL）。

```bash
islo login
islo api-key create omnigent-smoke --show
export ISLO_API_KEY=islo_key_...
omnigent sandbox create --provider islo --server https://your-host
omnigent sandbox connect --provider islo \
  --sandbox-id <id-printed-by-create> \
  --server https://your-host
islo ls
islo rm <id-printed-by-create>
```

预期结果：`create` 配置沙箱并传输 wheel 包，`connect` 将主机注册到 Omnigent 服务器，`islo ls` 在沙箱存在时显示它，`islo rm` 删除它。如果 `connect` 无法访问服务器，请首先从笔记本电脑网络之外的机器验证 `--server` URL。

要向 CLI 启动的沙箱注入 LLM/git 凭证，请在运行 `create` 之前在 shell 中设置 `OMNIGENT_ISLO_SANDBOX_ENV`，其值为逗号分隔的变量名列表（例如 `ANTHROPIC_API_KEY,GIT_TOKEN`）——这些命名变量会在配置时从您的环境复制到沙箱中。列出的名称如果**未**设置，会导致启动大声失败（否则它会在很晚之后才以沙箱内不透明的工具链认证失败的形式出现）。

### 连接到需要身份验证的服务器

`connect` 会在沙箱内运行 `omnigent host`，当该主机回拨到需要身份验证的服务器时，必须提供凭证。交互式 `omnigent login` 浏览器流程无法在 Islo 沙箱内运行（没有回调端口转发），因此请改为注入相关服务器的密钥——在 `create` 之前将它们命名在 `OMNIGENT_ISLO_SANDBOX_ENV` 中：

```bash
export OMNIGENT_ISLO_SANDBOX_ENV=DATABRICKS_HOST,DATABRICKS_TOKEN
omnigent sandbox create --provider islo
```

沙箱内的主机会在每次连接和重新连接时从这些凭证铸造一个新的 bearer 令牌。对于 Databricks 前置的服务器，请注入 `DATABRICKS_HOST` 以及 `DATABRICKS_TOKEN`（PAT）或 `DATABRICKS_CLIENT_ID` / `DATABRICKS_CLIENT_SECRET`（OAuth 服务主体——重新铸造可使长期运行的沙箱在任何单个令牌过期后仍保持连接）。

主机隧道上不需要身份验证的服务器则无需这些，[服务器管理的沙箱](#服务器管理的沙箱) 也不需要——它们会自动使用服务器为每次启动铸造的令牌进行身份验证。

## 服务器管理的沙箱

在服务器配置（`omnigent server -c config.yaml` 或 `<data_dir>/config.yaml`）中添加 `sandbox:` 部分：

```yaml
sandbox:
  provider: islo
  server_url: https://your-host    # 沙箱回拨的公共 URL
```

顶层 `sandbox.host_config:`（提供商无关）包含沙箱内 `~/.omnigent/config.yaml` 的逐字内容——例如，一个 `providers:` 块将工具链路由到自托管网关——在 `omnigent host` 启动之前安装到沙箱中。该块由服务器管理：上次启动注入的条目会在下次启动/恢复时被替换或删除，而沙箱内创建的配置则保留。通过 `api_key_ref: env:VAR` 避免使用机密（在沙箱中针对注入的环境变量解析）。有关形状，请参阅 [沙箱运行器配置表](../kubernetes/overlays/sandbox-runners/README.md#configuration-sandbox-configyaml)。

`server_url` 必须*从 Islo 的云环境*可达——一个公共 HTTPS URL，而不是 `localhost`。服务器本身需要在其环境中具有 `ISLO_API_KEY`（以及可选的 `ISLO_BASE_URL`）。使用 `host_type: "managed"`（API 调用或 Web UI 的“新建沙箱”选项）创建的会话随后会在全新的 Islo 沙箱上运行；创建请求立即返回，配置在后台进行，与 [Modal 托管流程](../modal/README.md#server-managed-sandboxes) 完全相同——包括仓库工作区、首条消息会合以及死沙箱重启。

```bash
curl -X POST https://your-host/v1/sessions \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "agent_...", "host_type": "managed"}'
```

每个托管沙箱都会使用服务器铸造的、每次启动唯一的令牌（7 天 TTL——请参阅 [生命周期](#生命周期说明)）进行回拨身份验证；服务器连接不需要用户凭证进入沙箱。

默认情况下，托管的 Islo 沙箱在空闲 15 分钟后暂停。当绑定到离线 Islo 托管主机的新消息到达时，Omnigent 会恢复相同的沙箱 ID，铸造一个新的启动令牌，并针对现有工作区重新启动 `omnigent host`。删除会话仍会删除沙箱。

### 托管主机与服务器身份验证

回拨的身份验证方式取决于**服务器**如何进行身份验证，在部署之前有一个交互值得了解。托管沙箱会向服务器打开两种连接：

- **主机隧道**（`/v1/hosts/<id>/tunnel`），由每次启动的令牌直接进行身份验证——服务器铸造它，将其范围限定为一个主机，并从中解析所有者。这始终有效。
- 每个会话一个**运行器隧道**（`/v1/runners/<token>/tunnel`），由主机生成的运行器子进程打开。运行器使用*它能解析的任何服务器凭证*进行身份验证——代理注入的身份（标头 / OIDC）或存储的 `omnigent login` 令牌（仅限本地主机；全新的托管沙箱没有）——**不是**每次启动的主机令牌。

结果是：

- **标头 / OIDC 代理身份验证，或单用户（无身份验证）服务器**——运行器隧道不需要额外身份，因此托管主机开箱即用。**已在单用户服务器上端到端验证**：使用 `host_type: "managed"` 创建的会话从 bwrap 镜像配置了一个 Islo 沙箱，启动器清除了预置的 `apiKeyHelper`，主机*和*运行器隧道均连接成功，并且原生 Claude 终端在注入的 `CLAUDE_CODE_OAUTH_TOKEN` 订阅上运行。
- **内置 `accounts` 提供商（`OMNIGENT_AUTH_ENABLED=1`）**——运行器隧道额外需要*用户*身份，而每次启动的主机令牌不携带该身份，因此运行器回拨会被拒绝（`403`），即使主机隧道连接成功。这是框架级别的托管主机交互，**所有**沙箱提供商（Modal / Daytona / Islo）共有，并非 Islo 特有。

因此，对于托管的 Islo 部署，请使用**标头或 OIDC 身份验证**前置服务器（反向代理 / IdP 在每个请求上注入用户身份，包括运行器 WebSocket——请参阅 [`deploy/README.md#auth`](../README.md#auth)），或将其作为单用户运行。`accounts` 提供商适用于 CLI 启动的主机（您执行 `omnigent login`，该令牌就是沙箱内主机转发的令牌），但尚不适用于托管运行器回拨。

可选的 `islo:` 设置：

```yaml
sandbox:
  provider: islo
  server_url: https://your-host
  islo:
    image: docker.io/<you>/omnigent-host:latest   # 默认：官方镜像
    env: [OPENAI_API_KEY, GIT_TOKEN]               # 从服务器环境复制
    base_url: https://api.islo.dev                 # 非默认 API 端点
    gateway_profile: default                       # 用于出口和凭证注入的 Islo 网关
    snapshot_name: omnigent-host-snapshot          # 可选的命名 Islo 快照
    workdir: /root/workspace                       # 沙箱工作目录
    vcpus: 2
    memory_mb: 4096
    disk_gb: 20
    idle_pause_after_s: 900                        # null 禁用空闲暂停
```

## 模型凭证（LLM 密钥）

全新的沙箱没有您自己的模型凭证。Islo 提供**两种不同的方式**为代理提供模型——它们会相互作用，因此请为每个工具链有意识地选择一种。

### 选项 A — Islo 网关集成（推荐）

这是 Islo 原生路径，在 Modal/Daytona 上没有等效功能。Islo [网关](https://docs.islo.dev/cli/gateways) 在**网络层**“自动将 API 密钥、令牌和机密附加到出站请求”——*“凭证永远不会到达沙箱进程。”* 您只需在服务器端连接一次提供商，每个沙箱都会自动获取：

```bash
islo login --tool claude     # OAuth 连接 Anthropic（别名：--tool anthropic）
islo login --tool openai     # …和/或 OpenAI
islo status                  # 显示已连接的集成
```

这**并非 Claude 专用**——这是 Islo 向*每个*工具链提供模型凭证的方式。Islo 会为每个沙箱预置一个**幽灵**占位密钥（`islo_phantom_…`），放置在工具链读取的位置，按提供商区分：

| 工具链 | 幽灵密钥位置 | 提供商端点 |
|---|---|---|
| Claude Code（`claude-native`、`claude-sdk`、`pi`） | `~/.claude/settings.json` 中的 `apiKeyHelper` | `api.anthropic.com` |
| Codex / OpenAI 代理 | `OPENAI_API_KEY` 环境变量 | `api.openai.com` |

工具链将该占位符发送到其提供商端点；网关拦截请求并在转发前将其替换为您连接的凭证。原始密钥永远不会进入沙箱，并且连接是团队范围的——其他成员不需要自己的密钥。（我们观察到单个沙箱中预置了两个幽灵密钥。）

这些集成连接的是**提供商 API 密钥**（按令牌计费），而非套餐/订阅身份验证——`--tool claude` 提供的是 Anthropic API 密钥，而非 Claude Pro/Max 订阅；`--tool openai` 提供的是 OpenAI API 密钥，而非 ChatGPT 套餐。要在任何工具链上使用订阅或套餐令牌（Claude Pro/Max 令牌、Codex 访问令牌），请使用 [选项 B](#选项-b--omnigent-环境变量注入您自己的密钥或订阅)。

> [!IMPORTANT]
> 如果 `islo status` 显示某个提供商**“未连接任何集成”**，则其幽灵密钥无法解析为任何内容——工具链会回退到失败的请求（Claude 报告“API 使用计费”并重试）。请为您使用的每个提供商的工具链连接集成。

#### 托管主机下的路径 A

这是网关的亮点所在：当**服务器**启动沙箱时，您在 Omnigent 侧**完全不配置模型凭证**。流程如下：

```
管理员（一次性）：  islo login --tool claude   → 将 Anthropic 连接到 Islo 账户
                                                              │
服务器 ──ISLO_API_KEY──▶ Islo API “创建沙箱” ──▶ 该账户下的沙箱
                                                              │ Islo 预置
                                                              │ 幽灵 apiKeyHelper
                                                              ▼
   代理的 claude → api.anthropic.com（幽灵密钥） ──▶ Islo 网关替换为真实密钥
```

Omnigent 服务器只持有 `ISLO_API_KEY`——它用于*创建*沙箱的凭证。由于每个托管沙箱都在该 Islo 账户下创建，并且集成在**账户/团队**级别连接，因此每个沙箱都会通过网关自动继承已连接的 Claude 凭证。Omnigent 侧唯一的旋钮是托管沙箱使用哪个网关：

```yaml
sandbox:
  provider: islo
  server_url: https://your-host
  islo:
    gateway_profile: default
```