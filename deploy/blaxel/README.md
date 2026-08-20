# Blaxel 沙箱提供商

从您的终端在 Blaxel 沙箱中运行 Omnigent 主机，或让 Omnigent 服务器为每个托管会话创建一个沙箱。

- **CLI 启动：** `omnigent sandbox create` 会打包您的本地检出代码，然后 `connect` 将沙箱注册为主机。
- **服务器托管：** 新建聊天或 `POST /v1/sessions` 会创建沙箱，并在会话结束时将其删除。

## 前提条件

安装可选的 Python SDK 和 [Blaxel CLI](https://docs.blaxel.ai/cli-reference/introduction)。然后登录到您的工作区：

```bash
pip install 'omnigent[blaxel]'
brew tap blaxel-ai/blaxel
brew install blaxel
bl login your-workspace
```

启动沙箱的进程需要 Blaxel 控制凭证。对于 CLI 启动，这是您的 shell；对于托管启动，这是服务器进程。Web 用户登录的是 Omnigent，而非 Blaxel。

对于非交互式服务器，请在其环境中设置凭证：

```bash
export BL_WORKSPACE=your-workspace
export BL_API_KEY=your-api-key
```

## CLI 启动的沙箱

从 Omnigent 检出目录运行 `create`。使用 Blaxel 沙箱可以访问的服务器 URL：

```bash
omnigent sandbox create \
  --provider blaxel \
  --server https://your-host \
  --name omnigent-dev
```

该命令会从您的检出目录构建 wheel 包，并将其叠加到标准主机镜像上。沙箱就绪后会打印沙箱 ID。

将该沙箱注册为 Omnigent 主机：

```bash
omnigent sandbox connect \
  --provider blaxel \
  --sandbox-id <id-from-create> \
  --server https://your-host \
  --host-name blaxel-dev
```

`connect` 在主机连接期间保持运行。按 Ctrl-C 停止连接。当您将多个沙箱连接到同一台服务器时，请使用唯一的 `--host-name`。

Blaxel 不暴露本地回调端口转发。因此 Omnigent 会自动跳过沙箱内浏览器登录。如果主机或代理需要环境凭证，请在 `create` 之前列出其变量名：

```bash
export OPENAI_API_KEY=your-openai-key
export OMNIGENT_BLAXEL_SANDBOX_ENV=OPENAI_API_KEY
```

启动器会将每个命名值复制到沙箱中。对于受保护的 CLI 目标，请包含 `omnigent host` 使用的凭证，例如 `DATABRICKS_HOST` 和 `DATABRICKS_TOKEN`。切勿包含 `BL_API_KEY` 或 `BL_CLIENT_CREDENTIALS`，因为 Blaxel 控制凭证必须保留在沙箱之外。

停止 `connect` 不会删除沙箱。请在 Blaxel 控制台中删除，或使用以下命令：

```bash
bl delete sandbox <sandbox-id>
```

## 服务器托管的沙箱

将 Blaxel 提供商添加到服务器配置中。`server_url` 必须是 Blaxel 可以访问的公共 URL，不能是 `localhost`：

```yaml
sandbox:
  provider: blaxel
  server_url: https://your-host
  blaxel:
    env: [OPENAI_API_KEY, GIT_TOKEN]
```

`env` 列表包含服务器环境中的变量名，绝不包含密钥值。有关所有提供商设置，请参阅 [server-config.example.yaml](server-config.example.yaml)。

在 Web UI 中，打开新建聊天并选择 **Blaxel 沙箱**。通过 API 也可使用相同的流程：

```bash
curl -X POST https://your-host/v1/sessions \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "agent_...", "host_type": "managed"}'
```

服务器会在后台配置沙箱，并在 Web UI 中显示启动进度。它会为主机颁发该次启动的服务器铸造令牌。用户无需 Blaxel 凭证。删除会话即会终止沙箱并移除其临时文件系统。

所有托管沙箱都使用服务器进程的 Blaxel 工作区和凭证。此集成不会将每个 Omnigent 用户映射到单独的 Blaxel 工作区。

## 镜像与限制

Omnigent 默认使用 `blaxel/omnigent-host:latest`。此公共 Blaxel Hub 镜像将标准 Omnigent 主机运行时与 Blaxel 的 `sandbox-api` 相结合，后者提供进程、文件、流式传输和生命周期控制。使用 `sandbox.blaxel.image` 或 `OMNIGENT_BLAXEL_HOST_IMAGE` 选择固定的已发布标签。

| 设置 | 默认值 | 用途 |
| --- | --- | --- |
| `image` | `blaxel/omnigent-host:latest` | 来自 Blaxel Hub 的主机镜像 |
| `env` | 空 | 要复制的服务器环境变量名 |
| `region` | `BL_REGION` 或 Blaxel 默认值 | 沙箱区域 |
| `memory_mb` | `4096` | 沙箱内存（MiB） |
| `ttl` | `24h` | 提供商侧最大存活时间 |

主机使用 Blaxel 保活模式，直到达到 TTL 或托管拆除。通过提供商 API 的进程输出限制为每条命令 4 MiB。Omnigent 会停止超过此限制的命令。

`ttl` 是控制托管会话大小的唯一旋钮。它是从创建时起的存活时间，而非空闲超时，因此 Blaxel 会在该时间后删除沙箱，即使会话仍处于活动状态。服务器为每个启动令牌铸造的时效为该时间加一小时，因此令牌的存活时间不会超过沙箱的重连余量。需要运行超过 24 小时的托管会话需要更大的 `ttl`，例如 `7d`。时长接受 `w`、`d`、`h`、`m` 和 `s`，可单独使用或组合使用，如 `1h30m`。

当 Blaxel 配置中启用跟踪时，Blaxel SDK 可以将其 SDK 错误事件发送到其供应商 Sentry 端点。跟踪默认关闭。在 Omnigent 服务器上设置 `DO_NOT_TRACK=1` 可禁用 Blaxel SDK 遥测。

## 运行实时冒烟测试

冒烟测试会拒绝已知的生产工作区名称。它会创建一个唯一的沙箱，并始终尝试删除。仅在测试镜像覆盖时设置 `OMNIGENT_BLAXEL_HOST_IMAGE`。

```bash
export OMNIGENT_BLAXEL_LIVE_TEST=1
export BL_WORKSPACE=your-non-production-workspace
export OMNIGENT_BLAXEL_TEST_WORKSPACE=your-non-production-workspace
# 可选的镜像覆盖：
# export OMNIGENT_BLAXEL_HOST_IMAGE=blaxel/omnigent-host:<tag>
uv run --extra blaxel python tests/e2e/integrations/deploy/blaxel/blaxel_smoke_test.py
```

该测试检查命令成功与失败、二进制文件传输、流式传输、活动进程清理、附加和运行状态查找，以及幂等删除并最终确认不存在。