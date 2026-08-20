# 在 Railway 上部署 Omnigent

将 Omnigent 部署到 Railway。Railway 会拉取预构建镜像，将其与托管的 Postgres 一起运行，并通过 HTTPS 在 `*.up.railway.app` 上提供服务。

> **Railway 目前还不是真正的一键部署。** 与 Render 的 `render.yaml`（完全声明式——Postgres、端口和环境变量均自动配置）不同，仅使用 `railway.toml` 需要手动配置多项内容（步骤如下）。真正的一键体验需要**已发布的 Railway 模板**，该模板需预先配置好 Postgres 引用、`HOST` 和目标端口——此功能已作为后续任务跟踪。在此之前，请使用此处的手动步骤。（目前 Render 是更顺畅的路径。）

<!-- TODO(oss-release): 发布 Railway 模板（预先配置 Postgres + HOST + 端口）并添加按钮：
     [![在 Railway 上部署](https://railway.com/button.svg)](https://railway.com/deploy/<template-id>) -->

## 预置内容

- **omnigent** — 通过 `deploy/docker/Dockerfile.prebuilt` 拉取 `ghcr.io/omnigent-ai/omnigent-server` 的 Web 服务，在 `https://<project>.up.railway.app` 上提供服务。
- **Postgres** — 由 Railway 管理的 PostgreSQL 插件，需添加到项目中。Railway 会将其 `DATABASE_URL` 作为对数据库实例变量的引用链接到应用中（基本自动完成），但该值在首次部署时可能滞后——请参阅步骤 2。

制品存储默认使用容器的本地文件系统（重新部署时会丢失）。如需持久化，请添加挂载到 `/data/artifacts` 的 Railway Volume。

> **可选：外部 Neon Postgres。** 除了 Railway 插件，您也可以将 `DATABASE_URL` 指向 Neon 数据库（[pg.new](https://pg.new)）——例如利用 Neon 的无服务器缩容至零或分支功能。权衡：您将失去集成式预置（需要单独注册并获取连接字符串），并增加一些跨提供商延迟，因此 Railway 插件仍是更简单的默认选择。

## 设置（内置账户——默认方式）

默认使用 `accounts` 认证提供方：多用户，无需外部 IdP。以下步骤已经过端到端验证：

1. **从仓库部署** — 新建项目 → 从 GitHub 仓库部署 → 选择本仓库。Railway 会读取 `railway.toml` 并拉取镜像。**添加 Postgres 插件**到项目中。
2. **数据库** — Railway 会将 Postgres 的 `DATABASE_URL` 作为对数据库实例变量的引用链接到应用中（添加插件时基本自动完成）。如果首次部署报错 `DATABASE_URL is required`，说明引用值尚未传播完成——**重新部署**即可解决。（确认方法：应用服务应有一个引用 Postgres 服务的 `DATABASE_URL` 变量，例如 `${{Postgres.DATABASE_URL}}`。）
3. **创建第一个管理员。** 系统不会自动生成凭据。首次启动的**部署日志**会打印一行“No admin yet”信息，指向您的 `*.up.railway.app` URL（仅打印一次；幂等——后续启动不会重复打印）。打开该 URL，使用 Web 端的 Create-admin 表单自行设置用户名和密码。
4. 使用刚创建的管理员登录，从 **Members** 邀请团队成员。

> **`HOST` 会自动处理。** Railway 会注入 `HOST=[::]`，该值无法用于 socket 绑定，且 Railway 的 IPv4 边缘无法访问；入口点会检测到 Railway 环境并将其强制转换为 `0.0.0.0`，因此无需手动设置 `HOST` 变量。如果生成的域名返回“Application failed to respond”，说明 Railway 的端口自动检测选择了错误的端口——请打开 Settings → Networking，将域名的目标端口设置为 Railway 注入的 `PORT`（启动日志中显示为 `Uvicorn running on …:<port>`）。

> Cookie 密钥会自动生成，`OMNIGENT_ACCOUNTS_BASE_URL` 会自动从 `RAILWAY_PUBLIC_DOMAIN` 检测，因此无需手动设置。如需固定已知的管理员密码，请在首次启动前设置 `OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD`。

> **公共部署的安全提示：** 在存在带密码的账户之前，`POST /auth/setup` 是未认证的，因此在您到达 Create-admin 表单之前暴露的实例可能被第一个访问者占用。请预先设置 `OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD`，或在部署上线后立即完成设置。

## 发布功能

在 Omnigent 服务的 **Variables** 选项卡中，将 `OMNIGENT_FEATURES` 设置为逗号分隔的已启用功能集，例如 `usage_page`。Railway 会自动重新部署服务。从值中移除该键即可回滚，然后重新加载 Web 应用。有关已知键，请参阅 [`designs/FEATURE_FLAGS.md`](../../designs/FEATURE_FLAGS.md)。

## 改用您自己的 IdP（OIDC）

更喜欢使用 GitHub / Google / Okta 登录而不是内置账户？在服务 Variables 中切换提供方。OIDC 需要 HTTPS——Railway 会在 `*.up.railway.app` 上自动提供。如果您设置了自定义域名，请先将其指向您的项目，再完成以下步骤。

### GitHub OAuth（注册最简单）

1. 前往 `github.com/settings/developers` → **New OAuth App**。
   - Homepage URL：`https://<project>.up.railway.app`
   - Authorization callback URL：`https://<project>.up.railway.app/auth/callback`
   - 点击 **Register application**，然后点击 **Generate a new client secret**。

2. 在您的 Railway 项目中，打开 **omnigent** 服务 → **Variables** 并添加：

   | 变量 | 值 |
   |---|---|
   | `OMNIGENT_AUTH_PROVIDER` | `oidc` |
   | `OMNIGENT_OIDC_ISSUER` | `https://github.com` |
   | `OMNIGENT_OIDC_CLIENT_ID` | 您的 GitHub OAuth 客户端 ID |
   | `OMNIGENT_OIDC_CLIENT_SECRET` | 您的 GitHub OAuth 客户端密钥 |
   | `OMNIGENT_OIDC_REDIRECT_URI` | `https://<project>.up.railway.app/auth/callback` |
   | `OMNIGENT_OIDC_COOKIE_SECRET` | `openssl rand -hex 32` 的输出 |

3. Railway 会自动重新部署。访问该 URL——您将被重定向到 GitHub 登录。

### Google Workspace

| 变量 | 值 |
|---|---|
| `OMNIGENT_AUTH_PROVIDER` | `oidc` |
| `OMNIGENT_OIDC_ISSUER` | `https://accounts.google.com` |
| `OMNIGENT_OIDC_CLIENT_ID` | `…apps.googleusercontent.com` |
| `OMNIGENT_OIDC_CLIENT_SECRET` | 您的客户端密钥 |
| `OMNIGENT_OIDC_REDIRECT_URI` | `https://<project>.up.railway.app/auth/callback` |
| `OMNIGENT_OIDC_COOKIE_SECRET` | `openssl rand -hex 32` 的输出 |
| `OMNIGENT_OIDC_ALLOWED_DOMAINS` | `example.com`（关键——请参阅下方说明） |

> **重要提示：** 如果没有 `OMNIGENT_OIDC_ALLOWED_DOMAINS`，当 OAuth 同意屏幕为“External”时，任何 Google 账户都可以登录。请务必限制为您自己的域名。

### 通用 OIDC（Okta、Auth0、Keycloak、Entra ID）

将 `OMNIGENT_OIDC_ISSUER` 设置为您的 IdP 的基础 URL（即发布 `/.well-known/openid-configuration` 的地址）。其余变量与上述相同。

## 自定义域名

在您的 Railway 项目中，打开 **Settings** → **Domains** → **Add domain**。将您的 DNS A/AAAA 记录指向 Railway 分配的地址。Railway 会自动配置 Let's Encrypt 证书。

DNS 传播完成后，更新 `OMNIGENT_OIDC_REDIRECT_URI` 以使用自定义域名。

## 升级

当新镜像标签推送到 GHCR 时（如果您已配置 webhook），Railway 会自动重新部署，也可以手动触发：

1. 在 Railway 控制台中，打开 **omnigent** 服务。
2. 点击 **Deploy** → **Latest** 拉取最新的 `:latest` 镜像。

## 费用

Railway Hobby 计划：约 $5/月基础费用 + 按分钟计算的 CPU/内存使用费。轻负载的 Omnigent 实例（少量并发用户）通常每月总计低于 $10–15，包括 Postgres 插件。

## 发布模板

仓库公开后由仓库所有者完成的一次性设置：

1. 前往 `railway.com/new/template` 并点击 **Create template**。
2. 指向 `github.com/omnigent-ai/omnigent`。
3. 选择 **Postgres** 插件。
4. 为可选的 OIDC 字段预填默认环境变量并添加描述。
5. 点击 **Publish**。复制生成的部署 URL，并更新本文件顶部及 `deploy/README.md` 中的徽章。