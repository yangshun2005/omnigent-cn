# 基于 NVIDIA OpenShell 的 Omnigent

[NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) 是一个自托管的沙箱提供商。Omnigent 通过官方的 [`openshell`](https://pypi.org/project/openshell/) Python SDK 连接到 OpenShell **网关**，并请求该网关在其配置的计算驱动上创建、执行和删除沙箱。

本指南涵盖 Omnigent 特定的 OpenShell 设置：

- 安装 `openshell` 附加组件；
- 选择一个可用的 OpenShell 网关；
- 使用与 OpenShell 兼容的 Omnigent 主机镜像；
- 配置 CLI 启动或服务器管理的沙箱。

```bash
uv pip install 'omnigent[openshell]'
```

Omnigent 以两种方式使用 OpenShell：

- **CLI 启动**：`omnigent sandbox create` / `connect` 从您的终端配置沙箱，将您的本地代码副本传输到沙箱中，并将其注册为您服务器上的一个主机。
- **服务器管理**：当使用 `"host_type": "managed"` 创建会话时，服务器会自动配置沙箱，并在会话删除时终止它。

这是一份沙箱提供商指南，而非服务器部署目标。

两个特性决定了本指南的其余部分：

- **gRPC，以及您选择的网关——而非 API 密钥。** Omnigent 通过您使用 `openshell gateway select` 激活的 OpenShell 网关进行连接。SDK 的 `from_active_cluster()` 从 `$OPENSHELL_GATEWAY` / `~/.config/openshell/active_gateway` 解析该网关的端点、TLS 材料和 OIDC 令牌。Omnigent 中没有基础 URL 或令牌旋钮——网关设置和认证是 OpenShell 的职责。
- **无本地端口转发。** OpenShell 没有沙箱→笔记本电脑的回调路径，因此沙箱内的交互式 `omnigent login` / App OAuth 步骤会被自动跳过（如同在 Modal、Daytona 和 CoreWeave 上一样）——这对于令牌/OIDC 认证的服务器来说没有问题。

## 前提条件

您需要一个**正在运行的 OpenShell 网关**，带有计算驱动，并在启动器运行的机器上激活。安装和操作网关是 OpenShell 的职责——请遵循 [OpenShell 文档](https://docs.nvidia.com/openshell)。安装运行时和 CLI：

```bash
curl -LsSf https://raw.githubusercontent.com/NVIDIA/OpenShell/main/install.sh | sh
```

（Apple Silicon macOS 安装 Homebrew 公式；Linux 安装 deb/rpm。）

> [!IMPORTANT]
> **网关主机必须是 amd64 Linux。** OpenShell 的监督程序（Landlock/seccomp/netns）在模拟环境下无法可靠运行——在 arm64 主机上（例如通过 colima 的 Apple Silicon），沙箱永远无法达到 READY 状态。官方主机镜像现在发布多架构（amd64 + arm64）。CEL 策略在所有架构上均可用（cel-python 是纯 Python），因此出于监督程序的原因，amd64 变体是搭配 OpenShell 运行的版本。在 Apple Silicon 笔记本电脑上，将网关指向远程 **amd64 Linux** 机器（并将服务器指向该网关），而不是本地 Docker 虚拟机。

### 最小本地 Docker 网关（用于试用）

要进行快速的本地测试，请运行一个由本地 Docker 守护进程支持的 OpenShell 网关。网关需要一个签名密钥，以便沙箱容器可以向其进行身份验证；辅助脚本会创建该密钥、写入网关配置、启动网关、将其注册到 OpenShell CLI，并等待 `openshell status` 报告 `Connected`。

请确保 Docker 正在运行。如果您使用 colima，请在运行脚本前设置 `DOCKER_HOST`：

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
```

然后启动并注册网关：

```bash
deploy/openshell/start-local-docker-gateway.sh
```

该脚本将本地开发状态写入 `~/.openshell-local`，并将网关日志保留在 `~/.openshell-local/gateway.log`。

对于实际部署，请在 TLS 后面运行网关，并使用 OIDC 或 mTLS（参见 OpenShell 文档），然后执行 `openshell gateway add <https-url>` 和 `openshell gateway login`；SDK 会自动从网关元数据中获取 TLS/OIDC 材料——Omnigent 无需额外配置。

> [!WARNING]
> `allow_unauthenticated_users = true` 和 `--disable-tls` 是本地开发的便利设置。请勿在网络中暴露此类网关。

## 主机镜像

沙箱从 `ghcr.io/omnigent-ai/omnigent-host:latest` 启动，该镜像由 CI 从 [`deploy/docker/Dockerfile`](../docker/Dockerfile) 的 `host` 目标发布，并预装了 Omnigent 及其依赖项——包括编码工具 CLI（`claude`、`codex`、`pi`、`kiro-cli`），因此任何工具上的代理都可以运行，无需在沙箱内安装。OpenShell 会将其自己的监督程序注入为容器入口点。

`host` 目标还包含 OpenShell 镜像契约要求的两项内容（对于基于 root 的提供商而言是惰性的）：非 root 的 **`sandbox` 用户/组** 和用于每个沙箱网络命名空间的 **`iproute2`/`nftables`**。与 OpenShell 一起使用的自定义镜像必须包含这两项，否则监督程序拒绝启动。（启动器处理其余的非 root 细节——将每个 exec 的 cwd 和 `$HOME` 固定到 `/home/sandbox`——因此镜像的 `/root` 默认值仍然适用于其他提供商。）

在将镜像与 OpenShell 一起使用之前，请从网关使用的同一 Docker 守护进程对该契约进行冒烟测试：

```bash
docker run --rm --entrypoint sh ghcr.io/omnigent-ai/omnigent-host:latest \
  -lc 'id sandbox && command -v ip && command -v nft'
```

要使用不同的镜像（分支或内置额外工具），请在具有 amd64 Docker 能力的机器上从 Omnigent 仓库检出运行构建，然后将其推送到网关驱动可以拉取的位置：

```bash
docker build -f deploy/docker/Dockerfile --target host \
  --platform linux/amd64 \
  -t docker.io/<you>/omnigent-host:latest .
docker push docker.io/<you>/omnigent-host:latest
```

然后使用 `OMNIGENT_OPENSHELL_HOST_IMAGE` 将 Omnigent 指向它。

> [!NOTE]
> **离线环境？** 请将主机镜像（以及 OpenShell 的监督程序镜像）预加载到网关拉取的镜像仓库中——否则首次从未缓存的镜像启动将等待镜像仓库拉取。

## CLI 启动的沙箱

选择网关后，配置沙箱并将您的本地代码副本传输到其中：

```bash
omnigent sandbox create --provider openshell --server https://your-host
```

这会从主机镜像创建一个沙箱，从您的本地代码副本构建 wheel，并将它们叠加在镜像之上——因此沙箱运行的是*您的*代码，而不是镜像构建时的代码。然后将其注册为您服务器上的一个主机：

```bash
omnigent sandbox connect --provider openshell \
  --sandbox-id <id-printed-by-create> \
  --server https://your-host
```

`connect` 在沙箱内运行 `omnigent host`，并在您的终端中保持连接打开——Ctrl-C 会将其拆除（停止沙箱内的主机）。针对该主机的新会话现在在沙箱中运行。当连接多个沙箱到一个服务器时，请为每个沙箱传递唯一的 `--host-name <label>`（服务器以 (owner, name) 为键来标识主机）。沙箱是一次性的；当您的代码更改时，创建一个新的。

要将 LLM/git 凭据注入沙箱，请在运行 `create` 之前在您的 shell 中设置 `OMNIGENT_OPENSHELL_SANDBOX_ENV` 为逗号分隔的变量名列表——这些命名的变量会在配置时从您的环境复制到沙箱中。列出的名称如果**未**设置，会导致启动大声失败（否则它会在沙箱内部稍后以不透明的工具认证失败的形式出现）：

```bash
export OMNIGENT_OPENSHELL_SANDBOX_ENV=ANTHROPIC_API_KEY,GIT_TOKEN
omnigent sandbox create --provider openshell --server https://your-host
```

## 服务器管理的沙箱

在服务器配置中添加一个 `sandbox:` 部分（`omnigent server -c config.yaml`，或 `<data_dir>/config.yaml`）：

```yaml
sandbox:
  provider: openshell
  server_url: https://your-host    # 沙箱回拨的公共 URL
```

顶层的 `sandbox.host_config:`（提供商无关）包含逐字的沙箱内 `~/.omnigent/config.yaml` 内容——例如，一个 `providers:` 块，将工具路由到自托管网关——在 `omnigent host` 启动之前安装到沙箱中。该块由服务器管理：先前启动注入的条目会在下次启动/恢复时被替换或删除，而沙箱内创建的配置则保留。通过 `api_key_ref: env:VAR` 保持密钥安全（在沙箱中针对注入的 env 解析）。有关形状，请参见 [sandbox-runners 配置表](../kubernetes/overlays/sandbox-runners/README.md#configuration-sandbox-configyaml)。

`provider` + `server_url` 是一个完整的配置。使用 `host_type: "managed"`（API 调用或 Web UI 的 New Sandbox 选项）创建的会话随后在全新的 OpenShell 沙箱上运行；创建立即返回，配置在后台进行，与 [Modal 托管流程](../modal/README.md#server-managed-sandboxes) 完全相同。每个托管沙箱使用服务器铸造的、每次启动的令牌进行回拨认证——服务器连接不需要用户凭据进入沙箱。

```bash
curl -X POST https://your-host/v1/sessions \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "agent_...", "host_type": "managed"}'
```

与云提供商不同，OpenShell 在服务器环境中不需要 API 密钥——**服务器进程**必须具有 OpenShell 网关访问权限：它使用与 CLI 相同的 `from_active_cluster()` 解析进行连接，因此在服务器运行的地方使用 `openshell gateway select` 选择一个网关（或设置 `OPENSHELL_GATEWAY` / `sandbox.openshell.cluster`）。`server_url` 必须**从沙箱**可达——由于 OpenShell 默认拒绝出站流量，这种可达性不是自动的；请参见 [网络出站策略](#network-egress-policy)。

可选的 `openshell:` 设置：

```yaml
sandbox:
  provider: openshell
  server_url: https://your-host
  openshell:
    image: docker.io/<you>/omnigent-host:latest         # 默认：官方镜像
    env: [OPENAI_API_KEY, ANTHROPIC_API_KEY, GIT_TOKEN]  # 要注入的服务器环境变量名称
    cluster: my-gateway                                  # 默认：活动网关
```

托管回拨与服务器认证模式的交互方式是一个框架级行为，所有提供商共享；请参见 [`deploy/cwsandbox/README.md`](../cwsandbox/README.md#managed-hosts-and-server-auth)。

## 网络出站策略

这是 OpenShell 部署中最可能让您出错的部分。OpenShell **默认拒绝**：每个沙箱都在自己的网络命名空间中运行，所有出站流量都强制通过策略代理，任何未明确允许的内容都会被阻止（沙箱内的 `https_proxy` 返回 `403`）。代理和主机在沙箱策略授予权限之前*没有*出站访问权限。策略从镜像中内置的 `/etc/openshell/policy.yaml` 解析，或按沙箱设置；请参见 [OpenShell 策略模式](https://docs.nvidia.com/openshell)。托管主机需要出站访问：

- **服务器 URL**（`server_url`）——主机和运行器通过 WebSocket 隧道回拨；没有它，主机可以连接，但运行器永远不会注册；
- **LLM 提供商主机**——代理的模型调用*在*沙箱内部发起（例如 Gemini 的 `*.googleapis.com`，Claude 的 `api.anthropic.com`，OpenAI 的 `api.openai.com`）；
- **分词器/资产主机**——某些工具在首次使用时获取，例如 `*.blob.core.windows.net`（openai-agents 工具下载 `tiktoken` 编码）。

一个最小的 `network_policies` 块（在镜像的 `policy.yaml` 中）如下所示：

```yaml
network_policies:
  server:
    endpoints: [{ host: "your-host.example.com", port: 443, tls: skip }]
    binaries:  [{ path: /** }]
  llm:
    endpoints: [{ host: "*.googleapis.com", port: 443, tls: skip }]
    binaries:  [{ path: /** }]
```

> [!IMPORTANT]
> **将代理变量转发给运行器。** 主机继承沙箱的 `https_proxy`/`http_proxy`，但它生成的运行器子进程**不会**——因此即使主机已连接，运行器也会因 `Temporary failure in name resolution` 而失败。注入 `OMNIGENT_RUNNER_ENV_PASSTHROUGH` 并指定代理变量，以便主机转发它们：
> ```yaml
> sandbox:
>   openshell:
>     env: [OMNIGENT_RUNNER_ENV_PASSTHROUGH, …]   # 在服务器环境中设置的值：
> # OMNIGENT_RUNNER_ENV_PASSTHROUGH=https_proxy,http_proxy,HTTPS_PROXY,HTTP_PROXY,NO_PROXY,no_proxy
> ```

> [!TIP]
> 对于 LLM 流量，OpenShell 推荐使用其**推理路由**，而不是直接允许列出提供商主机，这样被盗的密钥就无法从沙箱内部到达提供商。上面的允许列表是让一轮对话工作的最简单路径；推理路由是加固的路径。

## 模型凭据（LLM 密钥）

全新的沙箱没有模型凭据。在 `OMNIGENT_OPENSHELL_SANDBOX_ENV` 中指定要注入的变量名；启动器将值从您的环境复制到沙箱中，沙箱内的主机将标准的工具凭据变量（`ANTHROPIC_API_KEY`、`CLAUDE_CODE_OAUTH_TOKEN`、`OPENAI_API_KEY`、`OPENAI_BASE_URL`、`GEMINI_API_KEY` 等）转发给其运行器。

```bash
export ANTHROPIC_API_KEY=sk-ant-…
export OMNIGENT_OPENSHELL_SANDBOX_ENV=ANTHROPIC_API_KEY
```

要注入哪些变量——提供商、网关、订阅——与其他提供商相同；请参见 [Modal 变量表和按计划配方](../modal/README.md#llm-credentials-for-managed-sandboxes)。对于 Claude **订阅**，请在您自己的机器上运行 `claude setup-token`（一次性浏览器认证），并注入生成的 `CLAUDE_CODE_OAUTH_TOKEN`。对于标准集之外的 env 变量，注入 `OMNIGENT_RUNNER_ENV_PASSTHROUGH=NAME1,NAME2`。

> [!TIP]
> OpenShell 还可以通过其声明式 YAML 策略在沙箱边界强制执行凭据和出站策略（网关侧功能，独立于 Omnigent）。请参见 [OpenShell 策略文档](https://docs.nvidia.com/openshell)。

## Git 凭据（私有仓库）

通过 `OMNIGENT_OPENSHELL_SANDBOX_ENV` 将 HTTPS 令牌注入为 `GIT_TOKEN`（GitLab：添加 `GIT_USERNAME=oauth2`）。主机镜像的 git 凭据助手会从中响应 HTTPS 认证，用于启动时的克隆以及代理后续的 `fetch` / `push`，不向磁盘写入任何内容。使用 HTTPS 仓库 URL。各提供商的详细信息与 [Modal git 指南](../modal/README.md#git-credentials-private-repositories) 一致。

## 工作原理

- **连接。** `OpenShellSandboxLauncher` 通过 `from_active_cluster()` 构建 `SandboxClient`，并通过 gRPC 调用网关：`CreateSandbox` + `wait_ready` 用于配置，`ExecSandbox` 用于运行命令，`DeleteSandbox` 用于终止。
- **文件传输。** OpenShell 暴露命令执行但没有上传 RPC，因此 `put` 将文件字节流式传输到 exec 通道的 stdin 上的 `cat`（NVIDIA 自己的 LangChain 后端使用相同的方法）。Wheel 以这种方式传输，然后使用共享的主机镜像叠加命令安装。
- **沙箱身份。** OpenShell 为每个沙箱分配一个宠物名（例如 `touched-urial`）；该名称是 Omnigent 打印并重用的句柄。请求的 `--name` 仅供参考。
- **非 root 执行。** OpenShell 以 `sandbox` 用户身份运行代理，因此启动器将每个 exec 的 cwd 和 `$HOME` 固定到 `/home/sandbox`（镜像为基于 root 的提供商保留 `/root` 作为默认值）。
- **长生命周期主机。** OpenShell 在 exec 返回的瞬间终止 exec 的进程树，因此沙箱内的主机无法使用通常的 `setsid nohup … &` 分离（它会立即被回收）。启动器改为将其作为前台 exec 运行，在守护线程上保持打开，持续会话的整个生命周期。

## 故障排除

- **`docker sandboxes require gateway JWT auth; configure [openshell.gateway.gateway_jwt]`** —— Docker 驱动需要网关铸造的沙箱 JWT。生成 Ed25519 密钥材料并添加 `[openshell.gateway.gateway_jwt]` 块，如 [最小本地 Docker 网关](#minimal-local-docker-gateway-for-trying-it-out) 所示，然后重启网关。
- **`No OpenShell server configured` / `Could not connect to an OpenShell gateway`** —— 没有活动的网关。运行 `openshell gateway select <