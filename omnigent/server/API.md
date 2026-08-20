# Omnigent 服务器 API

四个命名空间：代理管理（`/api/agents`）、对话（`/v1/conversations`）、会话（`/v1/sessions`）以及会话资源（`/v1/sessions/{session_id}/resources`）。

## 兼容性参考

| 命名空间 | 兼容于 | 参考实现 |
|---|---|---|
| 代理管理 (`/api/agents`) | Omnigent（自有） | 无外部参考 — 这是我们自己的 API。 |
| 对话 (`/v1/conversations`) | Omnigent（自有） | 无外部参考。 |
| 会话 (`/v1/sessions`) | Omnigent（自有） | 无外部参考。面向长期运行的代理交互的会话优先 API。请参阅下方“会话 API”部分。 |
| 会话文件资源 (`/v1/sessions/{session_id}/resources/files`) | Omnigent（自有） | 无外部参考。文件归属于其所属会话。 |

---

## 代理管理

### 创建代理

```
POST /api/agents
Content-Type: multipart/form-data

表单部分：
  bundle: <tarball>       必填 — 必须包含 config.yaml，其中需有唯一的
                           name 和可选的 description。该 name 将成为
                           推理请求的 "model"。

服务器在上传时验证 bundle：将其解压到临时目录，解析 config.yaml，
并运行规范验证器。name 和 description 从规范中派生 — 无需单独的表单字段。

201 Created
{
  "id": "ag_abc123",
  "object": "agent",
  "name": "my-agent",
  "description": "...",
  "created_at": 1774118382
}

409 Conflict — name 已存在
400 Bad Request — bundle 无效（tarball 损坏、缺少 config.yaml、
    规范验证失败、缺少 name、路径遍历等）
```

### 列出代理

```
GET /api/agents

查询参数：
  limit (整数，可选，默认：20，最大：1000)
    要返回的代理数量。

  after (字符串，可选)
    向前分页的游标。传递上一个响应中的 `last_id` 以获取下一页。

  before (字符串，可选)
    向后分页的游标。传递上一个响应中的 `first_id` 以获取上一页。

  order (字符串，可选，默认："desc")
    按 `created_at` 排序。可为 "asc" 或 "desc"。

200 OK
{
  "object": "list",
  "data": [
    {"id": "ag_abc123", "object": "agent", "name": "my-agent", ...},
    {"id": "ag_def456", "object": "agent", "name": "other-agent", ...}
  ],
  "first_id": "ag_abc123",
  "last_id": "ag_def456",
  "has_more": false
}
```

`data` 中的条目与创建/获取响应的结构相同。

### 获取代理

```
GET /api/agents/{id}

200 OK — 与创建响应结构相同
404 Not Found
```

### 删除代理

```
DELETE /api/agents/{id}

200 OK
{"id": "ag_abc123", "object": "agent.deleted", "deleted": true}

404 Not Found
```

删除前会取消该代理所有正在进行的响应。

---

## 会话文件资源

上传可在 `input_image` 和 `input_file` 内容类型中通过 `file_id` 引用的文件。文件一旦上传即不可变，并归属于其所属会话。旧的全局 `/v1/files` 端点已移除；客户端必须使用会话资源命名空间。

### 上传文件

```
POST /v1/sessions/{session_id}/resources/files
Content-Type: multipart/form-data

表单部分：
  file: <binary>        必填

201 Created
{
  "id": "file_abc123",
  "object": "session.resource",
  "type": "file",
  "session_id": "conv_abc123",
  "name": "report.pdf",
  "metadata": {
    "filename": "report.pdf",
    "bytes": 214961,
    "created_at": 1774118382
  }
}

400 Bad Request — 缺少文件
404 Not Found — 会话不存在
```

### 列出文件

```
GET /v1/sessions/{session_id}/resources/files

查询参数：
  limit (整数，可选，默认：20，最大：1000)
  after (字符串，可选)
  before (字符串，可选)
  order (字符串，可选，默认："desc")
    按 `created_at` 排序。可为 "asc" 或 "desc"。

200 OK
{
  "object": "list",
  "data": [
    {"id": "file_abc123", "object": "session.resource", "type": "file", ...},
    {"id": "file_def456", "object": "session.resource", "type": "file", ...}
  ],
  "first_id": "file_abc123",
  "last_id": "file_def456",
  "has_more": false
}
```

### 获取文件

```
GET /v1/sessions/{session_id}/resources/files/{id}

200 OK — 与上传响应结构相同
404 Not Found — 会话或文件不存在，包括属于其他会话的文件
```

### 删除文件

```
DELETE /v1/sessions/{session_id}/resources/files/{id}

200 OK
{"id": "file_abc123", "object": "session.resource.deleted", "deleted": true}

404 Not Found
```

### 获取文件内容

```
GET /v1/sessions/{session_id}/resources/files/{id}/content

200 OK
Content-Type: <原始媒体类型>
<二进制内容>

404 Not Found
```

---

## 对话

对话会自动创建。当响应没有 `previous_response_id` 时，服务器会创建一个新对话并将该响应分配给它。当响应具有指向对话中**最新**响应的 `previous_response_id` 时，它会加入该对话。

当 `previous_response_id` 指向**非最新**响应（分叉）时，服务器会创建一个新对话。包括分叉点在内的项目会被复制到新对话中并分配新的响应 ID，新响应也会添加到其中。原始对话保持不变。每个对话始终是线性线程 — 无分支。响应 ID 全局唯一，因此 `previous_response_id` 在跨对话时永远不会产生歧义。

客户端在创建响应时可以选择性地传递对话 ID（必须与 `previous_response_id` 配对）。对话 API 主要用于**检索** — 列出过去的对话、加载消息历史以及查找最新的响应 ID 以继续。

### 列出对话

```
GET /v1/conversations

查询参数：
  limit (整数，可选，默认：20，最大：1000)
    要返回的对话数量。

  after (字符串，可选)
    向前分页的游标。传递上一个响应中的 `last_id`。

  before (字符串，可选)
    向后分页的游标。传递上一个响应中的 `first_id`。

  order (字符串，可选，默认："desc")
    排序方式。可为 "asc" 或 "desc"。

  sort_by (字符串，可选，默认："created_at")
    排序字段。可为 "created_at" 或 "updated_at"。

200 OK
{
  "object": "list",
  "data": [
    {"id": "conv_abc123", "object": "conversation", "title": null, "created_at": ..., "updated_at": ...},
    {"id": "conv_def456", "object": "conversation", "title": "Weather chat", "created_at": ..., "updated_at": ...}
  ],
  "first_id": "conv_abc123",
  "last_id": "conv_def456",
  "has_more": false
}
```

结果默认按 `sort_by` 字段降序排列（最新的在前）。

### 获取对话

```
GET /v1/conversations/{id}

200 OK
{
  "id": "conv_abc123",
  "object": "conversation",
  "title": null,
  "created_at": 1774118382,
  "updated_at": 1774118400
}

404 Not Found
```

### 列出对话项目

```
GET /v1/conversations/{id}/items

查询参数：
  limit (整数，可选，默认：20，最大：1000)
  after (字符串，可选)
  before (字符串，可选)
  order (字符串，可选，默认："asc")
    按对话中的位置排序。可为 "asc"（时间顺序）或 "desc"。

200 OK
{
  "object": "list",
  "data": [
    {"id": "msg_aaa", "response_id": "resp_001", "type": "message",
     "role": "user", "status": "completed", "created_at": 1774118382,
     "content": [{"type": "input_text", "text": "What's the weather?"}]},
    {"id": "msg_bbb", "response_id": "resp_001", "model": "my-agent", "type": "message",
     "role": "assistant", "status": "completed", "created_at": 1774118384,
     "content": [{"type": "output_text", "text": "It's sunny in SF.", "annotations": []}]},
    {"id": "msg_ccc", "response_id": "resp_002", "type": "message",
     "role": "user", "status": "completed", "created_at": 1774118401,
     "content": [{"type": "input_text", "text": "And tomorrow?"}]},
    {"id": "fc_ddd", "response_id": "resp_002", "model": "my-agent", "type": "function_call",
     "status": "completed", "created_at": 1774118403, "name": "get_weather",
     "arguments": "{\"location\": \"SF\", \"date\": \"tomorrow\"}", "call_id": "call_001"},
    {"id": "fco_eee", "response_id": "resp_002", "type": "function_call_output",
     "status": "completed", "created_at": 1774118404,
     "call_id": "call_001", "output": "{\"forecast\": \"rain\", \"high\": 58}"},
    {"id": "msg_fff", "response_id": "resp_002", "model": "my-agent", "type": "message",
     "role": "assistant", "status": "completed", "created_at": 1774118406,
     "content": [{"type": "output_text", "text": "Rain expected, high of 58°F.", "annotations": []}]}
  ],
  "first_id": "msg_aaa",
  "last_id": "msg_fff",
  "has_more": false
}

404 Not Found — 对话不存在
```

项目包括此对话中所有响应累积的所有输入和输出消息、函数调用以及函数调用输出。每个项目都带有 `response_id`，将其链接到产生它的响应。模型产生的项目（助手消息、函数调用、推理）包含标识代理的 `model` 字段。用户消息和函数调用输出没有 `model` — 如有需要，始终可以通过 `response_id` 恢复代理。要继续对话，请将最后一项的 `response_id` 作为 `previous_response_id` 传递。

### 更新对话

```
PATCH /v1/conversations/{id}
Content-Type: application/json

{"title": "Weather chat"}

200 OK
{
  "id": "conv_abc123",
  "object": "conversation",
  "title": "Weather chat",
  "created_at": 1774118382,
  "updated_at": 1774118400
}

404 Not Found
400 Bad Request — 字段无效
```

目前仅 `title`（字符串 | null）可更新。

### 删除对话

```
DELETE /v1/conversations/{id}

200 OK
{"id": "conv_abc123", "object": "conversation.deleted", "deleted": true}

404 Not Found
```

删除对话及其所有关联任务。删除前会取消对话中所有正在进行的任务。

---

## 会话 API (`/v1/sessions`)

面向长期运行的代理交互的会话优先 API。会话是主要资源。任务（响应）是内部实现细节。

会话是对话之上的轻量层：相同的底层存储、相同的项目、相同的实时 SSE 发布器。会话 API 公开四个端点（创建、获取、发布事件、流式传输）以及一组会话范围内的线上事件（请参阅下方“流事件”）。

### 兼容性参考

| 命名空间 | 兼容于 | 备注 |
|---|---|---|
| 会话 (`/v1/sessions`) | Omnigent（自有） | 无外部参考。专为代理原生工作流构建：实时跟踪、排队输入、中断。 |

### 会话生命周期状态

会话始终处于以下状态之一：

```
idle -> running -> idle
                -> waiting -> running -> idle
                -> failed
```

- **idle**：没有代理循环在运行。会话已准备好接受新事件。这是创建时未发布 `initial_items` 时的初始状态，也是轮次结束后的终止状态。
- **running**：代理循环正在积极处理中。会话的 SSE 流正在发出事件。仍然可以发布新事件 — 它们会在当前轮次之后排队，并在下一个迭代检查点被消费。
- **waiting**：代理循环已暂停当前轮次，等待外部信号（后台工具、子代理完成、客户端工具结果）。以 `status: "waiting"` 的 `session.status` 事件形式呈现。当信号到达时，循环恢复（回到 `running`）。
- **failed**：处理过程中发生不可恢复的错误。会话无法接受新事件。

`action_required` 故意**不是**会话状态 — 它存在于任务层（请参阅运行时）。会话模式的 `status` 字段是 `Literal["idle", "running", "waiting", "failed"]`，路由层会以 500（大声失败）拒绝任何其他值。

### 会话对象

`SessionResponse` Pydantic 模型（定义于 `server/schemas.py`）由 JSON `POST /v1/sessions`、`GET /v1/sessions/{id}` 和 `PATCH /v1/sessions/{id}` 返回：

```json
{
  "id": "conv_abc123",
  "agent_id": "ag_abc123",
  "status": "running",
  "created_at": 1234567890,
  "runner_id": "runner_abc123",
  "items": [
    {"id": "msg_aaa", "type": "message", "role": "user", "status": "completed",
     "content": [{"type": "input_text", "text": "Plan my trip"}]}
  ]
}
```

字段：

  id (字符串，必填)
    唯一会话标识符；也是底层对话 ID。以 `conv_` 为前缀。

  agent_id (字符串，必填)
    绑定代理的持久标识符（例如 `"ag_abc123"`）。在代理重命名时保持稳定。会话按 ID 绑定，而非名称 — 不支持名称查找。

  agent_name (字符串，可选)
    绑定代理的人类可读显示名称（例如 `"claude-native-ui"`）。对于 switch 创建的会话范围克隆，这是规范的干净名称，而非克隆行的 `"… (switch ag_…)"` 消歧名称。当会话原地切换到不同代理时（`POST /v1/sessions/{id}/switch-agent`），此值会更改，以便连接的客户端刷新其显示的代理标签。当服务器无法解析代理行时为 `null`。

  status (字符串，必填)
    当前生命周期状态：`"idle"`、`"running"`、`"waiting"` 或 `"failed"`。

  created_at (整数，必填)
    会话创建时的 Unix 时间戳（秒）。

  runner_id (字符串或 null)
    此会话的可变 runner 绑定。在客户端使用 `PATCH /v1/sessions/{id}` 绑定已注册的 runner 之前为 `null`。

  external_session_id (字符串或 null)
    此对话包装的运行时原生会话 ID（例如 `omnigent claude` 会话的 Claude Code 会话 uuid）。由包装桥从底层运行时填充。对于常规仅 AP 对话为 `null`。跨运行时通用 — 每个对话最多一个外部会话。

  model_override (字符串或 null)
    每会话 LLM 模型覆盖，例如 `"claude-opus-4-7"`。`null` 表示没有覆盖生效，绑定代理的规范模型适用。持久化在 `conversations.model_override` 上；通过 `PATCH /v1/sessions/{id}` 设置（也是 REPL 的 `/model` 命令使用的路径），以便 Web 选择器和 TUI 保持同步。

  cost_control_mode_override (字符串或 null)
    每会话成本控制开关：`"on"` 激活规范中配置的成本控制模式，`"off"` 禁用此会话的成本控制，`null` 遵循规范默认值。持久化在 `conversations.cost_control_mode_override` 上；在创建时或通过 `PATCH /v1/sessions/{id}`（Web 的“成本优化”开关）设置，并在轮次开始时由成本控制顾问流水线读取。

  git_branch (字符串或 null)
    会话工作树中检出的 Git 分支，例如 `"feature/login"`。仅在会话创建时带有服务器创建的 git 工作树（创建的 `git` 块）时设置；否则为 `null`。非 null 值驱动会话删除时的“删除本地分支”清理选项。请参阅 `designs/SESSION_GIT_WORKTREE.md`。

  items (数组，默认 `[]`)
    按时间顺序排列的已提交对话项目：用户消息、助手消息、函数调用、函数调用输出、推理。每个项目的结构匹配 `GET /v1/conversations/{id}/items` 模式。

  pending_elicitations (数组，默认 `[]`)
    快照构建时未完成的 `response.elicitation_request` 事件载荷。客户端在冷加载时将其重放为 ApprovalCard 块，因为实时 SSE 流没有重放缓冲区。

  pending_inputs (数组，默认 `[]`)
    快照构建时原生终端（claude-native / codex-native）会话上未消费的 Web 编辑器用户