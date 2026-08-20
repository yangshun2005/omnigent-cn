# 在 Render 上部署 Omnigent

一键将 Omnigent 部署到 Render。Render 会配置应用和托管的 Postgres 数据库，分配一个 `*.onrender.com` 上的 HTTPS URL，并自动处理 SSL。无需本地工具。

[![部署到 Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/omnigent-ai/omnigent)

> **注意：** 该按钮指向公共仓库 `github.com/omnigent-ai/omnigent`。
> 只有当该仓库 **和** `ghcr.io/omnigent-ai/omnigent-server` 包都公开后，它才会生效；在此之前，只有你先在控制台中将 Render 连接到（私有）仓库，它才能工作。

## 预置内容

仓库根目录下的 `render.yaml` 蓝图定义了：

- **omnigent**（Starter Web 服务）— 拉取预构建镜像 `ghcr.io/omnigent-ai/omnigent-server:latest`（CI 构建；包含 Web UI 包），在 `https://omnigent-<hash>.onrender.com` 上提供服务。当 GHCR 包为私有状态时，添加一个 Render 镜像仓库凭据并从 `render.yaml`（`image.creds`）中引用它；一旦公开，拉取即为匿名操作。
- **omnigent-db**（`basic-256mb` 托管 Postgres）— `DATABASE_URL` 会自动注入到服务中
- **artifact-data**（10 GB 持久化磁盘）— 挂载到 `/data`，以便服务器配置、自动生成的 Cookie 密钥和代理产物在重新部署后仍然保留。产物存放在 `/data/artifacts` 下。（账户行和密码哈希存放在托管的 Postgres 中，而非磁盘上。）

## 快速开始（内置账户 — 默认）

蓝图默认使用内置的 `accounts` 认证提供方：开箱即用支持多用户，无需外部 IdP，**无需填写任何环境变量** — 服务器会自动生成自己的 Cookie 密钥，并从 Render 自动检测其公共 URL。

1. 点击上面的“部署到 Render”按钮 → **应用**。等待约 3–5 分钟完成镜像拉取和健康检查。
2. **创建第一个管理员。** 不会自动生成任何凭据。打开你的 `https://<service>.onrender.com` URL — 新实例会显示一个创建管理员表单，你可以在此设置自己的用户名和密码。（首次启动的**日志**中也会打印一行“尚无管理员”的信息，包含该 URL。）
3. 使用你刚创建的管理员账户登录，并在 Web UI 的**成员**中邀请团队成员。

> 要直接创建管理员而不是通过 Web 表单认领（例如无头部署），请在首次启动前在控制台中添加 `OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD`。

> **公共部署的安全说明：** 当不存在任何带密码的账户时，`POST /auth/setup` 是未认证的，因此在你到达创建管理员表单之前暴露的实例可能会被第一个访问者认领。请预先设置 `OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD`，或在部署上线后立即完成设置。

## 改用你自己的 IdP（OIDC）

希望将登录委托给 GitHub / Google / Okta 而不是内置账户？在初始部署后切换提供方即可。HTTPS 由 Render 自动提供。

### GitHub OAuth（注册最简单）

1. 前往 `github.com/settings/developers` → **新建 OAuth 应用**。
   - 主页 URL：`https://omnigent-<hash>.onrender.com`
   - 授权回调 URL：`https://omnigent-<hash>.onrender.com/auth/callback`
   - 点击 **注册应用**，然后点击 **生成新的客户端密钥**。

2. 在 Render 控制台中，打开 **omnigent** 服务 → **环境**，添加 / 更新以下变量：

   | 变量 | 值 |
   |---|---|
   | `OMNIGENT_AUTH_PROVIDER` | `oidc` |
   | `OMNIGENT_OIDC_ISSUER` | `https://github.com` |
   | `OMNIGENT_OIDC_CLIENT_ID` | 你的 GitHub OAuth 客户端 ID |
   | `OMNIGENT_OIDC_CLIENT_SECRET` | 你的 GitHub OAuth 客户端密钥 |
   | `OMNIGENT_OIDC_REDIRECT_URI` | `https://omnigent-<hash>.onrender.com/auth/callback` |

   同时添加 `OMNIGENT_OIDC_COOKIE_SECRET` = 一个 64 位十六进制字符值，来自 `openssl rand -hex 32` — OIDC 模式要求该值并将其验证为十六进制。

3. 点击 **保存更改**。Render 会自动重新部署。访问该 URL — 你将被重定向到 GitHub 登录。

### Google Workspace

| 变量 | 值 |
|---|---|
| `OMNIGENT_AUTH_PROVIDER` | `oidc` |
| `OMNIGENT_OIDC_ISSUER` | `https://accounts.google.com` |
| `OMNIGENT_OIDC_CLIENT_ID` | `…apps.googleusercontent.com` |
| `OMNIGENT_OIDC_CLIENT_SECRET` | 你的客户端密钥 |
| `OMNIGENT_OIDC_REDIRECT_URI` | `https://omnigent-<hash>.onrender.com/auth/callback` |
| `OMNIGENT_OIDC_ALLOWED_DOMAINS` | `example.com`（关键 — 见下方说明） |

> **重要：** 如果没有 `OMNIGENT_OIDC_ALLOWED_DOMAINS`，当 OAuth 同意屏幕为“外部”时，任何 Google 账户都可以登录。请始终限制为你的域名。

### 通用 OIDC（Okta、Auth0、Keycloak、Entra ID）

将 `OMNIGENT_OIDC_ISSUER` 设置为你的 IdP 的基础 URL（即发布 `/.well-known/openid-configuration` 的地址）。其余变量与上述相同。

## 自定义域名

在 Render 控制台中，打开 **omnigent** 服务 → **设置** → **自定义域名** → **添加自定义域名**。将你的 DNS CNAME 指向 Render 分配的地址。Render 会自动配置 Let's Encrypt 证书。

在 DNS 传播后，更新 `OMNIGENT_OIDC_REDIRECT_URI` 以使用自定义域名。

## 升级

当新提交到达连接的分支时（如果启用了自动部署），Render 会自动重新部署；也可以手动操作：

1. 在 Render 控制台中，打开 **omnigent** 服务。
2. 点击 **手动部署** → **部署最新提交**。

## 费用

Render：Starter Web 服务约 $7/月 + `basic-256mb` 托管 Postgres 约 $6/月。轻负载实例总计约 $13/月。如需更多存储空间，可升级 Postgres 套餐（`basic-1gb` 等）。

> **注意：** Web 服务需要付费（Starter+）实例，因为需要持久化产物磁盘，且 Render 的免费 Postgres 套餐会过期 — 因此付费数据库层级（`basic-256mb`）是这里的持久化默认选项。

> **内存：** Starter Web 服务（512 MB）可容纳服务器约 512 MB–1 GB 的工作集。不要低于此配置。

## 更省钱：磁盘上的 SQLite（精简层级）

对于单实例部署，你可以完全跳过托管的 Postgres，直接在**持久化磁盘上运行 SQLite** — 它可以跨重新部署保留数据（磁盘是持久的），并节省约 $6/月的数据库费用。SQLite 是一流的后端；代价是仅支持单实例（无法水平扩展）且没有托管备份，因此生产环境 / 多实例场景请继续使用 Postgres。

要使用它，从 `render.yaml` 中删除 `databases:` 块，并将 `DATABASE_URL` 环境变量替换为磁盘上的路径：

```yaml
      - key: DATABASE_URL
        value: sqlite:////data/artifacts/chat.db
```

> **或者使用外部 Neon Postgres。** 你可以将 `DATABASE_URL` 指向 Neon 数据库（[pg.new](https://pg.new)）而不是托管的 Render 数据库 — 例如使用 Neon 的免费*持久化*层级而不是 Render 的付费数据库。权衡：你会失去集成的自动预置（需要单独注册 + 连接字符串），并增加一些跨提供商的延迟，因此托管的 Render Postgres 仍然是更简单的默认选择。