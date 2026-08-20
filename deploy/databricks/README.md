# 在 Databricks Apps 上部署 Omnigent

此目录通过 [Databricks Asset Bundles](https://docs.databricks.com/aws/en/dev-tools/bundles/) 将 Omnigent 服务器部署到 [Databricks Apps](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/)：

- **Lakebase**（托管 PostgreSQL）— 每个 store 的数据库。
- **UC Volumes** — 代理包和执行器存储快照的制品存储。

> **大多数 Databricks 用户应改用托管服务。**
> [Databricks 上的 Omnigent](https://docs.databricks.com/aws/en/omnigent/)（Beta）为您运行服务器，并开箱即用地接入工作区身份、Foundation Models、AI Gateway 和 MLflow Tracing。
> 在工作区设置中启用 **Omnigent** 预览，并按照其中的快速入门操作。仅当您需要自行管理部署时才使用此目录：托管服务尚未在您的区域可用，或者您需要其当前未提供的控制能力（自定义 YAML 策略、自带提供商 API 密钥、自定义出口控制）。

`deploy.py` 中的编排器构建 wheel 包，生成应用 `pyproject.toml` + `uv.lock`，然后针对 `databricks.yml` 中的 bundle 配置运行 `databricks bundle deploy` + `bundle run`。应用配置（Lakebase、UC volume）以声明方式存在于 `databricks.yml` 中 — 添加或删除资源只需编辑 YAML，无需调用 Python SDK。

可在笔记本电脑上原样运行。可重复运行；每一步都是幂等的。

## 前提条件

1. 启用了 Databricks Apps、Lakebase 和 UC Volumes 的 Databricks 工作区。
2. 已安装并认证的 [Databricks CLI](https://docs.databricks.com/aws/en/dev-tools/cli/install.md)。使用 CLI 配置文件（`DATABRICKS_CONFIG_PROFILE=<profile>`）或基于环境变量的认证（`DATABRICKS_HOST` + `DATABRICKS_CLIENT_ID` + `DATABRICKS_CLIENT_SECRET`）。
3. 仓库本地 venv 包含 `databricks` 额外依赖：`uv sync --extra databricks`（使用 `uv`，不要使用全局 pip）。
4. 创建或使用以下资源的权限：
   - 一个 Lakebase 项目（每个应用一个 — 不要与其他应用共享）；
   - 一个 UC volume，其父级 catalog/schema 可以授予应用服务主体访问权限；
   - （可选）用于 LLM API 密钥的 Databricks secrets。

在 `databricks.yml` 的 `targets.prod.workspace.host` 下设置您的工作区 URL（默认是 `https://example.databricks.com` 占位符；DAB 在解析变量之前读取 `workspace.host`，因此必须是字面值）。

## 一次性引导

### 1. Lakebase 项目（每个应用一个 — 切勿共享）

复用共享的自动扩缩项目会导致启动时迁移钩子失败，报错 `permission denied for table agents`，因为表由最先运行迁移的用户所有。始终从全新项目开始：

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Project

wc = WorkspaceClient(profile="<your-profile>")
wc.postgres.create_project(project=Project(), project_id="omnigent")

branch = "projects/omnigent/branches/production"
endpoint = f"{branch}/endpoints/primary"

import time
for _ in range(120):
    ep = wc.postgres.get_endpoint(name=endpoint)
    if ep.status and ep.status.current_state == "ACTIVE":
        break
    time.sleep(5)
else:
    raise TimeoutError(endpoint)

database = next(iter(wc.postgres.list_databases(parent=branch)))
print("database resource path:", database.name)
```

### 2. UC Volumes

```sql
CREATE SCHEMA IF NOT EXISTS main.omnigent;
CREATE VOLUME IF NOT EXISTS main.omnigent.artifacts;
```

`artifacts` volume 在 `databricks.yml`（应用资源）中通过 `--var volume_name=…` 以声明方式引用。

### 3. 首次部署 — 创建应用及其服务主体

运行一次 [部署](#部署) 命令。首次 `databricks bundle deploy` 会创建应用并配置其服务主体（SP）。此首次运行**不会**通过 `/health` 检查：SP 没有 Lakebase schema 授权，因此启动时迁移钩子会失败，报错 `permission denied for schema public`。这是预期行为 — 下一步将授予这些权限。

### 4. 授予应用 SP Lakebase 权限

现在应用（及其 SP）已存在，授予 SP 的 public schema 权限（Alembic 所需），然后重新运行部署：

```bash
python deploy/databricks/grant_sp_perms.py \
    --app-name omnigent \
    --lakebase-endpoint projects/omnigent/branches/production/endpoints/primary \
    --database databricks_postgres \
    --profile <your-profile>
```

> [!NOTE]
> Lakebase 对同一数据库使用两种拼写。**资源路径**使用连字符形式 — `…/databases/databricks-postgres`（`deploy.py --lakebase-database` 和 `databricks.yml` 所需）— 而底层的 **PostgreSQL 数据库名称**使用下划线，`databricks_postgres`（`grant_sp_perms.py --database` 和应用的 `PGDATABASE` 使用）。请按所示位置传入相应形式。

完成此一次性授权后，重新运行部署即可干净地启动应用，`/health` 返回 200。后续重新部署只需一次 `deploy.py` 调用。

## 部署

```bash
uv run python deploy/databricks/deploy.py \
    --app-name omnigent \
    --profile <your-profile> \
    --lakebase-branch projects/omnigent/branches/production \
    --lakebase-database projects/omnigent/branches/production/databases/databricks-postgres \
    --volume-name main.omnigent.artifacts
```

该脚本构建 wheel 包，按大小分类，将 wheel 复制到 `src/`，重新生成 `src/pyproject.toml` 和 `src/uv.lock`，运行 `databricks bundle deploy --target prod`，运行 `databricks bundle run omnigent --target prod`，并以退避方式轮询 `/health` 直到返回 200。

所有 Omnigent wheel 必须小于 Databricks Apps 源快照限制（10 MB）。如果某个 wheel 超出限制，请使用 `--skip-web-ui` 重新构建或减小 wheel 大小；uv lockfile 不能指向 UC Volume wheel 路径，因为 `uv lock` 会在本地验证路径源。

重新运行是安全的 — 每一步都是幂等的。

发布功能默认关闭。通过添加逗号分隔的部署参数为整个应用启用一个或多个功能，然后在重新部署后重新加载 Web 应用：

```bash
--features usage_page,harness_install
```

参见 [`designs/FEATURE_FLAGS.md`](../../designs/FEATURE_FLAGS.md) 了解当前功能清单和回滚流程。

> [!TIP]
> 要锁定到私有 PyPI 镜像或代理而不是公共 PyPI，请在运行 `deploy.py` 前设置 `UV_INDEX_URL`。

## 冒烟检查

`deploy.py` 会自动轮询 `/health`。要检查其他端点：

```bash
TOKEN="$(databricks auth token <your-profile> --output json \
    | python -c 'import json, sys; print(json.load(sys.stdin)["access_token"])')"

curl --http1.1 -fsS \
    -H "Authorization: Bearer ${TOKEN}" \
    https://<app>.databricksapps.com/health
```

## 工作原理

### 认证

应用以 Databricks 服务主体身份运行。凭据自动管理：

- **Lakebase** — 通过 `WorkspaceClient.postgres.generate_database_credential()` 生成的 OAuth 令牌，通过 `src/app.py` 中的类级 `do_connect` 事件钩子注入到每个新的 SQLAlchemy 连接中。
- **UC Volumes** — Databricks SDK 使用的工作区凭据（在 Apps 中为环境自动注入）。
- **TUI / API 访问** — 使用 `databricks-cli` OIDC 客户端和 PKCE 的基于浏览器的 OAuth。

Databricks Apps 代理在每个请求上注入 `X-Forwarded-Email`，因此应用固定使用 `OMNIGENT_AUTH_PROVIDER=header`（参见 `src/app.py`）。

> [!IMPORTANT]
> Header 认证会原样信任 `X-Forwarded-Email` 头。这之所以安全，**仅因为** Databricks Apps 平台在其代理处终止认证，剥离客户端提供的该头副本，且应用端口除了通过该代理外无法访问。不要直接暴露应用进程（例如端口转发或绕过代理的替代入口）：能够自行设置该头的调用者可以冒充任何用户。如果您在应用前使用标准 Apps 代理以外的任何东西，请确保它也清理该头。

### 令牌生命周期

Lakebase OAuth 令牌在 60 分钟后过期。SQLAlchemy 连接池默认每 5 分钟回收连接（可通过 `AP_POOL_RECYCLE_SECONDS` 配置），确保新连接使用新令牌。

### 存储

| 组件 | 后端 | 用途 |
|---|---|---|
| 代理规格、任务、对话 | Lakebase (PostgreSQL) | 持久化元数据 |
| 代理包、执行器快照 | UC Volumes | 二进制 blob 存储 |
| DBOS 工作流状态 | Lakebase（同一数据库） | 工作流恢复 |
| 执行器工作目录 | 本地临时磁盘 | 缓存（从 UC Volumes 恢复） |

## 配置参考

`src/app.py` 读取的环境变量：

| 变量 | 来源 | 描述 |
|---|---|---|
| `PGHOST` | Databricks 运行时 | Lakebase 主机名 |
| `PGPORT` | Databricks 运行时 | Lakebase 端口（默认 5432） |
| `PGDATABASE` | Databricks 运行时 | Lakebase 数据库名称 |
| `PGUSER` | Databricks 运行时 | Lakebase 用户（服务主体） |
| `PGSSLMODE` | Databricks 运行时 | SSL 模式（默认 `require`） |
| `AP_LAKEBASE_ENDPOINT` | 应用资源 `valueFrom: postgres` | 用于令牌生成的 Lakebase 端点 |
| `AP_ARTIFACT_VOLUME_PATH` | 应用资源 `valueFrom: artifact_volume` | 制品的 UC Volume 路径 |
| `DATABRICKS_APP_PORT` | Databricks 运行时 | 应用端口（默认 8000） |
| `AP_POOL_RECYCLE_SECONDS` | 可选 | 连接池回收间隔（默认 300） |

## 多应用安全 — 一个 bundle，多个应用

同一个 bundle 目录可以部署多个应用（每个 `--app-name` 一个）。Terraform 只能删除或替换其加载状态中跟踪的内容，因此部署的影响范围恰好是该状态文件。

- **远程状态按应用隔离。** `targets.<t>.workspace.root_path` 以 `${var.app_name}` 结尾，因此 `--app-name X` 只读写 `.bundle/omnigent/X` 下的状态。部署 X 不会修改应用 Y。
- **应用资源的 `name` 是 `${var.app_name}`。** 如果加载的状态跟踪应用 X，但您传入 `app_name=Y`，Terraform 会看到名称变更并计划 **销毁 X + 创建 Y**。切勿将 bundle 资源绑定到一个应用后使用不同的 `--app-name` 部署。
- `deploy/databricks/.databricks/bundle/<target>/` 下的**本地**缓存按 *target* 隔离。在您使用过的 target 上部署*不同*应用之前，请删除它：`rm -rf deploy/databricks/.databricks/bundle/<target>`（这只是缓存；按应用隔离的远程状态才是真相来源）。

如果 `bundle deploy` 计划显示删除或替换 `databricks_app`，请中止并重新检查绑定和 `--app-name` — 常规重新部署只会原地更新。

## 常见部署模式

```bash
# 迭代而不重新构建 wheel（复用 dist/；仅更改 app.py / app.yaml 时有用）。跳过干净工作树检查。
uv run python deploy/databricks/deploy.py --skip-build --allow-dirty ...

# 仅 API 部署（从主 wheel 中移除 SPA）。
uv run python deploy/databricks/deploy.py --skip-web-ui ...
```

## 故障排除

| 症状 | 原因 | 修复 |
|---|---|---|
| 部署拒绝："working tree has uncommitted changes" / "HEAD is not at origin/main" | 干净工作树断言 | 提交/暂存，`git checkout main && git pull`，或传入 `--allow-dirty` |
| `bundle deploy` 失败："Resource already managed by Terraform" | 应用已绑定到另一个 bundle 目录 | 从该目录运行，或解除绑定：`databricks bundle deployment unbind omnigent` |
| `bundle deploy` 失败："An app with the same name already exists" | 应用存在但未绑定到此 bundle（或来自*不同*应用的过期 per-target 本地缓存导致 `deploy.py` 跳过绑定） | `rm -rf deploy/databricks/.databricks/bundle/<target>`，然后绑定：`databricks bundle deployment bind omnigent <app-name> --target <target> --auto-approve --var ...` |
| 应用失败 "Error installing packages"；`/logz` 显示 "Ignoring existing lockfile due to … exclude newer …" 后跟 PyPI 获取超时 | Apps 运行时固定了全局 uv `exclude-newer` 截止时间；没有匹配选项生成的 lock 会在容器内重新解析，而容器内无法访问 PyPI | 从 `/logz` 读取截止时间（"change of exclude newer timestamp from X to Y"）并在环境中使用 `UV_EXCLUDE_NEWER=<cutoff>` 重新部署 |
| `permission denied for table agents` | Lakebase 表由错误的用户所有 | 以所有者身份连接并执行 `DROP TABLE … CASCADE`；重新部署 |
| `schema "dbos" already exists` | DBOS schema 同样问题 | `DROP SCHEMA dbos CASCADE` 并重新部署 |
| `permission denied for schema public` | 应用 SP 缺少 schema 授权 | 运行 `grant_sp_perms.py`（一次性） |
| `Field 'spec.role' cannot be empty` | Lakebase 要求额外数据库指定显式角色 | 使用项目的默认数据库；不要创建额外的 |
| 部署因 wheel 超过 10 MB 而拒绝 | uv 应用负载要求本地 wheel 路径源 | 使用 `--skip-web-ui` 重新构建或减小 wheel 大小 |
| 应用干净启动但首次代理请求在制品 volume 上返回 403 | 应用 SP 对叶子有 `WRITE_VOLUME` 但父级缺少 `USE_CATALOG` / `USE_SCHEMA` | `deploy.py` 会自动授予两者 — 对于全新 catalog，重新部署或通过 `databricks grants update` 手动授予 |

## 此目录中的文件

| 文件 | 用途 |
|---|---|
| `deploy.py` | 编排器。单一入口点。 |
| `databricks.yml` | DAB bundle 配置。声明应用及其资源。 |
| `build.sh` | 清理静态文件，构建 Web UI，构建三个 wheel。 |
| `grant_sp_perms.py` | 为应用 SP 一次性授予 Lakebase `public` schema 权限。 |
| `src/app.py` | 应用进程。SQLAlchemy `do_connect` 令牌钩子 + 启动时 Alembic + uvicorn。 |
| `src/app.yaml` | 应用启动配置 — 命令 + 环境变量接线。 |
| `src/pyproject.toml` / `src/uv.lock` | 每次部署时重新生成；不提交（它们固定每次部署的 wheel 版本）。 |

## 另请参阅

- [`databricks.yml`](./databricks.yml) — DAB bundle 配置。
- [Databricks Apps 文档](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/)。
- [Databricks Asset Bundles 文档](https://docs.databricks.com/aws/en/dev-tools/bundles/)。