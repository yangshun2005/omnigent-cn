# 部署 Omnigent

Omnigent 提供了多种部署服务器的方式，按目标平台分类。请选择与您的环境匹配的方式。

部署后您将获得一个稳定的 URL：会话可从任何设备访问，包括您的手机（Web UI 专为移动端设计），团队成员也可以加入。服务器是协调中心；您的代码和模型密钥保留在注册为主机的机器上（请参阅[执行模型](#执行模型)）。

## 一键部署

无需本地工具。选择一个平台，点击按钮，您的 Omnigent 服务器将在几分钟内通过 HTTPS 上线。

| 平台 | 按钮 | 文档 |
|---|---|---|
| **Render** | [![部署到 Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/omnigent-ai/omnigent) | [`render/README.md`](render/README.md) |
| **Railway** | *(按钮待定；见下文)* | [`railway/README.md`](railway/README.md) |

<!-- TODO(oss-release): 在仓库公开后，在 railway.com/new/template 发布 Railway 模板，
     然后将上面的 Railway 行替换为：
     [![部署到 Railway](https://railway.com/button.svg)](https://railway.com/deploy/<template-id>)
     步骤：railway.com/new/template → 指向公共仓库 → 添加 Postgres 插件
     → 发布 → 复制部署 URL → 更新此文件和 deploy/railway/README.md。 -->

两者都会自动配置托管的 Postgres 数据库，并默认使用内置的 `accounts` 认证提供程序，因此全新部署即可实现多用户，无需外部 IdP。首次启动会自动创建管理员（密码在服务日志中）；从 Web UI 邀请团队成员。更喜欢自己的 IdP？部署后可通过设置 `OMNIGENT_OIDC_*` 变量切换到 OIDC（认证保持启用；切换模式的是颁发者）；两种操作指南请参阅平台 README。

**另外三个平台** 也受支持，但需要更多设置（不是单个按钮）：**Fly.io**（`fly deploy`，或其 Web UI 启动）、**Hugging Face Spaces**（演示级 Docker Space）和 **Modal**（`modal deploy`，带持久化工件卷的常驻 Web 服务器）。请参阅下方菜单。Fly 和 HF Spaces 可在 **SQLite 精简版** 上运行，无需配置数据库（请参阅[数据库：Postgres 或 SQLite](#数据库postgres-或-sqlite)）；Modal 需要自带 Postgres。

---

```
deploy/
├── README.md          ←（本文件）菜单
│
├── render/            ← Render 一键部署
│   └── README.md
│
├── railway/           ← Railway 一键部署
│   └── README.md
│
├── fly/               ← Fly.io（CLI `fly deploy`，或 Web UI 启动）
│   ├── fly.toml
│   └── README.md
│
├── hf-spaces/         ← Hugging Face Spaces（演示级 Docker Space）
│   ├── Dockerfile
│   └── README.md
│
├── modal/             ← Modal（`modal deploy`，常驻，持久化卷）
│   ├── modal_app.py
│   └── README.md
│
├── cloudflare/        ← Cloudflare Containers + D1 + R2（无服务器，缩容到零）
│   ├── Dockerfile        服务器镜像 + D1 方言
│   ├── src/index.js      面向容器的 Worker
│   ├── wrangler.jsonc
│   └── README.md
│
├── trycloudflare/     ← Cloudflare 快速隧道（本地服务器的公共 URL）
│   └── README.md
│
├── tailscale/         ← Tailscale（通过 tailnet 从手机/平板/笔记本电脑
│   └── README.md         私有访问；Funnel 用于云沙箱回拨）
│
├── daytona/           ← Daytona 沙箱提供商指南 + Cloudflare
│   ├── wrangler.toml     Worker 出口中继（用于其免费套餐）；不是
│   ├── src/index.js     服务器部署目标。请参阅其 README.md。
│   └── README.md
│
├── blaxel/            ← Blaxel 沙箱提供商指南 + 托管主机配置；
│   └── README.md         不是服务器部署目标。
│
├── islo/              ← Islo 沙箱提供商指南（网关凭据
│   └── README.md         注入）；不是服务器部署目标。
│
├── e2b/               ← E2B 沙箱提供商指南（从预构建的
│   └── README.md         E2B 模板启动）；不是服务器部署目标。
│
├── openshell/         ← NVIDIA OpenShell 沙箱提供商指南（自托管
│   └── README.md         gRPC 网关，本地/隔离环境）；不是服务器部署目标。
│
├── databricks/        ← Databricks Apps（Lakebase + UC Volumes）
│   ├── databricks.yml     捆绑包声明式配置
│   ├── deploy.py          构建 + `bundle deploy`/`run` 编排器
│   ├── src/app.py         应用入口点（Lakebase + UC Volumes）
│   └── README.md
│
└── docker/            ← 通用 Docker 镜像 + compose 堆栈
    ├── Dockerfile         多阶段精简镜像（node web 构建 → python 构建器 → 运行时）
    ├── docker-compose.yaml   omnigent + postgres，适用于任何 Docker 主机
    ├── entrypoint.py
    ├── .env.example
    ├── README.md
    └── SKILL.md
```

## 选择您的目标

| 如果您想…… | 使用 | 查看位置 |
|---|---|---|
| **从浏览器部署（无需本地工具）** | **Render 或 Railway** | 上方按钮：[Render](render/README.md) · [Railway](railway/README.md) |
| 在笔记本电脑上试用服务器 | Docker compose | [`docker/README.md`](docker/README.md)：`./bootstrap.sh` 生成 `.env` 密钥，然后 `docker compose up -d` |
| 在您已有的任何主机上运行（VPS、家庭服务器、本地） | Docker compose | [`docker/README.md`](docker/README.md)：复制 compose 堆栈，`./bootstrap.sh`，然后 `docker compose up -d` |
| 部署到 Fly.io | Fly | [`fly/README.md`](fly/README.md)：`fly deploy`，卷上的 SQLite |
| 部署到 Modal（持久化工件卷） | Modal | [`modal/README.md`](modal/README.md)：`modal deploy`，自带 Neon Postgres |
| 无服务器部署（缩容到零，无需管理 VM/Postgres） | Cloudflare Containers + D1 + R2 | [`cloudflare/README.md`](cloudflare/README.md)：`wrangler deploy` |
| 快速搭建演示（无需配置数据库） | HF Spaces | [`hf-spaces/README.md`](hf-spaces/README.md)：Docker Space，SQLite |
| 共享运行在您**笔记本电脑**上的服务器：向团队成员演示，或让远程运行器与云沙箱回连（无需部署任何内容） | Cloudflare 快速隧道 | `cloudflared tunnel --url http://localhost:6767` |
| 从**您的手机、平板或其他个人设备**私密访问服务器，无需暴露到互联网 | Tailscale | [`tailscale/README.md`](tailscale/README.md)：`tailscale serve https / http://localhost:8000` |
| Cloud Run / Kubernetes / 其他 | Docker 镜像 | [`docker/README.md`](docker/README.md)，然后将您的平台指向该镜像 |
| 在 Databricks 工作区（Lakebase + UC Volumes）上部署，自管理 | Databricks Apps | [`databricks/README.md`](databricks/README.md)：使用 Asset Bundles |

> **使用 Databricks？** 完全托管的
> [Databricks 上的 Omnigent](https://docs.databricks.com/aws/en/omnigent/)
> （Beta）是推荐路径：Databricks 为您运营服务器，
> 与工作区身份、Foundation Models、AI Gateway 和
> MLflow Tracing 集成。在工作区设置中启用 **Omnigent** 预览。
> 上面的自管理 Databricks Apps 捆绑包适用于
> 您需要控制托管服务尚未公开的功能时。

所有非 Databricks 部署路径共享相同的镜像（`docker/Dockerfile`）：一个
精简的 Python 容器，运行 FastAPI / WebSocket 协调器，使用 Postgres
或 SQLite 作为数据存储。Databricks Apps 路径使用单独的入口点
（`databricks/src/app.py`），将 Postgres 替换为 Lakebase（托管 PostgreSQL），
将工件存储替换为 UC Volumes。

## 数据库：Postgres 或 SQLite

服务器支持两种数据库后端，两者都是一等公民（相同的 Schema，相同的
迁移；根据 `DATABASE_URL` 选择）：

- **Postgres**：默认选择，也是生产环境的答案。需要多个
  服务器实例时必需。在 Render 和 Railway 上**部署时自动托管和配置**。
  在没有托管数据库的平台上（HF Spaces、Modal，或如果您想在 Fly 上
  使用 Postgres 而不是卷上的 SQLite），请自带。最快的方式是
  **Neon**：
  在 [pg.new](https://pg.new) 创建一个，并将连接字符串设置为
  `DATABASE_URL`。任何 `postgres://` / `postgresql://` URL 都可以（池化或
  直连）；入口点会自动将其规范化为 psycopg3 方言。
- **SQLite**：零依赖的“精简版”，适用于演示和单实例
  部署，无需配置数据库。`.db` 文件位于
  平台的持久磁盘/卷上（Render 磁盘、Fly 卷、Railway 卷）
  并在重启后保留；在 Hugging Face 免费 Spaces 上磁盘是
  临时的，因此 SQLite 数据在重启时会重置；在 Modal 上，卷的
  最终一致性语义不适合实时的 `.db` 文件，因此请跳过
  那里的 SQLite 精简版。设置
  `DATABASE_URL=sqlite:////data/artifacts/chat.db`。权衡：仅限单实例，
  无托管备份。

**谁配置数据库。** Render 和 Railway 在部署时创建 Postgres *作为
部署的一部分*（一步完成；它归您的平台账户所有）。没有托管数据库的
平台则不会：在那里您要么在 SQLite 上运行（零设置，
在 HF 上是临时的），要么自带托管的 Postgres，如 Neon（一次性注册，然后
持久化）。部署无法自动为您配置 *持久化* 数据库；
持久化需要一个自有账户，这是唯一无法自动化的步骤。

**首次启动时连接远程 Postgres 较慢。** 迁移在首次启动时通过网络
运行（Neon 约 1 分钟，而本地 SQLite 几乎即时）；
后续启动很快。确保平台的健康检查宽限期能够容忍：
Render 和 Railway 默认可以；在 Fly 上，如果您使用远程
数据库，请提高 `grace_period`。

**内存下限：** 服务器的工作集约为 512 MB–1 GB。Render Starter
（512 MB）、Railway（按用量扩展）和 HF Spaces 会自动清除；
Fly 的 256 MB 默认值则不会，因此 Fly 配置固定为 1 GB 机器，而
Modal 应用出于同样的原因固定 `memory=1024`。

## 服务：在前面放置 HTTP/2 代理以支持大量并发视图

Web UI 中的每个打开的会话都会持有一个长期存在的流式 HTTP
响应（`GET /v1/sessions/{id}/stream`，`text/event-stream`），只要
视图在屏幕上就会保持。在 **HTTP/1.1 下，浏览器将每个来源的并发连接
限制在约 6 个**，每个打开的流都会占用其中一个
槽位。针对同一服务器打开几个窗口或标签页，
池子就会被保持打开的流填满——然后 UI 发出的每个 *其他*
请求（发送消息、会话列表、`/health`、认证）
都会在限制后面排队，永远不会发出。症状是整个 UI
在所有窗口中都像冻结了一样，而服务器本身却空闲；
在 DevTools → Network 中，卡住的请求处于 **Stalled/Queued** 状态，而不是
“等待服务器”。

**修复：通过 HTTP/2 提供服务。** HTTP/2 在单个连接上多路复用所有流，
因此每个来源的限制不再重要。`uvicorn`（
服务器的 ASGI 服务器）只支持 HTTP/1.1，因此 HTTP/2 来自
在其前面终止 TLS 的反向代理——大多数实际部署
已经有了：

- **捆绑的 Caddy 覆盖层**（`docker/docker-compose.https.yaml`）
  免费提供此功能——Caddy 通过 ALPN 在 TLS 上协商 HTTP/2（和 HTTP/3），
  无需额外配置。请参阅
  [`docker/README.md`](docker/README.md#multi-user-mode-oidc)。
- **一键平台**（Render、Railway、Fly、Cloudflare）和
  托管的 **Databricks** 在其边缘终止 TLS 并使用 HTTP/2，因此
  它们已经覆盖。

差距仅在您将原始 `:8000` HTTP/1.1 端口直接暴露
给浏览器时（例如 `docker compose up` 没有代理，通过
纯 HTTP 访问）。对于单个窗口来说没问题；一旦您或您的团队
经常打开多个窗口，请在前面放置代理。

## 执行模型

Omnigent 由两个通过 WebSocket 隧道通信的部分组成：

- **服务器**：您在此部署的 FastAPI 应用。处理 HTTP / SSE
  路由、终端附加 WebSocket、持久化、Web UI。
- **运行器（主机）**：在**用户
  机器**（笔记本电脑、开发容器等）上运行的 Python 子进程。通过
  `WS /v1/runner/tunnel` 连接到服务器，在本地执行 LLM 循环 + 工具，
  将事件流式传回。

这里的部署选项都是关于服务器的。运行器不需要
部署；每个用户在自己的机器上使用
`omnigent run …  --server <url>` 或 `omnigent claude  --server <url>` 启动一个。

这种分离是为什么服务器镜像很小（没有 `tmux`，没有
工具包 SDK，镜像中没有 LLM API 密钥），也是为什么没有代理代码
在其中运行。

## 连接您的笔记本电脑

服务器启动后，从您的机器登录。令牌会被
`run`、`attach` 和 `host` 复用：

```bash
omnigent login https://your-host
```

`login` 会自动检测服务器的认证模式。内置账户、
OIDC、头部认证代理和 Databricks 托管的服务器（Databricks App
或工作区 API 路径）都可以使用相同的命令；对于 Databricks，它会
为您针对正确的工作区运行 `databricks auth login`（需要
`databricks` 附加组件）。

然后将机器注册为主机，以便在 Web UI 中创建的会话可以在其上运行：

```bash
omnigent host https://your-host
```

或者将一次性运行直接指向服务器：

```bash
omnigent run path/to/agent.yaml --server https://your-host
```

## 在云沙箱中运行主机

不想让笔记本电脑作为主机？改为在云沙箱中运行主机。

**从 CLI（Modal、Daytona、Blaxel、Islo 或 E2B）。** 在需要时安装提供商附加组件（`pip install 'omnigent[modal]'`、`'omnigent[daytona]'`、`'omnigent[blaxel]'` 或 `'omnigent[e2b]'`；Islo 使用内置的 HTTP 客户端）。使用 `modal token new`、`DAYTONA_API_KEY`、Blaxel 的 `BL_WORKSPACE` 和 `BL_API_KEY`、`ISLO_API_KEY` 或 `E2B_API_KEY` 进行认证。然后运行：

```bash
omnigent sandbox create --provider modal     # 或 --provider daytona / blaxel / islo / e2b
omnigent sandbox connect --provider modal --sandbox-id <id> --server https://your-host
```

> [!NOTE]
> Modal 将沙箱生命周期限制为 24 小时。重新运行 `create` + `connect` 以
> 将主机滚动到新的沙箱上。Daytona 和 Islo 没有 Omnigent 强加的
> 生命周期限制；Daytona 免费套餐组织将出口限制为允许列表；请参阅
> [`daytona/README.md`](daytona/README.md) 了解中继解决方案。E2B
> 与 Modal 一样有 24 小时限制 **并且** 从预构建的 E2B *模板*
> 启动，而不是注册表镜像——先构建一次；请参阅
> [`e2b/README.md`](e2b/README.md)。

**服务器托管（Modal、Daytona、Blaxel、Islo 或 E2B）。** 使用 *托管主机*，创建
会话时使用 `"host_type": "managed"`（例如
`POST /v1/sessions {"agent_id": ..., "host_type": "managed"}`）会使
服务器配置沙箱，在其中启动主机，并在那里运行会话。
无需笔记本电脑，无需每次会话的 CLI 步骤；沙箱在
会话被删除时终止。配置是服务器配置中的 `sandbox:` 部分
（`omnigent server -c config.yaml`，或 `<data_dir>/config.yaml`）：

```yaml
sandbox:
  provider: modal
  server_url: https://your-host        # 沙箱回拨的公共 URL
```

Modal 凭据来自服务器环境（`MODAL_TOKEN_ID` /
`MODAL_TOKEN_SECRET`，或挂载的 `~/.modal.toml`），而不是配置文件。
Daytona 读取 `DAYTONA_API_KEY`。Blaxel 读取 `BL_WORKSPACE`