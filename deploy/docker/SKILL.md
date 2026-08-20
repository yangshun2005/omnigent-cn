---
name: deploy-docker-compose
description: 在任何 Docker 主机上以 Docker compose 堆栈（服务器 + Postgres）运行 Omnigent 服务器——无论是你的笔记本电脑、VPS、手动配置的 EC2，还是任何容器平台部署的基础层。当用户想要构建镜像、启动 compose 堆栈、在已有主机上调试堆栈，或为新平台扩展堆栈时，请调用此技能。
---

# 以 Docker compose 堆栈运行 Omnigent

此处的 `Dockerfile` 是除 Databricks 之外所有部署路径使用的单一镜像。它将 FastAPI 服务器与预构建的 Web SPA 打包到一个精简的 Python 运行时中。compose 文件将其与 Postgres 配对，并在 8000 端口上暴露服务器。

该镜像是“仅外部运行器”——它不包含 `tmux`、harness SDK 或任何允许其在进程内执行代理代码的内容。运行器位于用户机器上，并通过 WebSocket 隧道拨入。这保持了镜像的小体积（约 250 MB）、清晰的安全边界（服务器不执行用户代码），以及跨主机一致的部署形态。

同一个 Dockerfile 还有一个 `host` 目标——预制的 Omnigent HOST 镜像（`omnigent-host`），远程沙箱从中启动（`omnigent sandbox create --provider modal`、服务器启动的托管主机）。它是相反的配置：完整的 omnigent 安装加上 git + tmux，没有 SPA、没有 psycopg、没有服务器入口点。两个镜像由相同的工作流发布，使用相同的 `:sha-<short>` / `:latest` / `:vX.Y.Z` 标签方案。请参阅此处 `README.md` 中的“Host 镜像”部分。

## 快速上手——启动它

```bash
cd deploy/docker
cp .env.example .env             # 至少编辑 POSTGRES_PASSWORD
docker compose up -d --build
docker compose logs -f omnigent   # 看到 "Uvicorn running" 后按 Ctrl-C
```

服务器位于 http://localhost:8000。

## 文件

| | |
|---|---|
| `Dockerfile` | 多阶段构建，具有两个最终目标。`web-builder`（node:20）在 `web/` 上运行 `npm install && npm run build`。`builder`（python:3.12）将 omnigent 安装到 `/opt/venv`；`server-builder` 叠加来自 `web-builder` 的 SPA 包并添加 psycopg。默认目标（`runtime`）从 `server-builder` 复制 venv + `/build/` 并运行 `entrypoint.py`。`--target host` 改为构建主机镜像（从 `builder`：omnigent + git/tmux，没有 SPA/psycopg/entrypoint）。 |
| `Dockerfile.dockerignore` | 支持 BuildKit 的排除规则。修剪 `deploy/databricks/`、`deploy/aws/`、测试、开发工具——保持构建上下文小巧。 |
| `entrypoint.py` | 服务器进程入口点。读取 `DATABASE_URL`，运行 Alembic 迁移，构建 SQLAlchemy 存储，调用 `create_app()`，运行 uvicorn。这是容器所尊重的环境变量的唯一来源。 |
| `docker-compose.yaml` | 两个服务：`postgres`（16-alpine，持久卷）和 `omnigent`（从 Dockerfile 构建，依赖于 postgres 健康检查）。构建上下文是 `../..`（仓库根目录）。 |
| `.env.example` | 记录 compose 文件传递的每个环境变量：`POSTGRES_PASSWORD`、`OMNIGENT_PORT`、所有 `OMNIGENT_AUTH_*` 和 `OMNIGENT_OIDC_*` 变量。 |
| `README.md` | 面向客户的快速入门指南 + OIDC 演练（GitHub OAuth、Google Workspace、通用 OIDC）。 |

## 迭代镜像

```bash
# 在 Dockerfile 或源代码更改后强制干净重建
docker compose build --no-cache omnigent

# 重置一切（删除数据库 + 构建产物卷）
docker compose down -v
docker compose up -d --build
```

`POSTGRES_PASSWORD` 仅在数据卷首次初始化时生效。如果你在 `.env` 中更改了它，需要在 `up -d` 之前执行 `docker compose down -v`，否则服务器将无法对现有集群进行身份验证。

## 常见调试

| 症状 | 可能原因 | 首先检查 |
|---|---|---|
| 根 URL 返回 `{"service":"omnigent",…}` 而不是 SPA | npm 构建未在容器内生成包 | `docker compose exec omnigent ls /build/omnigent/server/static/web-ui/` — 为空 = `web-builder` 阶段未干净运行。使用 `--no-cache` 重建。 |
| 启动时出现 `ModuleNotFoundError: No module named 'uvicorn'` | venv 复制未包含安装内容 | 检查 Dockerfile 中 `uv pip install` 调用之前是否设置了 `VIRTUAL_ENV=/opt/venv`。 |
| `psycopg.OperationalError: password authentication failed` | 数据卷初始化后 `.env` 中的 `POSTGRES_PASSWORD` 已更改 | `docker compose down -v` 然后 `up -d`（会清空数据库）。 |
| Web UI 加载但新聊天永远挂起 | 预期行为——运行器是外部的。UI 的登录页面会打印启动运行器的 CLI 命令。 |

## 扩展到新平台

Cloud Run、Fly.io、Render、k8s、HF Spaces——它们都使用相同的镜像。平台特定的部分是清单文件（`fly.toml`、`service.yaml`、Helm chart、Spaces 配置）以及任何平台管理的 TLS / 数据库接线。将其放在 `deploy/<platform>/` 下，与 `docker/` 并列，并附带自己的 README 和 SKILL。

## 相关技能和文档

- [`deploy/README.md`](../README.md) — 部署选项菜单。
- `designs/OIDC_AUTH.md` — 完整的原生 OIDC 设计。