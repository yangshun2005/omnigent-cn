# Omnigent — docker-compose 技术栈

在任何主机上将服务器作为自包含的 Docker 技术栈运行：无论是你的笔记本电脑、VPS、EC2 实例、家庭服务器，还是任何支持 `docker compose` 运行的环境。

技术栈组成：
- `postgres` — 持久化数据库，存储在 Docker 卷上
- `omnigent` — 服务器镜像（由 `../Dockerfile` 构建）

认证在进程内完成——服务器内置了 header 代理和原生 OIDC 两种模式（参见下文[多用户模式](#多用户模式-oidc)）。无需单独的认证代理容器。

## 快速开始（单用户）

```bash
cd deploy/docker
./bootstrap.sh                          # 生成 POSTGRES_PASSWORD 和 cookie 密钥到 .env
docker compose up -d
docker compose logs -f omnigent       # 启动完成后按 ctrl-c 退出
```

`bootstrap.sh` 是幂等的——重复运行不会覆盖已设置的密钥。如果你希望自行管理 `.env`，只需 `cp .env.example .env` 并手动编辑 `POSTGRES_PASSWORD`（如果启用 OIDC，还需要编辑 `OMNIGENT_OIDC_COOKIE_SECRET`）。

服务器运行在 http://localhost:8000。Web UI 会显示用于启动本地运行器的 CLI 命令。在你的笔记本电脑上执行：

```bash
omnigent run path/to/agent.yaml --server http://localhost:8000
```

重置所有内容（删除数据库和产物存储）：

```bash
docker compose down -v
```

## 发布功能

发布功能是部署级别的，默认关闭。通过 `.env` 中的逗号分隔变量 `OMNIGENT_FEATURES` 启用一个或多个功能，然后重新创建服务器容器：

```dotenv
OMNIGENT_FEATURES=usage_page
```

```bash
docker compose up -d
curl -s http://localhost:8000/v1/info | jq '.features'
```

已知的键及其生命周期记录在 [`designs/FEATURE_FLAGS.md`](../../designs/FEATURE_FLAGS.md) 中。未知的键会导致服务器启动失败，这样拼写错误就不会静默地产生错误的发布配置。要回滚，请移除该键（或清空变量），再次运行 `docker compose up -d`，然后重新加载 Web 应用。

## 多用户模式（账户——默认）

内置账户认证：无需注册 IdP，无需托管代理。这是默认模式——`docker compose up -d` 即可启动，无需额外环境变量配置。不会自动生成凭据。首次启动时，如果尚不存在管理员且未预置管理员，服务器不会创建任何内容，而是打印：

```
→ 尚无管理员。打开 <base_url> 创建第一个管理员账户（选择用户名和密码）。
```

然后打开 Web UI 的 **创建管理员** 表单（在无管理员时会显示），自行选择用户名和密码。

对于任何可通过公共域名访问的部署，还需设置外部 URL，以便打印的链接和邀请链接能正确解析：

```bash
# 添加到 .env（bootstrap.sh 已为你生成 cookie 密钥）：
OMNIGENT_ACCOUNTS_BASE_URL=https://omnigent.example.com

docker compose up -d
docker compose logs omnigent      # 显示包含你的 base URL 的 "尚无管理员" 行
```

创建管理员并登录后：

- 点击右上角的用户名 → **成员** → **邀请成员**。
- 与团队成员分享一次性 URL；他们在兑换时自行选择用户名和密码。
- 退出登录位于同一账户菜单中。

无法访问创建管理员表单的无头部署（CI、Cloud Run 等）？预置管理员密码，以便首次启动时直接创建管理员：

```bash
OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD=<你的强密码>
```

`OMNIGENT_ADMIN_CREDENTIALS_PATH`（在 `docker-compose.yaml` 中设置为 `/data/admin-credentials`）将持久化状态目录锚定在 `artifact-data` 卷上——它能在 `docker compose restart` 后保留，并会被 `docker compose down -v` 删除。

## 多用户模式（OIDC）

单用户模式信任所有能访问该端口的人，并对所有请求使用身份 `"local"`。对于共享部署，服务器具有原生 OIDC 支持——它自行处理完整的登录流程（`/auth/login`、`/auth/callback`、`/auth/logout`），使用签名会话 cookie。无需额外容器、无需 Caddy basic-auth 垫片、无需 oauth2-proxy。

### 操作指南：GitHub OAuth（最容易注册）

1. **注册 OAuth 应用。** 访问 https://github.com/settings/developers → New OAuth App。将回调地址设置为 `https://<你的主机>/auth/callback`（强烈建议使用 HTTPS；GitHub 允许 HTTP 用于测试，但会发出警告）。

2. **生成 cookie 密钥。** `./bootstrap.sh` 在快速开始路径中已执行此操作——`OMNIGENT_OIDC_COOKIE_SECRET` 已设置在你的 `.env` 中。如果跳过了此步骤，请运行 `openssl rand -hex 32` 并自行粘贴该值。

3. **编辑 `.env`：**
   ```bash
   OMNIGENT_AUTH_PROVIDER=oidc
   OMNIGENT_OIDC_ISSUER=https://github.com
   OMNIGENT_OIDC_CLIENT_ID=Iv1.abc123…
   OMNIGENT_OIDC_CLIENT_SECRET=…
   OMNIGENT_OIDC_REDIRECT_URI=https://omnigent.example.com/auth/callback
   # OMNIGENT_OIDC_COOKIE_SECRET 已由 bootstrap.sh 设置——无需修改。
   ```

4. **启动服务。**
   ```bash
   docker compose up -d
   ```

   如果任何必需的 OIDC 环境变量缺失，服务器会在启动时明确报错——如果无法启动，请检查 `docker compose logs omnigent`。

5. **访问 URL** → 你应被重定向到 GitHub 登录，然后返回 Web UI，并设置 `__Host-ap_session` cookie。

### 操作指南：Google Workspace（带域名白名单）

```bash
OMNIGENT_AUTH_PROVIDER=oidc
OMNIGENT_OIDC_ISSUER=https://accounts.google.com
OMNIGENT_OIDC_CLIENT_ID=…apps.googleusercontent.com
OMNIGENT_OIDC_CLIENT_SECRET=…
OMNIGENT_OIDC_REDIRECT_URI=https://omnigent.example.com/auth/callback
OMNIGENT_OIDC_COOKIE_SECRET=<64位十六进制字符>
OMNIGENT_OIDC_ALLOWED_DOMAINS=example.com,subsidiary.example.com
```

当 OAuth 同意屏幕为"外部"时，`ALLOWED_DOMAINS` 至关重要——没有它，地球上的任何 Google 账户都可以登录。

### 通用 OIDC（Okta、Auth0、Keycloak、Entra ID）

任何发布 `/.well-known/openid-configuration` 的 IdP 都可以使用。将 `OMNIGENT_OIDC_ISSUER` 设置为基础 URL；服务器会在启动时获取发现信息。

```bash
OMNIGENT_AUTH_PROVIDER=oidc
OMNIGENT_OIDC_ISSUER=https://your-tenant.okta.com
OMNIGENT_OIDC_CLIENT_ID=…
OMNIGENT_OIDC_CLIENT_SECRET=…
OMNIGENT_OIDC_REDIRECT_URI=https://omnigent.example.com/auth/callback
OMNIGENT_OIDC_COOKIE_SECRET=<64位十六进制字符>
```

### 回调 URL 的 HTTPS

大多数 IdP 要求非 localhost 重定向 URI 使用 HTTPS，且会话 cookie 使用 `__Host-` 前缀，浏览器只接受 HTTPS 下的该前缀。有三种选择：

1. **使用内置的 Caddy 叠加层**（最简单——任何有公共域名的 VPS / EC2 / 家庭服务器）：

   ```bash
   # 在 .env 中：
   OMNIGENT_DOMAIN=omnigent.example.com
   OMNIGENT_ACME_EMAIL=you@example.com      # 可选，用于 Let's Encrypt 通知

   # 将 DNS A/AAAA 记录指向主机，然后：
   docker compose -f docker-compose.yaml -f docker-compose.https.yaml up -d
   ```

   Caddy 会自动配置和续期 Let's Encrypt 证书；omnigent 容器不再直接暴露，仅发布 :80 和 :443 端口。需要 Docker Compose 2.24+ 以支持叠加层的 `!reset` 指令。参见 `Caddyfile` 了解（3 行的）配置。

2. **位于现有反向代理之后**——将代理指向 docker 网络上的 `omnigent:8000`（或从主机指向 `127.0.0.1:8000`）。示例：带 ACM 证书的 AWS ALB、Cloudflare "完全" SSL 模式、Fly.io / Cloud Run / Render 平台证书。

## Header 代理模式（用于现有 SSO 代理之后的部署）

如果你已有 oauth2-proxy、Databricks Apps、AWS ALB OIDC、Cloudflare Access、Tailscale Funnel 或任何其他注入身份 header 的代理，请设置 `OMNIGENT_AUTH_PROVIDER=header`。服务器将拒绝没有该 header 的请求。

```bash
OMNIGENT_AUTH_PROVIDER=header
```

默认读取的 header 是 `X-Forwarded-Email`。使用不同 header 名称的代理可通过设置 `OMNIGENT_AUTH_HEADER` 来指定——例如，Cloudflare Access 在 `Cf-Access-Authenticated-User-Email` 中提供已验证的电子邮件：

```bash
OMNIGENT_AUTH_PROVIDER=header
OMNIGENT_AUTH_HEADER=Cf-Access-Authenticated-User-Email
```

某些代理会为其注入的值添加命名空间。Google IAP 在 `X-Goog-Authenticated-User-Email` 中转发电子邮件，并带有 `accounts.google.com:` 前缀；设置 `OMNIGENT_AUTH_HEADER_STRIP_PREFIX` 可去除此前缀并恢复纯电子邮件地址：

```bash
OMNIGENT_AUTH_PROVIDER=header
OMNIGENT_AUTH_HEADER=X-Goog-Authenticated-User-Email
OMNIGENT_AUTH_HEADER_STRIP_PREFIX=accounts.google.com:
```

**安全说明：** 在此模式下，代理负责剥离客户端请求中传入的身份 header 副本——否则任何访问者都可以伪造身份。服务器信任到达它的任何值。

## 环境变量

| 变量 | 默认值 | 用途 |
|---|---|---|
| `POSTGRES_PASSWORD` | *必填* | 内置 Postgres 容器的数据库密码。 |
| `POSTGRES_USER` / `POSTGRES_DB` | `omnigent` | 数据库用户和数据库名称。 |
| `OMNIGENT_PORT` | `8000` | 服务器发布的主机端口。 |
| `OMNIGENT_AUTH_ENABLED` | `1`（compose 中） | 主认证开关。`1` → 账户模式（或如果设置了 `OMNIGENT_OIDC_ISSUER` 则为 oidc）；`0` → 单用户本地模式（每个请求都是共享的 `local` 用户——仅限本地开发，绝不可用于共享部署）。 |
| `OMNIGENT_AUTH_PROVIDER` | 未设置 | 显式指定模式的逃生舱口：`header` / `accounts` / `oidc`。覆盖 `AUTH_ENABLED` 的自动选择。 |
| `OMNIGENT_AUTH_HEADER` | `X-Forwarded-Email` | 仅 header 模式：受信任身份 header 的名称。为使用其他名称的代理设置，例如 `Cf-Access-Authenticated-User-Email`（Cloudflare Access）。 |
| `OMNIGENT_AUTH_HEADER_STRIP_PREFIX` | 未设置（不剥离） | 仅 header 模式：从身份 header 值中移除的前缀。为 Google IAP 的 `X-Goog-Authenticated-User-Email` 设置为 `accounts.google.com:`。 |
| `OMNIGENT_OIDC_*` | 未设置 | OIDC 配置——在 oidc 模式下必需（设置了 issuer，或 `AUTH_PROVIDER=oidc`）。参见 `.env.example`。 |
| `PYPI_INDEX_URL` | `https://pypi.org/simple` | 构建时的 PyPI 索引——仅在位于企业代理之后时覆盖。 |

`DATABASE_URL` 和 `ARTIFACT_DIR` 由 compose 计算并注入容器中。

## 主机镜像（`--target host`）

同一个 Dockerfile 发布第二个镜像：官方 Omnigent **主机**镜像，远程沙箱从中启动，因此它们能在几秒内启动，而无需在沙箱内进行依赖安装。它预装了完整的 omnigent 安装（所有三个包及依赖、`python` 和 `pip` 在 PATH 中）、`git`（工作区 / 工作树）、`tmux`（由原生 harness 生成的终端会话），以及编码 harness CLI——`claude`、`codex`、`pi` 和 `kiro-cli`，以及它们所需的运行时——因此 claude-sdk / claude-native / codex / pi / kiro-native 代理可以在沙箱中运行，无需在沙箱内安装。不包含任何仅服务器端的内容（无 SPA 包、无 psycopg、无 uvicorn 入口点）。

CI 将其与服务器镜像一起发布，使用相同的标签方案：

- `ghcr.io/omnigent-ai/omnigent-host:latest` — 跟踪 main HEAD（`omnigent sandbox create --provider modal` 的默认值）
- `ghcr.io/omnigent-ai/omnigent-host:sha-<短哈希>` — 每次提交的不可变固定版本
- `ghcr.io/omnigent-ai/omnigent-host:vX.Y.Z` — 发布标签

在仓库根目录本地构建：

```bash
docker build -t omnigent-host:latest --target host \
             -f deploy/docker/Dockerfile .
```

### 与 Modal 沙箱提供程序一起使用

`omnigent sandbox create --provider modal` 默认从 `ghcr.io/omnigent-ai/omnigent-host:latest` 启动沙箱。你本地检出中的 wheel 仍会在创建时构建并叠加到其上（`pip install --force-reinstall --no-deps`），因此沙箱运行的是你的确切代码——预构建镜像仅提供依赖树。如果检出中添加了全新的依赖，则需要手动在沙箱中安装该包，直到官方镜像重新构建并包含它。

两个环境变量用于调整拉取：

| 变量 | 用途 |
|---|---|
| `OMNIGENT_MODAL_HOST_IMAGE` | 覆盖镜像引用，例如组织内部副本（`ghcr.io/<你的组织>/omnigent-host:latest`）或 `:sha-<短哈希>` 固定版本。 |
| `OMNIGENT_MODAL_REGISTRY_SECRET` | 持有私有拉取注册表凭据的 [Modal 密钥](https://modal.com/secrets) 名称。使用键 `REGISTRY_USERNAME`（你的注册表用户名）和 `REGISTRY_PASSWORD`（对于 GHCR：具有 `read:packages` 权限的个人访问令牌）创建。未设置 = 匿名拉取。 |

### 与 Daytona 沙箱提供程序一起使用

相同的主机镜像支持 Daytona 管理的会话（服务器配置 `sandbox.provider: daytona`；Daytona 仅支持托管模式——没有 `omnigent sandbox create --provider daytona` CLI 流程）。Daytona 在首次使用时将注册表镜像摄取到内部快照中（从给定镜像首次启动需要几分钟；后续启动复用快照，只需几秒）。使用 `OMNIGENT_DAYTONA_HOST_IMAGE` 或服务器配置中的 `sandbox.daytona.image` 覆盖引用。参见 [`deploy/daytona/README.md`](../daytona/README.md) 了解完整的提供程序指南（凭据、免费层出口中继和安全注意事项）。

## 相关设计文档

- `designs/OIDC_AUTH.md` — 完整的原生 OIDC 设计
- `designs/SESSIONS_AUTH.md` — `AuthProvider` 契约 + 权限系统