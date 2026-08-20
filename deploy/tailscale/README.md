# 在 Tailscale 上运行 Omnigent

[Tailscale](https://tailscale.com) 为网络中的每台设备提供一个稳定的私有主机名（`<machine>.ts.net`），并通过 WireGuard 以点对点方式连接它们——无需端口转发，无需防火墙规则。这使得你可以轻松地从手机、平板或你拥有的任何其他设备访问运行在笔记本电脑上的服务器。

> [!NOTE]
> 这不是云部署。Tailscale 是一个网络层，而非托管服务——你仍需自行运行服务器（笔记本电脑、VPS、家庭服务器）。
> 如果你希望服务器在笔记本电脑合盖后仍保持运行，请部署到云平台（参见 [../README.md](../README.md)），并仅将 Tailscale 用于私有访问。

## 前提条件

- 在服务器机器和每台客户端设备上安装 Tailscale。
  所有设备均登录到同一个 Tailscale 账户。
- Omnigent 服务器在本地运行（例如 `omnigent server` 或
  在 `deploy/docker/` 目录下执行 `docker compose up -d`）。

## 仅限 Tailnet 访问（手机 / 平板 / 远程笔记本电脑）

通过 HTTPS 将本地服务器暴露给你的 tailnet 上的所有设备：

```bash
tailscale serve https / http://localhost:8000
```

Tailscale 会为 `https://<machine>.ts.net` 签发 TLS 证书，并将流量代理到 `localhost:8000`。互联网上的其他设备无法访问它。

在启动服务器之前，先设置两个环境变量：

```dotenv
# 信任 Tailscale 来源，以便接受来自手机/平板浏览器的
# WebSocket 握手和 multipart 上传。
OMNIGENT_WS_ALLOWED_ORIGINS=https://<machine>.ts.net

# 公共基础 URL——用于构建正确的 __Host- cookie 前缀
# 以及任何邀请 / 魔法链接 URL。
OMNIGENT_ACCOUNTS_BASE_URL=https://<machine>.ts.net
```

如果未设置 `OMNIGENT_WS_ALLOWED_ORIGINS`，浏览器在聊天和文件上传时会收到 WebSocket 关闭代码 `4403` 以及 HTTP 403 *"Forbidden: this endpoint requires a trusted Origin header"*（禁止访问：此端点需要受信任的 Origin 头）。如果未设置 `OMNIGENT_ACCOUNTS_BASE_URL`，会话 cookie 将不会使用 `__Host-` 前缀，且邀请链接会解析到错误的主机。

**使用 Docker Compose**（`deploy/docker/`），将以下两行添加到你的 `.env` 文件中：

```bash
# 如果尚未生成 .env，请先生成并编辑
cp deploy/docker/.env.example deploy/docker/.env

# 添加到 .env：
OMNIGENT_WS_ALLOWED_ORIGINS=https://<machine>.ts.net
OMNIGENT_ACCOUNTS_BASE_URL=https://<machine>.ts.net
```

然后重启：

```bash
docker compose up -d
```

在你的 tailnet 上的任何设备上打开 `https://<machine>.ts.net`。

## 云沙箱主机与 Tailscale Funnel

云沙箱提供商（Modal、Daytona、E2B 等）在*远程容器*内运行 Omnigent 主机进程。该主机会通过 WebSocket **向外**拨号到 `server_url` 以接收工作——因此它需要能够从沙箱提供商的云网络访问服务器，而不仅仅是从你的 tailnet。

位于普通 `tailscale serve` 后面的服务器只能从你的 tailnet 访问。**Tailscale Funnel** 解决了这个问题：它使特定端口可以从公共互联网访问，同时保持相同的 `<machine>.ts.net` 主机名。

```bash
tailscale funnel 8000
```

然后将沙箱配置指向公共 Tailscale URL：

```yaml
# config.yaml（或 Docker 中的 /data/config.yaml）
sandbox:
  provider: modal          # 或 daytona、e2b 等
  server_url: https://<machine>.ts.net
```

> [!IMPORTANT]
> Funnel 会使服务器可从公共互联网访问，因此在启用它之前请先开启认证：
>
> ```dotenv
> OMNIGENT_AUTH_ENABLED=1
> OMNIGENT_ACCOUNTS_BASE_URL=https://<machine>.ts.net
> ```
>
> 完整设置请参见 [认证](../README.md#auth)。

## 摘要

| 目标 | 命令 | 可从以下位置访问 |
|---|---|---|
| 从 tailnet 上的设备访问 | `tailscale serve https / http://localhost:8000` | 仅限 Tailnet |
| 云沙箱主机 + tailnet | `tailscale funnel 8000` | 公共互联网 + tailnet |

## 环境变量参考

| 变量 | 用途 |
|---|---|
| `OMNIGENT_WS_ALLOWED_ORIGINS` | 逗号分隔的来源允许列表。设置为 `https://<machine>.ts.net` 以信任 Tailscale 来源，用于 WebSocket 和 multipart 路由。 |
| `OMNIGENT_ACCOUNTS_BASE_URL` | 公共基础 URL。用于会话 cookie 安全（`__Host-` 前缀）以及邀请 / 魔法链接 URL。 |
| `OMNIGENT_AUTH_ENABLED` | 设置为 `1` 以要求登录。使用 Tailscale Funnel（公共互联网暴露）时建议启用。 |