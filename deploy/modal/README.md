# Modal 上的 Omnigent

[Modal](https://modal.com) 为 Omnigent 扮演两个不同的角色：

1. **[服务器部署目标](#部署服务器)** — 将 Omnigent 服务器本身作为单个常驻 Web 服务器运行在 Modal 上（本目录中的 `modal_app.py`）。
2. **[沙箱提供者](#用于运行器主机的沙箱)** — 用于运行 Omnigent *主机* 的一次性云机器，使会话在云端执行，而不是在你的笔记本电脑上。

这两者是独立的：你可以将服务器部署在任何地方，同时仍然使用 Modal 沙箱来运行主机，反之亦然。

## 部署服务器

将 Omnigent 服务器作为单个常驻 Web 服务器运行在 Modal 上。`modal_app.py` 拉取标准服务器镜像，并启动与其他平台相同的 Docker 入口点；Modal 提供 HTTPS URL、日志流式传输，以及用于工件存储的持久化 Volume — 上传的代理包在重启和重新部署后仍然存在，这与 Heroku 或 Cloudflare 不同。

### 前提条件

- 一个 Modal 账户和 CLI：`pip install modal && modal setup`。本地不需要 Docker — Modal 的构建器会拉取镜像。
- 一个 Postgres 数据库。Modal 没有托管的 Postgres — 最快的方式是使用 **Neon**：在 [pg.new](https://pg.new) 创建一个并复制连接字符串。

### 部署

```bash
# 1. 一个包含三个必需值的密钥包。应用 URL 是确定性的：
#    https://<workspace>--omnigent-server.modal.run
#    （你的工作区名称由 `modal profile current` 显示）。
modal secret create omnigent-deploy \
  DATABASE_URL='postgres://…neon.tech/…' \
  OMNIGENT_ACCOUNTS_COOKIE_SECRET="$(openssl rand -hex 32)" \
  OMNIGENT_ACCOUNTS_BASE_URL='https://<workspace>--omnigent-server.modal.run'

# 2. 部署。
modal deploy deploy/modal/modal_app.py
```

`modal deploy` 会打印实时 URL — 如果它与你步骤 1 中猜测的不同（例如，非默认 Modal 环境会添加后缀），请更新密钥并重新部署。

首次启动会通过网络运行数据库迁移（在 Neon 上大约需要 1 分钟）。

**创建第一个管理员。** 不会自动生成凭据。首次启动会打印一行 "No admin yet" 提示，指向你的 `*.modal.run` URL：

```bash
modal app logs omnigent
```

打开该 URL，使用 Web 创建管理员表单选择你自己的用户名和密码，然后在 Web UI 中通过 **Members** 邀请团队成员。

> 要直接创建管理员，而不是通过 Web 表单认领，请在首次部署前将 `OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD=<password>` 添加到 `omnigent-deploy` 密钥中。

> **公开部署的安全说明：** 在存在带密码的账户之前，`POST /auth/setup` 是未认证的，因此在你到达创建管理员表单之前暴露的实例可能会被第一个访问者认领。请预先设置 `OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD`，或在部署上线后立即完成设置。

### Modal 特定的注意事项

- **2 MiB WebSocket 消息上限。** Modal 的入口将 WebSocket 消息限制为每条 2 MiB，远低于运行器隧道自身的 100 MiB 限制。正常的流式传输流量（事件、终端帧）远小于此，但通过隧道传输的单个超大工具载荷在此平台上可能会失败。
- **连接在 24 小时输入超时时重置。** 代理的 WebSocket 占用一个 Modal 函数输入，而输入上限为 24 小时 — 因此隧道在被切断前最多存活一天。运行器会自动重新连接（0.5–10 秒的抖动退避）。
- **按设计为单个常驻容器。** `modal_app.py` 中的 `min_containers=1` / `max_containers=1`：运行器注册表在内存中，因此流量必须落在单个容器上，而缩放到零会杀死实时隧道。不要为了提高水平扩展而提高 `max_containers`。
- **没有 SQLite 层级。** 工件 Volume 是持久的，但不是存放 SQLite 数据库的地方（最终一致性语义）；请使用 Postgres。

### 使用你自己的 IdP（OIDC）

将 OIDC 值添加到 `omnigent-deploy` 密钥中（Modal 密钥是键值包；使用相同名称的 `modal secret create` 会替换它）并重新部署：

```bash
modal secret create omnigent-deploy \
  DATABASE_URL='…' \
  OMNIGENT_AUTH_PROVIDER=oidc \
  OMNIGENT_OIDC_ISSUER='https://github.com' \
  OMNIGENT_OIDC_CLIENT_ID='…' \
  OMNIGENT_OIDC_CLIENT_SECRET='…' \
  OMNIGENT_OIDC_REDIRECT_URI='https://<workspace>--omnigent-server.modal.run/auth/callback' \
  OMNIGENT_OIDC_COOKIE_SECRET="$(openssl rand -hex 32)"
```

IdP 注册步骤（GitHub / Google / Okta 回调 URL、域白名单）与其他平台相同 — 请参阅 [`deploy/render/README.md`](../render/README.md#use-your-own-idp-instead-oidc)。

### 自定义域名

在 `modal_app.py` 中向 `@modal.web_server` 传递 `custom_domains=["omnigent.example.com"]`（需要付费 Modal 套餐），按照打印的说明将你的 DNS 指向 Modal，并更新 `OMNIGENT_ACCOUNTS_BASE_URL`（或 OIDC 重定向 URI）以匹配。

### 升级

再次运行 `modal deploy deploy/modal/modal_app.py` — Modal 会重新解析 `ghcr.io/omnigent-ai/omnigent-server:latest`，因此重新部署就是升级。滚动更新会替换容器；运行器会重新连接。

### 费用

Modal 按实际使用量计费：内存约 $0.008/GiB-小时，CPU 按周期计费（因此空闲服务器的 CPU 费用很小）。一个常驻 1 GiB 实例大约运行 **$6–8/月**，这包含在 Starter 套餐的 **$30/月免费额度** 内 — 对于负载较轻的服务器来说，这实际上是免费的。费率：[modal.com/pricing](https://modal.com/pricing)。

## 用于运行器主机的沙箱

Modal 沙箱为你提供用于运行 Omnigent 主机的一次性云机器 — 无需将笔记本电脑绑定到会话，也无需照看虚拟机。有两种使用方式：

1. **CLI 启动的沙箱** — 你从终端配置一个沙箱，并将其注册为服务器的主机。适用于开发以及在云端运行本地检出代码。
2. **服务器管理的沙箱** — 当使用 `"host_type": "managed"` 创建会话时，服务器自动配置一个沙箱，并在会话删除时终止它。适用于用户无需考虑主机的生产部署。

两者都从官方预构建的主机镜像启动，因此启动只需几秒钟，而不是几分钟。

### 沙箱前提条件

```bash
pip install 'omnigent[modal]'   # 安装 modal SDK 扩展
modal token new                  # 一次性浏览器认证 Modal
```

`modal token new` 会写入 `~/.modal.toml`。任何 Omnigent 需要与 Modal 通信的地方（CLI 流程中的笔记本电脑、托管流程中的服务器），Modal 凭据必须可用 — 要么是该文件，要么是 `MODAL_TOKEN_ID` / `MODAL_TOKEN_SECRET` 环境变量。

### 主机镜像

沙箱从 `ghcr.io/omnigent-ai/omnigent-host:latest` 启动，该镜像由 CI 从 [`deploy/docker/Dockerfile`](../docker/Dockerfile) 的 `host` 目标发布，预装了 Omnigent 及其依赖项 — 包括编码工具 CLI（`claude`、`codex`、`pi`、`kiro-cli`），因此任何工具上的代理都可以运行，无需在沙箱内安装。

要使用不同的镜像（Fork 或额外内置工具），构建相同目标并将其推送到 Modal 可以拉取的任何位置：

```bash
docker build -f deploy/docker/Dockerfile --target host \
  -t docker.io/<you>/omnigent-host:latest .
docker push docker.io/<you>/omnigent-host:latest
```

然后将 Omnigent 指向它 — CLI 流程使用 `OMNIGENT_MODAL_HOST_IMAGE`，托管流程在服务器配置中使用 `sandbox.modal.image`（见下文）。对于私有镜像仓库，将 `OMNIGENT_MODAL_REGISTRY_SECRET` 设置为包含 `REGISTRY_USERNAME` / `REGISTRY_PASSWORD` 的 [Modal 密钥](https://modal.com/secrets) 的名称。

> [!NOTE]
> 在 Apple Silicon 上构建？请传递 `--platform linux/amd64` — Modal 沙箱运行 x86_64。

### CLI 启动的沙箱

配置一个沙箱并将你的本地检出代码发送到其中：

```bash
omnigent sandbox create --provider modal
```

这会拉取主机镜像，从你的本地检出代码构建 wheel 包，并将它们叠加在镜像之上 — 因此沙箱运行的是*你的*代码，而不是镜像构建时的代码。然后将其注册为服务器的主机：

```bash
omnigent sandbox connect --provider modal \
  --sandbox-id <id-printed-by-create> \
  --server https://your-host
```

`connect` 在沙箱内运行 `omnigent host`，并在你的终端中保持连接打开 — Ctrl-C 会将其拆除。针对该主机的新会话现在在沙箱中运行。

在一个服务器上运行多个沙箱？为每个 `connect` 传递唯一的 `--host-name <label>` — 服务器以（所有者，名称）为键来标识主机，共享主机名的沙箱会发生冲突。

沙箱是一次性的。当你的代码更改时，创建一个新的。

> [!NOTE]
> Modal 将沙箱生命周期限制为 24 小时（平台硬限制）。重新运行 `create` + `connect` 将主机滚动到新的沙箱上。

对于提供方侧的生命周期管理（列表 / 状态 / 终止），请使用 Modal 自己的工具 — [Modal 仪表板](https://modal.com/sandboxes) 或 `modal` CLI。

### 连接到需要认证的服务器

`connect` 在沙箱内运行 `omnigent host`，当该主机回拨到需要认证的服务器时，必须提供凭据。交互式 `omnigent login` 浏览器流程无法在沙箱内运行，因此请注入相关服务器的密钥：将它们存放在 [Modal 密钥](https://modal.com/secrets) 中，并在运行 `create` 之前在 `OMNIGENT_MODAL_SANDBOX_SECRETS`（逗号分隔）中指定其名称：

```bash
modal secret create omnigent-server-auth \
  DATABRICKS_HOST=https://example.databricks.com \
  DATABRICKS_TOKEN=<your-pat>
export OMNIGENT_MODAL_SANDBOX_SECRETS=omnigent-server-auth
omnigent sandbox create --provider modal
```

沙箱内的主机在每次连接和重新连接时都会从这些凭据中生成一个新的 bearer token。对于由 Databricks 认证前置的服务器，注入 `DATABRICKS_HOST` 以及 `DATABRICKS_TOKEN`（PAT）或 `DATABRICKS_CLIENT_ID` / `DATABRICKS_CLIENT_SECRET`（OAuth 服务主体 — 重新生成 token 可使长期存在的沙箱在任何单个 token 过期后仍保持连接）。

主机隧道上不需要认证的服务器不需要这些，[服务器管理的沙箱](#服务器管理的沙箱) 也不需要 — 它们会自动使用服务器为每次启动生成的 token 进行认证。

（相同的环境变量也为 CLI 启动的沙箱携带 LLM / git 凭据 — `OMNIGENT_MODAL_SANDBOX_SECRETS` 中指定的任何密钥都会进入沙箱环境，就像 `sandbox.modal.secrets` 对托管启动所做的那样。）

### 服务器管理的沙箱

使用托管主机时，服务器为每个会话执行上述所有操作。在服务器配置中添加 `sandbox:` 部分（`omnigent server -c config.yaml`，或 `<data_dir>/config.yaml`）：

```yaml
sandbox:
  provider: modal
  server_url: https://your-host    # 沙箱回拨的公共 URL
```

`server_url` 必须*从 Modal 的云*可达 — 一个公共 HTTPS URL，而不是 `localhost`。服务器本身需要在其环境中具有 Modal 凭据（`MODAL_TOKEN_ID` / `MODAL_TOKEN_SECRET`，或挂载的 `~/.modal.toml`）。

现在使用 `host_type: "managed"` 创建会话：

```bash
curl -X POST https://your-host/v1/sessions \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "agent_...", "host_type": "managed"}'
```

创建立即返回；服务器在后台配置一个新的沙箱，在其中启动一个主机，并在主机上线后将会话绑定（此时 `host_id` / `workspace` 出现在 `GET /v1/sessions/{id}` 上）。在此之前发布的消息会等待启动完成，因此你可以立即发送第一个提示。删除会话会终止沙箱并移除主机。每个沙箱使用服务器生成的每次启动 token 进行回拨认证 — 用户凭据永远不会进入沙箱。

可选的 `modal:` 设置：

```yaml
sandbox:
  provider: modal
  server_url: https://your-host
  modal:
    image: docker.io/<you>/omnigent-host:latest   # 默认：官方镜像
    secrets: [omnigent-llm]                       # 要注入的 Modal 密钥
```

顶层 `sandbox.host_config:`（提供方无关）包含逐字的沙箱内 `~/.omnigent/config.yaml` 内容 — 例如，将工具路由到自托管网关的 `providers:` 块 — 在 `omnigent host` 启动之前安装到沙箱中。该块由服务器管理：先前启动注入的条目会在下次启动/恢复时被替换或移除，而在沙箱内创建的配置则保留。通过 `api_key_ref: env:VAR` 将密钥排除在外（在沙箱中针对注入的环境变量解析）。有关形状，请参阅 [sandbox-runners 配置表](../kubernetes/overlays/sandbox-runners/README.md#configuration-sandbox-configyaml)。

### 托管沙箱的 LLM 凭据

新的沙箱没有 API 密钥。将你的提供方凭据存放在 [Modal 密钥](https://modal.com/secrets) 中，并将其列在 `sandbox.modal.secrets` 下 — 其环境变量会注入到每个托管沙箱中，沙箱内的主机会将标准工具凭据变量转发给其运行器：

```bash
modal secret create omnigent-llm \
  OMNIGENT_ANTHROPIC_API_KEY=sk-ant-… OPENAI_API_KEY=sk-…
```

转发的集合涵盖了工具本身解析的变量 — 并且远远超出了第一方 API。`*_BASE_URL` 变量将每个工具重定向到*任何*兼容的端点，因此相同的机制涵盖了前沿提供方、像 [OpenRouter](https://openrouter.ai) 和 [LiteLLM](https://docs.litellm.ai) 这样的网关，以及自托管开源模型：

| 变量 | 启用 |
|---|---|
| `OMNIGENT_ANTHROPIC_API_KEY` 或 `ANTHROPIC_API_KEY` | Anthropic API 上的 Claude 模型（claude-sdk、pi、claude-code 工具）。对于 Claude Code，优先使用 `OMNIGENT_` 形式，这样原始 `ANTHROPIC_API_KEY` 环境变量就不会出现在 CLI 进程中。 |
| `ANTHROPIC_AUTH_TOKEN`、`ANTHROPIC_BASE_URL` | Anthropic 兼容网关 — 将 claude-code 指向 LiteLLM 代理、Bedrock/Vertex 桥接或企业网关 |
| `CLAUDE_CODE_OAUTH_TOKEN` | 使用 Claude 订阅的 claude-code（无需 API 密钥） |
| `OPENAI_API_KEY` | OpenAI API 上的 OpenAI 模型（codex、openai-agents 工具） |
| `OPENAI_BASE_URL` | 任何 OpenAI 兼容端点 — 开放模型生态的事实标准 API。网关（OpenRouter、LiteLLM）、托管开放权重提供方（Together、Fireworks、Groq）或自托管 vLLM / Ollama — 这就是 Llama、Qwen、DeepSeek 等模型的接入方式 |
| `CODEX_ACCESS_TOKEN` | 使用 ChatGPT Business/Enterprise 工作区的 codex |
| `GEMINI_API_KEY` | Google AI API 上的 Gemini 模型 |

常见设置：

- **使用 API 密钥的 Claude** — 将 `OMNIGENT_ANTHROPIC_API_KEY` 放入密钥中。Omnigent 会将其解析为 Claude Code 的 `apiKeyHelper`；除非你接受 Claude Code 检测到原始自定义密钥环境变量，否则不要同时设置 `ANTHROPIC_API_KEY`。
- **使用订阅的 Claude** — 在你自己的机器上运行 `claude setup-token`（一次性浏览器认证），并将生成的长期 token 存储为 `CLAUDE_CODE_OAUTH_TOKEN`。
- **使用 API 密钥的 Codex** — 将 `OPENAI_API_KEY` 放入密钥中。
- **使用 ChatGPT Business/Enterprise 套餐的 Codex** — 在 ChatGPT 管理控制台中生成 [Codex 访问令牌](https://developers.openai.com/codex/enterprise/access-tokens)（工作区管理员必须授予权限），并将其存储为 `CODEX_ACCESS_TOKEN`。
- **使用 ChatGPT Plus/Pro 套餐的 Codex** — 个人套餐没有无头令牌。Codex 将个人套餐认证存储在 `~/.codex/auth.json` 中，刷新令牌实际上是单次使用的，因此跨机器复制该文件会使彼此失效 — 无法通过共享密钥注入到一次性沙箱中。