# web

`omnigent server --agent <agent>` 的 Web 用户界面。基于 Vite + React + TypeScript + Tailwind v4 + shadcn/ui 构建的单页应用（SPA）。与当前 Omnigent API 接口（`/v1/agents`、`/v1/sessions`、会话级 `/v1/sessions/{id}/resources/files`）进行通信。

## 开发

在一个终端中，启动 omnigent 服务器（默认端口 `6767`）。使用 `--agent` 在启动时预注册一个或多个代理（接受 YAML 文件或代理镜像目录；可重复指定）：

```bash
.venv/bin/omnigent server --agent examples/hello_world.yaml
```

在另一个终端中，启动 Vite 开发服务器（端口 `5173`）：

```bash
cd web
pnpm install
pnpm run dev
```

Vite 开发服务器会将 `/v1` 和 `/api` 代理到 `http://localhost:6767`。设置 `OMNIGENT_URL` 可覆盖代理目标：

```bash
OMNIGENT_URL=http://localhost:9000 pnpm run dev
```

若要针对 Databricks 工作区托管的服务器进行开发，请将 `OMNIGENT_URL` 指向工作区的裸源——开发代理会自动填充 `/api/2.0/omnigent` 挂载路径，并使用您的 `databricks auth login` 令牌进行身份验证：

```bash
OMNIGENT_URL=https://my-workspace.databricks.com pnpm run dev
```

其他 `omnigent server` 选项：

| 标志                  | 默认值                  | 描述                          |
| --------------------- | ---------------------- | ------------------------------------ |
| `--host`              | `127.0.0.1`            | 绑定的主机                      |
| `-p` / `--port`       | `6767`                 | 监听的端口                    |
| `--database-uri`      | `<data-dir>/chat.db`   | 存储的数据库 URI              |
| `--artifact-location` | `<data-dir>/artifacts` | 构建产物存储路径            |
| `-c` / `--config`     | (无)                 | YAML 配置文件路径             |
| `--execution-timeout` | `7200`                 | 每次执行的最大墙钟时间（秒） |
| `--agent`             | (无)                 | 预注册代理（可重复）   |

## 从 Omnigent 服务器构建 + 提供服务

```bash
cd web
pnpm run build
```

Vite 会将打包产物写入 `../omnigent/server/static/web-ui/`（在 `vite.config.ts` 中配置）。当该目录存在且包含 `index.html` 时，`omnigent/server/app.py` 中的 FastAPI 应用会将其挂载到 `/`。构建后：

```bash
.venv/bin/omnigent server --agent examples/hello_world.yaml
# 打开 http://localhost:6767/
```

## 代码检查 + 格式化

```bash
pnpm run lint          # oxlint .
pnpm run lint:fix      # oxlint --fix .
pnpm run format        # prettier --write .
pnpm run format:check  # prettier --check .
pnpm run type-check    # tsc -b
```

`pnpm run type-check` 作为 `Pre-commit checks` 作业（`.github/workflows/lint.yml`）的一部分在 CI 中运行，并作为合并的门禁。在提交 `web/` 下的任何更改之前，请在本地运行它。

## 测试

```bash
pnpm run test          # vitest run
pnpm run test:watch    # vitest 监听模式
```

## Reducer 一致性

位于 `src/lib/blockStream.ts` 的 TypeScript reducer 是位于 `sdks/python-client/omnigent_client/_stream.py` 的 Python reducer 的手工镜像。同样适用于：

| TS 文件                       | 镜像                                       |
| ----------------------------- | --------------------------------------------- |
| `src/lib/blocks.ts`           | `omnigent_client/_blocks.py`                  |
| `src/lib/events.ts`           | `omnigent_client/_events.py`                  |
| `src/lib/types.ts`            | `omnigent_client/_types.py` 的最小子集 |
| `src/lib/sse.ts`              | `omnigent_client/_sse.py`                     |
| `src/lib/blockStream.ts`      | `omnigent_client/_stream.py`                  |
| `src/lib/blockStream.test.ts` | `tests/frontends/sdk/test_stream.py`          |

目前**没有跨语言 CI 门禁**。当 `_stream.py` 因真实 bug（例如新的 harness 怪癖、去重边界情况）而更改时，TypeScript 移植版本可能会滞后——这种偏差只有在行为变更后有人运行 `pnpm run test` 时才会显现。当 `_stream.py` 更改时的工作流程：

1. 阅读 `_stream.py`（或 `_blocks.py` / `_events.py`）的差异。
2. 更新 `blockStream.ts`（或 `blocks.ts` / `events.ts`）以匹配。
3. 在 `blockStream.test.ts` 中添加或更新一个用例，以固定新行为——与 `test_stream.py` 的形式相同。
4. `pnpm run test` → 通过。

如果我们决定跨语言夹具一致性值得维护成本，我们会移植用于 `test_stream.py` 的捕获夹具方法。

### web 独有的差异

web 有意携带了一些 Python SDK 没有的构造。它们在此列出，以便未来的维护者不会尝试通过镜像它们来“恢复一致性”。

- `UserMessageBlock`（在 `blocks.ts` 中）——将持久化的用户消息项作为块呈现，以便气泡遍历器看到单一的扁平列表。SDK 的 `BlockStream.stream()` 从不发出用户消息（其消费者将用户输入作为调用者自己的参数接收，而不是通过流返回）。
- `BlockContext.responseId` + `BlockContext.itemId`——由 TS reducer 根据 SSE 线上格式（`response.created.response.id` 和 `output_item.done` 上的 `event.item.id` / `event.item.response_id`）填充，以便每个块知道其服务器来源。TS 事件 `ToolCall` / `ToolResult` / `MessageDone` / `NativeToolCall` 携带 `itemId` + `responseId` 以贯穿这些值。
- `chatStore.blocks` 中的扁平块存储，在渲染时由 `buildBubbles` 按 `ctx.responseId` 分组。SDK 没有等价物——其消费者以过程式方式迭代块流，没有有状态存储。

当 `_stream.py` / `_events.py` / `_blocks.py` 因实质性原因（新事件类型、新的去重边界情况）而更改时，请继续在此处镜像_行为_更改；只需保持上述差异不变。

## 技术栈

- Vite + React 19 + TypeScript
- Tailwind v4（`@import "tailwindcss"`，无配置文件）
- shadcn/ui（`radix-nova` 预设，中性基础，CSS 变量）
- TanStack Query, Zustand, React Router v7
- streamdown（+ `@streamdown/code`、`@streamdown/math`、`@streamdown/mermaid`）、shiki、framer-motion、cmdk、react-hotkeys-hook、use-stick-to-bottom、next-themes、react-hook-form、zod
- 代码检查：oxlint。格式化：prettier。