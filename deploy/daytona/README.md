# Omnigent on Daytona

[Daytona](https://www.daytona.io) 沙箱提供可随时丢弃的云机器，用于运行 Omnigent 主机，有两种方式：

- **CLI 启动**：`omnigent sandbox create` / `connect` 从您的终端配置沙箱，将您的本地检出代码传入其中，并将其注册为您服务器上的一个主机。
- **服务器管理**：当使用 `"host_type": "managed"` 创建会话时，服务器会自动配置沙箱，并在会话删除时终止它。

沙箱从官方预构建的主机镜像启动，因此一旦 Daytona 将镜像缓存为内部快照，启动只需几秒钟——首次从给定镜像启动需要几分钟，因为 Daytona 需要拉取并快照该镜像。

> 此目录还包含**免费层级出口中继**（`wrangler.toml`、`src/index.js`）的源代码——这是一个 Cloudflare Worker，允许 Daytona Tier 1/2 沙箱通过 Daytona 的出口防火墙访问您的服务器。请参阅 [免费层级中继设置](#免费层级中继设置-tier-12)。它**不是**服务器部署目标。

## 前提条件

```bash
pip install 'omnigent[daytona]'   # 安装 daytona SDK 附加组件
```

> [!IMPORTANT]
> **Daytona 的出口流量采用白名单机制，这会影响您运行主机的方式（CLI 启动和托管方式均如此）。** Daytona
> [Tier 1/2 组织](https://www.daytona.io/docs/en/limits/)
> 仅允许出站流量到达一个
> [固定白名单](https://www.daytona.io/docs/en/network-limits)中的
> 公共域名（Git 主机、包管理器、主要 AI 提供商 API），组织管理员**无法修改**此列表。两个后果：
>
> 1. 沙箱内主机回拨到您的 Omnigent `server_url` 会被阻止，除非该 URL 在白名单中——否则启动会超时并提示“托管主机未上线”。
> 2. 代理的 LLM 调用仅能通过**白名单中的模型端点**（`api.openai.com`、`api.anthropic.com` 等）工作。私有或网关端点同样会被阻止。
>
> **满足此要求的两种方式：**
>
> - **Tier 3+**（$500 *使用量充值*——预付沙箱信用额度，而非费用）完全解除出口限制：将 `server_url` 指向您的真实服务器并使用任何模型端点，无需中继。最适合已在 Daytona 上的团队；安全态势最干净（端到端 TLS，无中间盒）。
> - **通过白名单中继的免费层级（Tier 1/2）**——`*.workers.dev` 可通过防火墙，因此一个反向代理到您服务器的轻量 Cloudflare Worker 可让回拨通过；将任何非白名单模型端点以相同方式通过第二个 Worker 路由。**已在 Tier 1 上端到端验证可用。** 这会引入一个 TLS 终止中间盒，因此请先阅读 [安全注意事项](#安全注意事项)。请参阅下方的 [免费层级中继设置](#免费层级中继设置-tier-12)。
>
> 如果您从零开始评估云沙箱且不想运行中继，[Modal](../modal/README.md#用于-runner-主机的沙箱)
> 在其入门层级提供完整的出口权限。

在 [Daytona 仪表板](https://app.daytona.io) 中创建 API 密钥（仪表板 → 密钥），并将其提供给启动器运行的环境——CLI 流程使用您的 shell，托管沙箱使用**服务器**进程：

```bash
export DAYTONA_API_KEY=dtn_…
# 可选：非默认 API 端点或目标区域
# export DAYTONA_API_URL=https://app.daytona.io/api
# export DAYTONA_TARGET=us
```

## CLI 启动的沙箱

配置沙箱并将您的本地检出代码传入其中：

```bash
omnigent sandbox create --provider daytona
```

这会拉取主机镜像，从您的本地检出代码构建 wheel 包，并将其叠加在镜像之上——因此沙箱运行的是*您的*代码，而非镜像构建时的代码。然后将其注册为您服务器上的一个主机：

```bash
omnigent sandbox connect --provider daytona \
  --sandbox-id <create-打印的-id> \
  --server https://your-host
```

`connect` 在沙箱内运行 `omnigent host`（通过 PTY 会话），并在您的终端中保持连接——Ctrl-C 可将其断开。针对该主机的新会话现在将在沙箱中运行。

一个服务器运行多个沙箱？为每个 `connect` 传递唯一的 `--host-name <标签>`——服务器以（所有者，名称）为键标识主机，共享主机名的沙箱会发生冲突。

沙箱是可丢弃的。当您的代码更改时，创建一个新的——并删除旧的（Daytona 沙箱没有生命周期上限，且 CLI 流程会禁用空闲自动停止，因此废弃的沙箱会持续计费，直到通过 [仪表板](https://app.daytona.io) 或 `daytona sandbox delete` 删除）。

> [!NOTE]
> 在免费层级（Tier 1/2）组织中，`--server` URL 必须通过出口白名单，否则沙箱内的 `omnigent host` 无法回拨——请参阅上面的层级说明和 [中继设置](#免费层级中继设置-tier-12)。

要向 CLI 启动的沙箱注入 LLM/Git 凭据，请在运行 `create` 之前，在您的 shell 中设置 `OMNIGENT_DAYTONA_SANDBOX_ENV` 为逗号分隔的变量名列表（例如 `ANTHROPIC_API_KEY,GIT_TOKEN`）——指定的变量会在配置时从您的环境复制到沙箱中。

## 服务器管理的沙箱

在服务器配置中添加 `sandbox:` 部分（`omnigent server -c config.yaml`，或 `<data_dir>/config.yaml`）：

```yaml
sandbox:
  provider: daytona
  server_url: https://your-host    # 沙箱回拨的公共 URL
```

`server_url` 必须*从 Daytona 的云环境*可达——一个公共 HTTPS URL，而非 `localhost`。使用 `host_type: "managed"`（API 调用或 Web UI 的“新建沙箱”选项）创建的会话随后在全新的 Daytona 沙箱上运行；创建操作立即返回，配置在后台进行，与 [Modal 托管流程](../modal/README.md#服务器管理的沙箱)完全相同——包括仓库工作区、首条消息会合和死沙箱重启。

可选的 `daytona:` 设置：

```yaml
sandbox:
  provider: daytona
  server_url: https://your-host
  daytona:
    image: docker.io/<you>/omnigent-host:latest  # 默认：官方镜像
    env: [OPENAI_API_KEY, ANTHROPIC_API_KEY, GIT_TOKEN]
```

顶层 `sandbox.host_config:`（提供商无关）包含逐字传递的沙箱内 `~/.omnigent/config.yaml` 内容——例如，一个 `providers:` 块将 harness 路由到自托管网关——在 `omnigent host` 启动前安装到沙箱中。该块由服务器管理：上次启动注入的条目会在下次启动/恢复时被替换或移除，而沙箱内创建的配置则保留。通过 `api_key_ref: env:VAR`（在沙箱中针对注入的环境解析）避免密钥泄露。有关结构，请参阅 [沙箱运行器配置表](../kubernetes/overlays/sandbox-runners/README.md#配置-sandbox-configyaml)。

## 沙箱的凭据（LLM 密钥、Git 令牌）

Daytona 没有提供商侧的命令密钥存储可在沙箱创建时附加，因此凭据改为以环境变量的方式注入：`sandbox.daytona.env` 列出要从**服务器自身环境**复制到每个沙箱的变量**名称**。值永远不会存在于配置文件中——在服务器运行的位置设置它们：

```bash
export OPENAI_API_KEY=sk-…       # 在服务器上
export GIT_TOKEN=github_pat_…    # 私有仓库克隆/获取/推送
```

```yaml
sandbox:
  provider: daytona
  server_url: https://your-host
  daytona:
    env: [OPENAI_API_KEY, GIT_TOKEN]
```

列出的名称在服务器环境中**未**设置会导致启动立即失败（否则会在沙箱内部稍后以模糊的 harness 认证失败形式出现）。

要注入哪些变量——提供商、网关、订阅、Git——与 Modal 相同；请参阅 [变量表和按计划配方](../modal/README.md#托管沙箱的-llm-凭据) 和 [Git 凭据](../modal/README.md#git-凭据-私有仓库)。沙箱内主机将相同的标准集转发给其运行器，`OMNIGENT_RUNNER_ENV_PASSTHROUGH`（作为注入变量）指定任何额外项。

相同的环境注入还携带**连接服务器本身的凭据**，适用于使用用户凭据而非启动令牌进行回拨认证的主机。托管启动永远不需要此功能：服务器会自动注入每次启动的主机令牌。但当服务器要求认证时，[CLI 启动](#cli-启动的沙箱) 的主机需要此功能——在 `create` 之前，通过在 `OMNIGENT_DAYTONA_SANDBOX_ENV` 中指定相关服务器的密钥来注入，例如 Databricks 前端服务器的 `DATABRICKS_HOST` + `DATABRICKS_TOKEN`（或 `DATABRICKS_CLIENT_ID` / `DATABRICKS_CLIENT_SECRET`）——沙箱内主机会在每次重连时从这些密钥生成新的 bearer 令牌。请参阅 Modal 指南中的 [连接到已认证服务器](../modal/README.md#连接到已认证服务器)。

> [!NOTE]
> 在**免费层级**上，代理的模型端点也必须被白名单收录（`api.openai.com`、`api.anthropic.com` 等）。私有或网关端点会被防火墙阻止——通过第二个中继路由（见下文），并将中继的 `*.workers.dev` URL 作为 `OPENAI_BASE_URL` / `ANTHROPIC_BASE_URL` 注入。

## 免费层级中继设置（Tier 1/2）

Daytona 免费层级（Tier 1/2）沙箱只能访问[白名单域名集合](https://www.daytona.io/docs/en/network-limits)；`*.workers.dev` 在其中。本目录中可部署的 Cloudflare Worker 位于该域名下，透明地将每个请求——普通 HTTP 和 WebSocket 升级——反向代理到您的真实 Omnigent 服务器，因此托管主机的回拨（主机隧道 WS、运行器隧道 WS 和普通 HTTP）可通过防火墙到达服务器。

```bash
npm i -g wrangler          # 或使用 npx
wrangler login             # 一次性操作，免费，无需信用卡
cd deploy/daytona
wrangler deploy --var UPSTREAM_URL:https://your-omnigent-server
# → https://omnigent-daytona-relay.<your-subdomain>.workers.dev
```

将 `sandbox.daytona.server_url` 指向打印出的 `*.workers.dev` URL。对于非白名单模型端点，部署第二个副本（`name = "omnigent-llm-relay"`，`UPSTREAM_URL` = 您的网关），并通过 `sandbox.daytona.env` 将其 URL 作为 `OPENAI_BASE_URL` 注入。

**此路径已在真实 Daytona Tier 1 组织上端到端验证**（托管创建 → 通过中继的主机回拨 → 运行器 → 真实 LLM 轮次 → 拆除）。在依赖它之前，请阅读下方的安全权衡。

## 安全注意事项

- **注入的凭据存在于 Daytona 的控制平面中。** Daytona 没有命名密钥存储，因此 `sandbox.daytona.env` 的值会作为字面沙箱环境变量发送到 Daytona 的 API，并存储在沙箱元数据中——第三方现在持有您注入的任何内容（LLM 密钥、`GIT_TOKEN`）。优先使用**受限、短期**的凭据：限定于会话所需仓库的细粒度 PAT，优先使用网关令牌而非根提供商密钥。（Modal 的启动器改为附加命名 Modal 密钥，因此其值保留在 Modal 的密钥存储中——态势更强；这是两个提供商之间的主要安全差异。）
- **所有托管沙箱共享一个 Daytona 组织 + API 密钥。** Omnigent 用户之间的跨用户隔离完全依赖于 Daytona 的沙箱边界，共享的组织密钥可以枚举和删除任何用户的沙箱。与 Modal 提供商相同的单租户组织形态；将组织限定于此工作负载，不用于其他任何用途。
- **启动令牌的有效期为 7 天。** Daytona 沙箱没有平台生命周期上限，因此每次启动的主机令牌必须在隧道重连期间比长期运行的沙箱存活更久——比 Modal 的约 25 小时更长的时间窗口。泄露的令牌在该窗口内可针对服务器重放；重新启动会生成新令牌。自行注入启动器的部署如果沙箱生命周期较短，可以在 `ManagedSandboxConfig` 上设置更短的 `token_ttl_s`。
- **Tier 1/2 中继变通方案是 TLS 终止 MITM。** 白名单通配符域名（`*.vercel.app` / `*.workers.dev`）上的中继必须是 L7 服务——它终止 TLS 并重新发起，因此在其边缘可以看到明文的主机启动令牌和所有隧道负载（运行器帧、工具输出、文件内容）。仅使用您完全控制的中继，关闭日志记录；切勿使用共享/公共中继。直接出口（Tier 3）路径保持隧道端到端 TLS，无中间盒，是任何安全敏感部署的正确选择。

## 故障排除

- **“托管主机未在 120 秒内上线”**——在 Tier 1/2 组织中，这几乎总是出口防火墙阻止主机回拨 `server_url`（请参阅上面的层级说明）。在沙箱内用 `curl <server_url>/health` 验证。在 Tier 3+ 上，检查沙箱内的 `/tmp/omnigent-host.log`。
- **首次启动缓慢**——从新镜像首次创建会构建 Daytona 快照（几分钟）；后续启动只需几秒钟。
- **“组织已暂停：请验证您的电子邮件地址”**——在 [仪表板](https://app.daytona.io/dashboard/limits) 中完成电子邮件验证（通过 GitHub/Google SSO 注册的账户已预先验证）。

## 生命周期说明

- **无平台生命周期上限。** 与 Modal 的 24 小时限制不同，Daytona 沙箱运行直到被删除。Omnigent 在配置时禁用 Daytona 的 15 分钟空闲自动停止（会话主机必须在轮次间隔期间存活）；沙箱在其会话删除时被删除，死沙箱重启路径会替换崩溃或被带外删除的沙箱。
- **每个镜像的首次启动较慢。** Daytona 在首次使用时从镜像构建内部快照（约 1.4 GiB 主机镜像需要几分钟）；后续启动复用该快照（几秒钟）。
- **自定义镜像**的工作方式与 Modal 相同：构建 [`deploy/docker/Dockerfile`](../docker/Dockerfile) 的 `host` 目标（`--platform linux/amd64`），推送到 Daytona 可以拉取的任何镜像仓库，然后设置 `sandbox.daytona.image` 或 `OMNIGENT_DAYTONA_HOST_IMAGE`。

## 环境变量参考

| 变量 | 读取位置 | 用途 |
|---|---|---|
| `DAYTONA_API_KEY` | CLI 机器 / 服务器 | Daytona API 凭据（必需） |
| `DAYTONA_API_URL` | CLI 机器 / 服务器 | 非默认 Daytona API 端点 |
| `DAYTONA_TARGET` | CLI 机器 / 服务器 | 新沙箱的目标区域 |
| `OMNIGENT_DAYTONA_HOST_IMAGE` | CLI 机器 / 服务器 | 覆盖主机镜像引用（`sandbox.daytona.image` 优先） |
| `OMNIGENT_DAYTONA_SANDBOX_ENV` | CLI 机器 / 服务器 | 逗号分隔的启动器侧环境变量名，用于注入（托管时 `sandbox.daytona.env` 优先） |