# Codex 服务器 API

Codex 特定路由及行为，构建于主 [Omnigent 服务器 API](API.md) 之上。

## Codex 目标

Codex 原生会话将 Codex 应用服务器持久化的线程目标作为实时子资源暴露。目标状态不会镜像到 Omnigent 标签或会话行中；服务器验证会话访问权限，并将通用目标控制事件转发给绑定的运行器，由运行器调用 Codex 应用服务器（`thread/goal/get`、`thread/goal/set` 或 `thread/goal/clear`）。暂停/恢复使用仅包含 `status` 字段的 Codex `thread/goal/set`。如果当前没有注册运行器，服务器首先尝试唤醒会话现有的主机/工作区绑定，并在重试目标控制之前初始化重新启动的运行器。调用者不能通过这些路由选择新的主机或工作区。

所有路由仅对带有 `omnigent.wrapper=codex-native-ui` 标记的会话有效。

```
GET /v1/sessions/{session_id}/codex_goal
```

认证：对会话具有读取权限。如果会话的运行器离线且服务器必须重新启动存储的主机绑定，则执行该唤醒副作用需要编辑权限。

200 OK：

```
{
  "goal": {
    "thread_id": "thr_123",
    "objective": "Finish the migration and keep tests green",
    "status": "active",
    "token_budget": 40000,
    "tokens_used": 1200,
    "time_used_seconds": 180,
    "created_at": 1776272400,
    "updated_at": 1776272460
  }
}
```

当 Codex 报告没有持久化目标时，`goal` 为 `null`。如果应用服务器响应中省略了 `created_at` 和 `updated_at`，则它们可能为 `null`。`status` 按 Codex 报告的原样转发；Omnigent 不会重命名或规范化生命周期状态。

```
PUT /v1/sessions/{session_id}/codex_goal
Content-Type: application/json

{
  "objective": "Finish the migration and keep tests green",
  "token_budget": 40000,
  "status": "active"
}
```

认证：对会话具有编辑权限。

请求体：

  objective（字符串，必填）
    目标目标。服务器会去除首尾空格；必须非空且最多 4000 个字符，与 Codex 应用服务器一致。

  token_budget（整数或 null，可选）
    正数令牌预算，作为 `tokenBudget` 转发给 Codex。显式 `null` 清除 Codex 令牌预算。省略该字段则转发的应用服务器请求中不包含预算字段。

  status（字符串或 null，可选）
    `active` 启动或恢复目标。`paused` 将目标存储为暂停状态。省略该字段则保留 Codex 当前的声明周期状态。

200 OK - 与 `GET` 相同的 `{"goal": ...}` 结构。

```
PATCH /v1/sessions/{session_id}/codex_goal/status
Content-Type: application/json

{
  "status": "paused"
}
```

认证：对会话具有编辑权限。

请求体：

  status（字符串，必填）
    `paused` 暂停活动目标。`active` 恢复已暂停、受阻或受用量限制的目标。Codex 可能报告其他生命周期状态（`blocked`、`usageLimited`、`budgetLimited`、`complete`），但这些是 Codex 拥有的状态，而非单独的用户操作。

200 OK - 与 `GET` 相同的 `{"goal": ...}` 结构。

```
DELETE /v1/sessions/{session_id}/codex_goal
```

认证：对会话具有编辑权限。

200 OK：

```
{"cleared": true}
```

失败模式：

  400 错误请求
    会话不是 Codex 原生会话，目标为空白，或 token_budget 不是正数 / 为 null。

  404 未找到
    不存在具有该 ID 的会话。

  403 禁止
    调用者可以读取会话，但无法重新启动离线的、绑定主机的运行器。

  503 服务不可用
    没有活动运行器可以访问已加载的 Codex 桥接，会话没有可重新启动的可用绑定主机，运行器拒绝目标控制，或运行器返回格式错误的目标载荷。