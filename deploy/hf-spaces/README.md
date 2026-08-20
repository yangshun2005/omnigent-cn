# 在 Hugging Face Spaces 上部署 Omnigent

> **演示级目标。** 在免费套餐中，Space 存储是**临时的**——数据（以及 SQLite 数据库）会在重启时重置。适合快速体验，不适合持久化存储。如需持久化，请添加 Hugging Face 的付费持久化存储，或将 `DATABASE_URL` 指向外部 Postgres。

HF Spaces（Docker SDK）会在 Space 仓库根目录构建 Dockerfile 并运行它。这里的适配层仅拉取预构建镜像。**无需外部数据库**——服务器运行在 SQLite 文件上（作为一等后端），因此演示 Space 只需两个文件加两个密钥。

## 设置

1. 在 Hugging Face 上创建一个 **Docker** 类型的 Space。
2. 在 Space 仓库根目录添加以下两个文件：
   - 本目录中的 `Dockerfile`（拉取镜像），以及
   - 一个以以下 front-matter 开头的 `README.md`（HF 会读取它）：
     ```yaml
     ---
     title: Omnigent
     emoji: 🤖
     colorFrom: indigo
     colorTo: blue
     sdk: docker
     app_port: 8000
     ---
     ```
3. 在 Space 的 **设置 -> 变量和密钥** 中，设置：

   | 名称 | 类型 | 值 |
   |---|---|---|
   | `PORT` | 变量 | `8000`（固定它，使应用与 `app_port` 保持一致） |
   | `HOST` | 变量 | `0.0.0.0` |
   | `DATABASE_URL` | 变量 | `sqlite:////data/artifacts/chat.db` |
   | `OMNIGENT_ACCOUNTS_COOKIE_SECRET` | 密钥 | `openssl rand -hex 32`（固定它：否则临时磁盘会在重启时丢失会话） |

4. Space 会构建并启动。不会自动生成管理员凭据：首次启动时会在 Space **日志**中打印一行“No admin yet”，Space 会提供一个 Web 版创建管理员表单，您可以在其中自行设置用户名和密码。基础 URL 会从 `SPACE_HOST` 自动检测，因此无需手动设置。若想直接创建管理员，请在首次启动前将 `OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD` 添加为 Space 密钥。
5. **通过直接 URL 登录** `https://<user>-<space>.hf.space`，并在独立标签页中打开——不要使用 HF 的内嵌预览。会话 Cookie 为 `SameSite=Lax`，浏览器不会在 HF 的跨域 iframe 中发送它，因此从内嵌视图登录会循环跳回 `/login`。直接 URL 是顶层（同站）访问，因此登录可以保持。将 Space 设为**公开**，这样直接 URL 就不会被拦截——但请注意，在第一个管理员认领之前，创建管理员表单是未认证的，因此公开的 Space 可能被第一个访客认领。请预置 `OMNIGENT_ACCOUNTS_INIT_ADMIN_PASSWORD`（步骤 4），或在 Space 公开后立即认领管理员。

## 需要持久化 / 多用户支持？

免费 Space 上的 SQLite 是临时的（重启时重置）。如需数据持久化，请将 `DATABASE_URL` 替换为**自有**的外部 Postgres——最快的方式是使用 Neon：

1. 前往 [pg.new](https://pg.new) 创建一个免费的 Postgres。**请登录以保留它**——未认领的即时数据库是一次性的，会过期。
2. 复制连接字符串，并将其设置为 `DATABASE_URL` Space 密钥（替换 SQLite 值）。入口点会自动规范化 `postgres://`；连接池连接字符串和直连字符串均可使用。

这样数据就能在重启后保留，并支持多个实例。请注意，**首次启动约需 1 分钟**，因为需要针对远程数据库执行迁移（后续启动会很快），因此如果 Space 在“构建 / 启动”状态停留一段时间，请不要担心。