# 在 Cloudflare 上运行 Omnigent（Containers + D1 + R2）

在 **Cloudflare Containers** 上运行 Omnigent 服务器，使用 **D1** 作为数据库，**R2** 作为持久化产物存储。这是无服务器、缩容至零的选项：无需管理虚拟机或 Postgres，拥有公开的 `*.workers.dev` URL（或您自己的域名），容器空闲时会休眠。

> [!NOTE]
> 这与 [`deploy/trycloudflare/`](../trycloudflare/) **不同**，后者是一个快速隧道，用于暴露运行在**您笔记本电脑**上的服务器。而此处服务器本身运行在 **Cloudflare 上**。

> [!NOTE]
> 此路径使用了一个小的 SQLAlchemy 方言适配层（`sitecustomize.py`），因为 Cloudflare D1 在 Omnigent 中还不是一等公民。它可以端到端工作——本目录正是通过这种方式验证的——并且正常的启动时迁移无需修改即可运行。相比之下，R2 产物存储已经使用了与本目录同时添加的一等后端（`S3ArtifactStore`）。

## 工作原理

```
        HTTPS / WebSocket
浏览器 ───────────────►  Worker (src/index.js)
                              │   getContainer("singleton").fetch(req)
                              ▼
                          Container  ──►  Omnigent 服务器 (端口 8000)
                          (1 个实例)        │            │
                          DATABASE_URL ───────┘            │  S3 API (boto3)
                          cloudflare_d1://…                ▼
                                 │                  OMNIGENT_ARTIFACT_URI
                                 ▼                  s3://omnigent-artifacts
                          Cloudflare D1                    │
                          (SQLite, 数据库)                 ▼
                                                    Cloudflare R2
                                                    (产物存储)
```

- **Worker** — 一个轻量前端，将每个请求代理到**一个**容器实例（Omnigent 维护一个内存中的运行器注册表，因此是单副本）。
- **Container** — 官方 `ghcr.io/omnigent-ai/omnigent-server` 镜像，加上 D1 SQLAlchemy 方言、一个将其重新注册为正规 SQLite 方言的适配层，以及 `boto3`（本目录的 `Dockerfile`）。
- **D1** 是数据库。服务器通过 `sqlalchemy-cloudflare-d1` 方言访问它，该方言使用 D1 的 HTTP API——因此 `DATABASE_URL` 的格式为 `cloudflare_d1://<account>:<api-token>@<database-id>`。
- **R2** 是产物存储。Cloudflare 容器磁盘是**临时**的，因此产物（代理包、用户文件）通过 Omnigent 原生的 `S3ArtifactStore` 经其 **S3 API** 存储到 R2，通过 `OMNIGENT_ARTIFACT_URI=s3://<bucket>` 选择。无需 FUSE 挂载，无需 sidecar。

## 目录内容

| 文件 | 用途 |
|---|---|
| `Dockerfile` | 派生镜像：服务器 + D1 方言 + 适配层 + boto3 |
| `sitecustomize.py` | 将 `cloudflare_d1` 重新注册为 SQLite 方言的适配层（自动加载） |
| `src/index.js` | 代理到容器的 Worker |
| `wrangler.jsonc` | Worker + Container + Durable Object 配置 |
| `package.json` | `wrangler` + `@cloudflare/containers` |

## 前置条件

- 一个 **Workers Paid** 套餐的 Cloudflare 账户——Containers 需要此套餐。
- 本地运行 **Docker**（`wrangler deploy` 会构建镜像）。
- **Node**（用于 `wrangler`）。
- `wrangler login`（或设置 `CLOUDFLARE_API_TOKEN`）。

```bash
cd deploy/cloudflare
pnpm install
pnpm exec wrangler login
```

## 部署

### 1. 创建 D1 数据库

```bash
npx wrangler d1 create omnigent
# 记下它输出的 "database_id" —— 称之为 <DATABASE_ID>
```

### 2. 创建 R2 存储桶

```bash
npx wrangler r2 bucket create omnigent-artifacts
```

### 3. D1 API 令牌（用于 `DATABASE_URL`）

该方言使用 Cloudflare **API 令牌**向 D1 的 REST API 进行身份验证。请在 **dash.cloudflare.com → My Profile → API Tokens → Create Token → Custom** 创建一个，权限为 **Account → D1 → Edit**。您的 `DATABASE_URL` 格式如下：

```
cloudflare_d1://<ACCOUNT_ID>:<D1_API_TOKEN>@<DATABASE_ID>
```

### 4. R2 S3 凭据（用于产物存储）

产物存储使用 R2 的 **S3 API**，需要 Access Key ID 和 Secret Access Key。请在 **dash.cloudflare.com → R2 → Manage R2 API Tokens → Create API Token → Object Read & Write** 创建。页面会**一次性**显示 **Access Key ID** 和 **Secret Access Key**——请保存两者。

<details>
<summary>替代方案：从现有 API 令牌派生 S3 密钥</summary>

任何具有 R2 权限的 API 令牌都可以用作 S3 凭据，无需单独创建 R2 令牌（[文档](https://developers.cloudflare.com/r2/api/tokens/)）：**Access Key ID** = 令牌的 *id*，**Secret Access Key** = `sha256(令牌值)`。

```bash
python3 -c 'import hashlib,sys; print(hashlib.sha256(sys.argv[1].encode()).hexdigest())' "<TOKEN_VALUE>"
```
</details>

### 5. 配置并设置密钥

在 `wrangler.jsonc` 中，将 `AWS_ENDPOINT_URL_S3` 设置为您账户的 R2 端点（`https://<ACCOUNT_ID>.r2.cloudflarestorage.com`）。然后设置四个密钥：

```bash
# DATABASE_URL —— 第 3 步中的 cloudflare_d1:// 字符串
npx wrangler secret put DATABASE_URL

# 会话 Cookie 密钥 —— 任意 64 位十六进制字符串
openssl rand -hex 32 | npx wrangler secret put OMNIGENT_ACCOUNTS_COOKIE_SECRET

# 第 4 步中的 R2 S3 凭据
npx wrangler secret put AWS_ACCESS_KEY_ID
npx wrangler secret put AWS_SECRET_ACCESS_KEY
```

### 6. 部署

```bash
npx wrangler deploy
# -> https://omnigent.<your-subdomain>.workers.dev
```

容器在首次请求时冷启动（约 10 秒），之后保持热状态：

```bash
curl https://omnigent.<your-subdomain>.workers.dev/health   # {"status":"ok"}
```

在全新的 D1 上，**首次**启动会在服务器开始监听之前运行所有迁移（通过 D1 的 REST API 大约需要 1 分钟），因此前几个请求可能会在迁移期间返回 5xx——只需重试即可。后续启动会很快。

### 7. 首个管理员 + 连接主机

打开 URL，Setup 界面会引导创建首个管理员（用户名 + 密码）。然后连接一台机器来实际运行代理（服务器只是控制平面）：

```bash
omnigent login https://omnigent.<your-subdomain>.workers.dev
omnigent host  --server https://omnigent.<your-subdomain>.workers.dev
```

## 验证持久性

R2 的意义在于状态能够跨越临时容器存活。要验证这一点，请记录您的数据，强制创建一个新容器（再次运行 `npx wrangler deploy`，或让其空闲休眠），然后确认数据仍然存在——代理仍然加载，会话仍然存在。数据库存储在 D1 中，产物存储在 R2 中；容器不保存任何持久数据。