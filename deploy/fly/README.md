# 在 Fly.io 上部署 Omnigent

将 Omnigent 部署到 Fly.io。Fly 拉取预构建镜像，将其运行在持久化卷旁边，并通过 HTTPS 在 `*.fly.dev` 上提供服务。

> **Fly 以 CLI 为主。** 没有像 Render 那样可嵌入的一键按钮；你需要通过 `fly deploy` 进行部署（或者，额外调整一下配置，也可以使用 Fly 的 Web UI Launch——见下文）。两种方式均已验证。

## 预置内容

- **omnigent** — 一台拉取 `ghcr.io/omnigent-ai/omnigent-server` 的机器，在 `https://<app>.fly.dev` 上提供服务。
- **artifact_data** — 一个挂载在 `/data/artifacts` 的持久化卷，用于存储工件存储库、生成的 cookie 密钥以及（默认情况下）SQLite 数据库。

默认的 `fly.toml` 使用**卷上的 SQLite**——无需单独的数据库应用。这在重启后依然持久，并且对于单实例来说足够。对于多实例，请将 `DATABASE_URL` 指向 Postgres URL（见下文）。

## 部署（CLI——主要路径）

内置的 `accounts` 认证（多用户，无需外部 IdP）是默认配置。

```bash
# 从仓库根目录执行
fly apps create <your-app>                                  # 全局唯一名称
fly volumes create artifact_data --size 1 --region iad -a <your-app>   # 与 fly.toml 中的区域保持一致
fly deploy -c deploy/fly/fly.toml -a <your-app>
```

然后：

1. **内存** — `fly.toml` 固定使用 **1 GB** 的机器（`[[vm]] memory = "1gb"`）。服务器空闲时 RSS 约为 275 MB，因此 Fly 默认的 256 MB 会导致 OOM 循环。请保持 1 GB（如果你修改过，可以运行 `fly scale memory 1024 -a <your-app>` 恢复）。
2. **创建第一个管理员。** 不会自动生成任何凭据。首次启动时会打印一行“No admin yet”提示，指向你的 `*.fly.dev` URL：
   ```bash
   fly logs -a <your-app>
   ```
   打开 `https://<your-app>.fly.dev`，使用网页版创建管理员表单来设置你自己的用户名和密码。对于无头部署，可以在首次启动前预先设置 `OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD`（使用 `fly secrets set …`），这样会直接创建管理员。
3. 使用你刚创建的管理员账号登录。Cookie 密钥和基础 URL（`FLY_APP_NAME` -> `<app>.fly.dev`）会自动处理。

> **公开部署的安全提示：** 在存在任何带密码的账户之前，`POST /auth/setup` 是未认证的，因此如果你在到达创建管理员表单之前就暴露了实例，第一个访问者可能会抢占该实例。请预先设置 `OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD`，或者在部署上线后立即完成设置。

## 部署（Fly Web UI Launch）

Fly 的 Web Launch 会*构建*镜像并将其推送到 Fly 自己的镜像仓库——它没有“部署外部镜像”的模式，因此默认的 `[build] image = ...` 在那里会返回 404。要使用 Web UI，请将 `fly.toml` 切换为构建一行 shim：

```toml
[build]
  dockerfile = "deploy/docker/Dockerfile.prebuilt"
```

该 shim 的内容是 `FROM ghcr.io/omnigent-ai/omnigent-server`，没有添加任何内容，因此 Fly 会**拉取预构建镜像并重新打标签**——无需重新构建源码。Launch 仍然不会自动创建 `artifact_data` 卷或提升内存，因此请在 Launch 完成后手动创建卷（见上文）并确认内存为 1 GB。

## 使用 Postgres 替代 SQLite

对于多实例或托管备份，请使用 Postgres 替代卷上的 SQLite。有两种选择：

- **Fly Postgres：**
  ```bash
  fly postgres create
  fly postgres attach <pg-app-name> -a <your-app>    # 将 DATABASE_URL 设置为 secret
  ```
- **Neon（Serverless Postgres）：** 在 [pg.new](https://pg.new) 创建一个（登录以保留），然后执行 `fly secrets set DATABASE_URL='postgres://...' -a <your-app>`。

无论哪种方式，请从 `[env]` 中移除 `DATABASE_URL = "sqlite:..."` 这一行，以便使用附加/secret 的值。入口点会自动规范化 `postgres://` URL。

> **为远程数据库增加健康检查宽限期。** 首次启动时如果连接外部 Postgres（如 Neon），需要通过网络运行迁移，大约需要 1 分钟；而卷上 SQLite 的默认配置几乎是即时的。如果你切换到远程数据库，请提高 `[[http_service.checks]]` 块中的 `grace_period`（从 20 秒提高到约 90 秒），这样 Fly 就不会在首次部署的迁移过程中杀掉机器。

## 使用你自己的 IdP（OIDC）

使用 `fly secrets set` 切换提供商（OIDC 需要 HTTPS，Fly 在 `*.fly.dev` 上提供）：

```bash
fly secrets set \
  OMNIGENT_AUTH_PROVIDER=oidc \
  OMNIGENT_OIDC_ISSUER=https://github.com \
  OMNIGENT_OIDC_CLIENT_ID=<client-id> \
  OMNIGENT_OIDC_CLIENT_SECRET=<client-secret> \
  OMNIGENT_OIDC_REDIRECT_URI=https://<your-app>.fly.dev/auth/callback \
  OMNIGENT_OIDC_COOKIE_SECRET=$(openssl rand -hex 32) \
  -a <your-app>
```

对于 Google Workspace，还需要设置 `OMNIGENT_OIDC_ALLOWED_DOMAINS` 来限制登录到你的域名。

## 费用

一台 `shared-cpu-1x` 1 GB 机器加上一个 1 GB 卷，对于轻负载实例来说每月只需几美元。只有当你不再使用 SQLite 时才需要额外添加 Postgres 应用。