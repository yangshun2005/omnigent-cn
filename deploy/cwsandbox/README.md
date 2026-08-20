# CoreWeave Sandbox 提供商

[CoreWeave Sandbox](https://docs.coreweave.com/products/sandboxes) 为您提供可随时使用的云端机器，用于运行 Omnigent 主机，支持两种方式：

- **CLI 启动**：`omnigent sandbox create` / `connect` 从您的终端预配置一个沙箱，将您的本地代码库副本传输到沙箱中，并将其注册为您服务器上的一个主机。
- **服务器管理**：当使用 `"host_type": "managed"` 创建会话时，服务器会自动预配置一个沙箱，并在会话删除时终止它。

启动器封装了官方的 [`cwsandbox`](https://github.com/coreweave/cwsandbox-client) Python SDK，通过 `cwsandbox` 附加依赖进行门控，并采用惰性导入——与 Modal 和 Daytona 启动器的方式相同。沙箱从官方预构建的主机镜像启动，因此启动只需数秒。

以下两个特性影响了本指南的其余部分：

- **无本地端口转发。** CoreWeave Sandbox 无法转发沙箱→笔记本电脑的回调端口，因此沙箱内的交互式 `omnigent login` / App OAuth 步骤会被自动跳过（与 Modal 和 Daytona 相同）——适用于令牌/OIDC 认证的服务器。
- **默认无出站流量。** CW Sandbox 默认阻止出站流量，除非明确请求；启动器会请求 `egress_mode: internet`，以便主机能够连接到您的服务器，代理能够连接到其模型端点。

```bash
pip install 'omnigent[cwsandbox]'
```

## 前提条件

创建一个 CoreWeave Sandbox API 密钥，并使其在启动器运行的环境中可用——对于 CLI 流程，是您的 shell；对于托管沙箱，是**服务器**进程（遵循 12-factor 原则；切勿放在配置文件中）：

```bash
export CWSANDBOX_API_KEY=...                          # CoreWeave Sandbox API 密钥
export CWSANDBOX_BASE_URL=https://api.cwsandbox.com   # 可选（这是默认值）
```

## 主机镜像

沙箱从 `ghcr.io/omnigent-ai/omnigent-host:latest` 启动，该镜像由 CI 从 [`deploy/docker/Dockerfile`](../docker/Dockerfile) 的 `host` 目标发布，预装了 Omnigent 及其依赖项——包括编码工具链 CLI（`claude`、`codex`、`pi`、`kiro-cli`），因此任何工具链上的代理都无需在沙箱内安装即可运行。

要使用不同的镜像（例如 Fork 版本，或内置了额外工具），请构建相同的目标并将其推送到 CoreWeave 可以拉取的任何位置：

```bash
docker build -f deploy/docker/Dockerfile --target host \
  --platform linux/amd64 \
  -t docker.io/<you>/omnigent-host:latest .
docker push docker.io/<you>/omnigent-host:latest
```

然后让 Omnigent 指向它——CLI 流程使用 `OMNIGENT_CWSANDBOX_HOST_IMAGE`，托管流程在服务器配置中使用 `sandbox.cwsandbox.image`。

> [!NOTE]
> 在 Apple Silicon 上构建？请传递 `--platform linux/amd64`——沙箱运行在 x86_64 架构上。

## CLI 启动的沙箱

预配置一个沙箱并将您的本地代码库副本传输到其中：

```bash
omnigent sandbox create --provider cwsandbox --server https://your-host
```

这会拉取主机镜像，从您的本地代码库构建 wheels，并将其覆盖在镜像之上——因此沙箱运行的是*您的*代码，而不是镜像构建时所用的代码。然后将其注册为您服务器上的一个主机：

```bash
omnigent sandbox connect --provider cwsandbox \
  --sandbox-id <id-printed-by-create> \
  --server https://your-host
```

`connect` 会在沙箱内运行 `omnigent host`，并在您的终端中保持连接打开——按 Ctrl-C 可将其拆除。现在，针对该主机的新会话将在沙箱中运行。

需要在一个服务器上运行多个沙箱？为每个 `connect` 传递唯一的 `--host-name <label>`——服务器以（所有者，名称）为键来标识主机，共享主机名的沙箱会发生冲突。

沙箱是一次性的。当您的代码发生变化时，请创建一个新的沙箱。

要向 CLI 启动的沙箱注入 LLM/Git 凭据，请在运行 `create` 之前，在您的 shell 中将 `OMNIGENT_CWSANDBOX_SANDBOX_ENV` 设置为逗号分隔的变量名列表（例如 `ANTHROPIC_API_KEY,GIT_TOKEN`）——这些命名变量会在预配置时从您的环境中复制到沙箱中。列表中**未**设置的名称会导致启动大声失败（否则它会在沙箱内部以模糊的工具链认证失败的形式在很久之后才显现出来）。

### 连接到需要认证的服务器

`connect` 会在沙箱内运行 `omnigent host`，当该主机回拨到需要认证的服务器时，必须提供凭据。交互式的 `omnigent login` 浏览器流程无法在沙箱内运行（没有回调端口转发），因此请改为注入相关服务器的密钥——在 `create` 之前将它们命名在 `OMNIGENT_CWSANDBOX_SANDBOX_ENV` 中：

```bash
export OMNIGENT_CWSANDBOX_SANDBOX_ENV=DATABRICKS_HOST,DATABRICKS_TOKEN
omnigent sandbox create --provider cwsandbox --server https://your-host
```

沙箱内的主机会在每次连接和重新连接时从这些凭据中生成一个新的 bearer 令牌。对于 Databricks 前置的服务器，请注入 `DATABRICKS_HOST` 以及 `DATABRICKS_TOKEN`（PAT）或 `DATABRICKS_CLIENT_ID` / `DATABRICKS_CLIENT_SECRET`（OAuth 服务主体——重新生成令牌可使长期存在的沙箱在单个令牌过期后仍保持连接）。

如果服务器在主机隧道上不需要认证，则无需这些配置，[服务器管理的沙箱](#服务器管理的沙箱) 也不需要——它们会自动使用服务器为每次启动生成的令牌进行认证。

## 服务器管理的沙箱

在服务器配置（`omnigent server -c config.yaml` 或 `<data_dir>/config.yaml`）中添加 `sandbox:` 部分：

```yaml
sandbox:
  provider: cwsandbox
  server_url: https://your-host    # 沙箱回拨的公共 URL
```

顶层的 `sandbox.host_config:`（提供商无关）包含沙箱内 `~/.omnigent/config.yaml` 的逐字内容——例如，一个 `providers:` 块将工具链路由到自托管的网关——会在 `omnigent host` 启动之前安装到沙箱中。该块由服务器管理：上次启动注入的条目会在下次启动/恢复时被替换或移除，而在沙箱内创建的配置则会保留。通过 `api_key_ref: env:VAR` 避免密钥泄露（在沙箱中针对注入的环境变量进行解析）。有关结构，请参阅 [sandbox-runners 配置表](../kubernetes/overlays/sandbox-runners/README.md#configuration-sandbox-configyaml)。

`provider` + `server_url` 就是一个完整的配置。`server_url` **必须能从 CoreWeave 访问**——沙箱内的主机会向其打开出站 WebSocket，而不是 `localhost`。对于本地测试，请使用隧道（`cloudflared` / `ngrok`）暴露您的服务器，并将 `server_url` 指向隧道 URL。服务器本身需要在其环境中设置 `CWSANDBOX_API_KEY`（以及可选的 `CWSANDBOX_BASE_URL`）。

使用 `host_type: "managed"`（通过 API 调用或 Web UI 的“新建沙箱”选项）创建的会话随后会在全新的 CW 沙箱上运行；创建请求会立即返回，预配置在后台进行，与 [Modal 托管流程](../modal/README.md#server-managed-sandboxes) 完全相同——包括仓库工作区、首条消息会合以及失效沙箱的重新启动。

```bash
curl -X POST https://your-host/v1/sessions \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "agent_...", "host_type": "managed"}'
```

每个托管沙箱都会使用服务器为每次启动生成的令牌进行回拨认证；服务器连接不需要用户凭据进入沙箱。

可选的 `cwsandbox:` 设置：

```yaml
sandbox:
  provider: cwsandbox
  server_url: https://your-host
  cwsandbox:
    image: docker.io/<you>/omnigent-host:latest        # 默认：官方镜像
    env: [OPENAI_API_KEY, ANTHROPIC_API_KEY, GIT_TOKEN]  # 要注入的服务器环境变量名称
```

### 托管主机与服务器认证

回拨的认证方式取决于**服务器**如何进行认证，在部署之前有一个交互点值得了解。托管沙箱会向服务器打开两种连接：**主机隧道**，由每次启动的令牌直接认证（始终有效）；以及每个会话一个的 **runner 隧道**，由 runner 子进程打开——它使用其能够解析的任何服务器凭据进行认证，**而非**每次启动的主机令牌。

其结果是：

- **Header / OIDC 代理认证，或单用户（无认证）服务器**——runner 隧道不需要额外的身份，因此托管主机开箱即用。
- **内置的 `accounts` 提供商（`OMNIGENT_AUTH_ENABLED=1`）**——runner 隧道额外需要*用户*身份，而每次启动的主机令牌并不携带该身份，因此 runner 回拨会被拒绝（`403`），即使主机隧道可以连接。这是框架级别的托管主机交互，**所有**沙箱提供商（Modal / Daytona / Islo / cwsandbox）都共享此行为，并非 cwsandbox 特有。

因此，对于托管的 cwsandbox 部署，请为服务器前置 **header 或 OIDC 认证**（反向代理 / IdP 在每个请求上注入用户身份，包括 runner WebSocket——请参阅 [`deploy/README.md#auth`](../README.md#auth)），或者以单用户模式运行。`accounts` 提供商适用于 CLI 启动的主机（您执行 `omnigent login`，沙箱内主机转发的是该令牌），但尚不适用于托管的 runner 回拨。

## 模型凭据（LLM 密钥）

全新的沙箱没有模型凭据。在 `OMNIGENT_CWSANDBOX_SANDBOX_ENV`（CLI）或 `sandbox.cwsandbox.env`（托管）中指定要注入的变量；启动器会将启动环境中的值复制到沙箱中，沙箱内的主机会将标准的工具链凭据变量转发给其 runner：

```bash
export ANTHROPIC_API_KEY=sk-ant-…   # 在服务器上（托管）或在您的 shell 中（CLI）
```

```yaml
sandbox:
  provider: cwsandbox
  server_url: https://your-host
  cwsandbox:
    env: [ANTHROPIC_API_KEY]
```

要注入哪些变量——提供商、网关、订阅、git——与 Modal 相同；请参阅 [变量表和按计划的配置](../modal/README.md#llm-credentials-for-managed-sandboxes) 以及 [git 凭据](../modal/README.md#git-credentials-private-repositories)。对于 Claude **订阅**，请专门在您自己的机器上运行 `claude setup-token`（一次性浏览器认证），并将生成的长期令牌作为 `CLAUDE_CODE_OAUTH_TOKEN` 注入。对于标准集合之外的环境变量，请注入 `OMNIGENT_RUNNER_ENV_PASSTHROUGH=NAME1,NAME2`。

## Git 凭据（私有仓库）

通过 `OMNIGENT_CWSANDBOX_SANDBOX_ENV` / `sandbox.cwsandbox.env` 将 HTTPS 令牌作为 `GIT_TOKEN` 注入（GitLab：添加 `GIT_USERNAME=oauth2`）。主机镜像的 git 凭据助手会使用它来响应 HTTPS 认证，无论是启动时的克隆还是代理后续的 `fetch` / `push`，都不会写入磁盘。请使用 HTTPS 仓库 URL。各提供商的具体细节与 [Modal git 指南](../modal/README.md#git-credentials-private-repositories) 一致。

## 安全注意事项

- **注入的凭据存在于 CoreWeave 的控制平面中。** 启动器会将 `sandbox.cwsandbox.env` 的值作为沙箱环境变量传递给 CoreWeave API，因此第三方会在沙箱的生命周期内持有您注入的任何内容（LLM 密钥、`GIT_TOKEN`）。请优先使用**受限的、短期的**凭据：一个仅限于会话所需仓库的细粒度 PAT，或者一个网关令牌而非根提供商密钥。
- **所有托管沙箱共享一个 CoreWeave 组织 + `CWSANDBOX_API_KEY`。** 跨用户隔离依赖于 CoreWeave 的沙箱边界，而共享密钥可以枚举和删除任何沙箱——与 Modal 和 Daytona 提供商相同的单租户组织形态。请将该组织仅限于此工作负载，不用于其他任何用途。
- **启动令牌的生命周期与沙箱生命周期一致。** CW Sandbox 的生命周期可由操作员覆盖（`OMNIGENT_CWSANDBOX_MAX_LIFETIME_S`，默认 24 小时），因此每次启动的主机令牌 TTL 由其派生——始终高于上限，因此活跃的沙箱可以在重新连接时重新认证，而泄露的令牌则无法比其来源的沙箱存活更久。重新启动会生成全新的令牌。

## 注意事项 / 限制

- 沙箱会在 `max_lifetime_seconds`（默认 24 小时；可通过 `OMNIGENT_CWSANDBOX_MAX_LIFETIME_S` 覆盖）后被回收。托管的启动令牌 TTL 设置在该值之上，以便重新连接持续有效。
- CW Sandbox 上的出站流量默认为无；启动器会请求 `egress_mode: internet`，以便主机能够连接到服务器，代理能够连接到其模型端点。

## 故障排除

- **“托管主机未在 120 秒内上线”**——服务器会等待沙箱内主机注册最多两分钟。如果超时，请检查 `server_url` 是否可以从 CoreWeave 公开访问，然后检查沙箱内主机日志：`/tmp/omnigent-host.log`。
- **首次启动缓慢**——从给定镜像的首次启动需要等待冷启动的镜像仓库拉取，之后沙箱才就绪；后续启动会复用缓存的镜像并在数秒内启动。
- **代理没有凭据**——验证注入的变量名是否与转发的集合匹配（或在 `OMNIGENT_RUNNER_ENV_PASSTHROUGH` 中命名），以及每个名称是否确实在启动环境中设置。

## 环境变量参考

| 变量 | 读取位置 | 用途 |
|---|---|---|
| `CWSANDBOX_API_KEY` | CLI 机器 / 服务器 | CoreWeave Sandbox API 凭据（必需） |
| `CWSANDBOX_BASE_URL` | CLI 机器 / 服务器 | 非默认的 CW Sandbox API 端点（默认 `https://api.cwsandbox.com`） |
| `OMNIGENT_CWSANDBOX_HOST_IMAGE` | CLI 机器 / 服务器 | 覆盖主机镜像引用（托管时 `sandbox.cwsandbox.image` 优先） |
| `OMNIGENT_CWSANDBOX_SANDBOX_ENV` | CLI 机器 / 服务器 | 要注入的启动器侧环境变量名称，逗号分隔（托管时 `sandbox.cwsandbox.env` 优先） |
| `OMNIGENT_CWSANDBOX_MAX_LIFETIME_S` | CLI 机器 / 服务器 | 沙箱生命周期上限（秒，默认 24 小时）；同时派生托管的启动令牌 TTL |
| `OMNIGENT_RUNNER_ENV_PASSTHROUGH` | 沙箱内（注入） | 主机转发给 runner 的额外环境变量名称 |
| `GIT_TOKEN` / `GIT_USERNAME` | 沙箱内（注入） | 用于私有仓库克隆 / 获取 / 推送的 HTTPS 凭据 |

## 冒烟测试

直接验证 API 原语（无需安装 Omnigent 或 SDK——仅需标准库和 curl）：

```bash
export CWSANDBOX_API_KEY=...
python tests/e2e/integrations/deploy/cwsandbox/smoke_test.py
```