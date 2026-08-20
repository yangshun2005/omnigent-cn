# Omnigent on BoxLite

[BoxLite](https://github.com/boxlite-ai/boxlite) 是一个可嵌入的微虚拟机 + OCI 运行时（“用于沙箱的 SQLite”）。它在每个 Omnigent 主机内部运行一个轻量级虚拟机（拥有自己的内核——Linux 上使用 KVM，macOS 上使用 Hypervisor.framework），并从标准 OCI 镜像启动。

boxlite 提供程序**仅支持服务器管理**：当会话以 `"host_type": "managed"` 创建时，服务器会自动配置一个 box，在其中启动 `omnigent host`，并在会话删除时将其移除。（目前还没有针对 boxlite 的 `omnigent sandbox create` CLI 引导程序——请参阅[限制](#limitations)。）

单个 `boxlite` 提供程序涵盖**两种**运行时目标，通过配置选择：

- **本地**（默认——无 `cloud:` 块）：BoxLite 嵌入在 Omnigent 服务器进程中。**无需守护进程、无需 `boxlite serve`、无需 root 权限。** Box 是服务器主机上的微虚拟机，因此该主机需要硬件虚拟化。这是首个本地、硬件隔离、持久化的运行器——无需云账户。
- **云端**（包含 `endpoint` 的 `cloud:` 块）：作为远程 `boxlite serve` 池的轻量 REST 客户端。Box 在池上运行；服务器通过 HTTP 访问它们。与 Modal / Daytona 提供程序角色相同，但为自托管。

两种模式通过互斥的 `local:` / `cloud:` 子块进行配置（请参阅[服务器配置](#server-configuration)）。

Box 从官方预构建主机镜像启动，因此一旦镜像在本地缓存，启动只需数秒（首次从给定镜像启动时会拉取镜像，可能需要几分钟）。

## 前提条件

```bash
pip install 'omnigent[boxlite]'   # 安装 boxlite SDK 扩展
```

**本地模式**额外需要*服务器主机*上的硬件虚拟化：

- **Linux：** 启用并访问 KVM——`/dev/kvm` 必须存在，且服务器用户必须在 `kvm` 组中。
- **macOS（Apple Silicon）：** Hypervisor.framework，始终可用。

**云端模式**需要一个可访问的 `boxlite serve` 端点；服务器主机无需虚拟化。

## 服务器配置

在服务器配置（`omnigent server -c …` / `OMNIGENT_CONFIG` / `<data_dir>/config.yaml`）中添加 `sandbox:` 块。

### 本地微虚拟机（无需云账户）

```yaml
sandbox:
  provider: boxlite
  server_url: https://omnigent.example.com   # box 内的主机回拨此地址
```

顶层 `sandbox.host_config:`（与提供程序无关）包含沙箱内 `~/.omnigent/config.yaml` 的逐字内容——例如，通过自托管网关路由 harness 的 `providers:` 块——在 `omnigent host` 启动前安装到沙箱中。该块由服务器管理：先前启动时注入的条目会在下次启动/恢复时被替换或移除，而沙箱内创建的配置则得以保留。通过 `api_key_ref: env:VAR` 避免在配置中存放机密（在沙箱中针对注入的环境变量解析）。有关结构，请参阅[沙箱运行器配置表](../kubernetes/overlays/sandbox-runners/README.md#configuration-sandbox-configyaml)。

`provider` + `server_url` 即为完整配置：镜像默认为官方预构建主机镜像，box 在本地运行。

### 云端（远程 `boxlite serve` 池）

```yaml
sandbox:
  provider: boxlite
  server_url: https://omnigent.example.com
  boxlite:
    image: docker.io/me/omnigent-host:latest     # 可选，共享；默认：官方镜像
    env: [OPENAI_API_KEY, GIT_TOKEN]             # 可选，共享；服务器环境变量名称
    disk_size_gb: 100                            # 可选，共享；默认：SDK 默认值
    cloud:
      endpoint: https://boxlite.example.com:8100 # 选择云端模式
```

`local:` 和 `cloud:` **互斥**——一个会话只能以一种模式运行。提供程序凭据**不**在此文件中（12-factor 原则）：在云端模式下，API 密钥从服务器环境中的 `BOXLITE_API_KEY` 读取。

### 本地运行时自定义（数据目录、私有主机镜像）

本地模式嵌入 boxlite 运行时，因此您可以将其指向特定的数据目录，并为其提供凭据以拉取**私有**主机镜像（云端提供程序镜像仓库密钥的本地对应物）：

```yaml
sandbox:
  provider: boxlite
  server_url: https://omnigent.example.com
  boxlite:
    image: ghcr.io/acme/omnigent-host:latest   # 共享
    local:                           # 本地模式块（与 `cloud` 互斥）
      home_dir: /data/boxlite        # 运行时状态 + 镜像缓存（默认 ~/.boxlite）
      registry:
        host: ghcr.io
        username_env: GHCR_USER      # 服务器环境变量的名称（而非值）
        password_env: GHCR_PAT
        # token_env: GHCR_TOKEN      # bearer 令牌替代方案
        # transport: https           # 或 "http"
        # skip_verify: false
```

`local:` 块仅适用于本地模式，且与 `cloud:` 互斥。当省略（或为空）`local:` 时，启动器使用零配置的 `Boxlite.default()` 运行时。镜像仓库凭据在配置时从指定的服务器环境变量中读取——值永远不会存储在配置文件中。

> **安全：** `transport: https`（默认）和 `skip_verify: false` 确保镜像仓库拉取加密且经过证书验证。`transport: http` 会以**明文**发送拉取凭据，而 `skip_verify: true` 会禁用 TLS 验证——仅可在受信任的本地网络上使用。同样，使用 `http://` 协议的云端 `endpoint` 会以明文传输 `BOXLITE_API_KEY`；请优先使用 `https://`。

### 环境变量

| 变量 | 用途 |
|----------|---------|
| `BOXLITE_API_KEY` | 远程 `boxlite serve` 的 API 密钥（仅云端模式）。 |
| `OMNIGENT_BOXLITE_HOST_IMAGE` | 覆盖主机镜像（`sandbox.boxlite.image` 的替代方案）。 |
| `OMNIGENT_BOXLITE_SANDBOX_ENV` | 以逗号分隔的要注入 box 的服务器环境变量名称（`sandbox.boxlite.env` 的替代方案）。 |

`env` 名称在配置时从**服务器自身环境**解析为其值——通常是 harness 的 LLM 凭据（`ANTHROPIC_API_KEY`、`OPENAI_API_KEY`、网关基础 URL）以及 box 内主机转发给运行器的 `GIT_TOKEN`。仅包含名称，因此机密值永远不会存储在配置文件中。

## 工作原理

1. 服务器从预构建主机镜像配置一个 box（`runtime.create(BoxOptions(image=…, auto_remove=False))`）。Box 是持久化的——托管会话机制负责清理。
2. 网络默认为完全出站，因此 box 内的主机可以访问 `server_url`。
3. 服务器在 box 内运行 `omnigent host`（通过 `box.exec`），并在其环境中注入一次性启动令牌；主机通过 WebSocket 隧道回拨并注册。此后，会话使用与所有 Omnigent 主机相同的主机/运行器机制——代理的运行器、工具和 shell 都在 box 内执行。
4. 当沙箱终止时（崩溃，或您执行 `boxlite rm`），持久化的主机身份得以保留，下一条消息将重新启动一个新的 box 代次。

使用 CLI 检查正在运行的 box（`boxlite list`、`boxlite logs <id>`）；box 内主机日志位于 `/tmp/omnigent-host.log`。

## 限制

- **仅限托管模式。** `omnigent sandbox create` / `connect` CLI 引导程序（本地 wheel 分发 + 沙箱内 App OAuth）尚未针对 boxlite 实现。请使用上述服务器托管流程。（后续添加 CLI 引导程序很简单——异步 `Box.copy_into` 支持文件分发；同步 SDK 包装器不支持，这就是启动器使用异步 API 的原因。）
- **网络策略。** Box 默认获得完全出站访问权限。如果您的部署需要白名单，这将是 `BoxOptions` 网络规范的后续工作。