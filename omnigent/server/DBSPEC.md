# 数据库 Schema 设计

本文档涵盖四个核心表：`agents`、`files`、`conversations`、`conversation_items`。它们是更大 Schema 的一部分——总共 17 个表，还包括对话标签、评论、策略、会话权限、对话元数据、项目、主机、用户和计划任务。没有模型设置显式 Schema，因此每个表都位于默认 Schema 中。

Schema 由 `alembic/` 中的 Alembic 迁移管理。SQLAlchemy 模型位于 `omnigent/db/db_models.py`，它是完整表列表的权威来源。

早期设计中存在一个 `tasks` 表——用于基于 DBOS 的工作流执行，通过 `try_deliver`/`close_inbox` 引导握手，需要与 `conversation_items` 保持事务原子性。它从未被生产代码填充，并在迁移 `b9c1d2e3f4a5_drop_tasks_table` 中被删除；DBOS 本身也已作为依赖项被移除。当前权威的轮次/引导状态保存在运行器进程的内存中（`omnigent/runner/app.py` 中的 `_active_turns`、`_session_message_buffers`），并且从不写入数据库。仅持久化一个粗略的镜像——`omnigent_conversation_metadata.live_status` / `pending_elicitation_count`，由中继通过 `session_live_state.persist_live_status` 写入，以便任何副本都能渲染会话状态。

---

## agents

| 列名 | 类型 | 说明 |
|---|---|---|
| id | String(64) 主键 | "ag_" + uuid4().hex |
| created_at | Integer 非空 | Unix 纪元秒数 |
| name | String(256) 唯一 非空 | 在推理请求中用作 `model` |
| description | Text | 可空 |

**索引：** `uq_agents_name`（name 唯一），`ix_agents_created_at`

---

## files

| 列名 | 类型 | 说明 |
|---|---|---|
| id | String(64) 主键 | "file_" + uuid4().hex |
| created_at | Integer 非空 | |
| filename | String(512) 非空 | 原始文件名 |
| bytes | Integer 非空 | 文件大小 |
| content_type | String(256) | MIME 类型，可空 |

**索引：** `ix_files_created_at`

---

## conversations

| 列名 | 类型 | 说明 |
|---|---|---|
| id | String(64) 主键 | "conv_" + uuid4().hex |
| created_at | Integer 非空 | |
| title | Text | 可空，用户可设置的对话标题 |

**索引：** `ix_conversations_archived_updated`（支持默认侧边栏列表）

---

## tasks（已移除）

在迁移 `b9c1d2e3f4a5_drop_tasks_table` 中被删除——参见本文档顶部的说明。`conversation_items.response_id` 仍然作为普通的轮次/响应分组 ID 存在（由 harness 或应用生成；见下文）；它不再引用任何表。

---

## conversation_items

对话项——消息、函数调用、函数调用输出、推理等。使用带有 `type` 判别器和 JSON `data` 数据块的单表来存储类型特定字段。

| 列名 | 类型 | 说明 |
|---|---|---|
| id | String(64) 主键 | 按类型添加前缀：msg_、fc_、fco_、rs_ |
| conversation_id | String(64) 非空 | 引用 conversations.id（按约定——无数据库外键；参见外键策略） |
| response_id | String(64) 非空 | 轮次/响应分组 ID（由 harness 或应用生成）；自 `tasks` 表删除后无匹配表 |
| created_at | Integer 非空 | |
| status | String(32) 非空 | 默认 "completed" |
| position | Integer 非空 | 对话内的排序 |
| type | String(32) 非空 | message、function_call、function_call_output、reasoning |
| data | Text 非空 | JSON 数据块——类型特定字段（见下文） |
| search_text | Text 非空 | 为全文搜索提取的纯文本（见下文） |
| created_by | String(128) | 可空——创建该条目的人类操作者身份；代理/工具/系统条目为 `None` |

**索引：** `ix_conversation_items_conversation_id_position`（复合），`ix_conversation_items_response_id`

### 按类型划分的 data 列

**message：** `{"role": "user", "content": [{"type": "input_text", "text": "..."}]}`

**function_call：** `{"name": "get_weather", "arguments": "{...}", "call_id": "call_001"}`

**function_call_output：** `{"call_id": "call_001", "output": "{...}"}`

**reasoning：** `{"summary": [...], "content": null, "encrypted_content": null}`

---

## 设计决策

### 外键策略

Schema 中没有任何数据库强制的外键。迁移 `p1a2b3c4d5e6_remove_all_fks` 删除了所有外键约束（根据内部数据库标准规则 R032，该规则禁止数据库强制外键）；应用完全负责级联删除和引用清理。`conversation_items.conversation_id` 仅按约定引用 `conversations.id`。

因此，删除顺序是显式的应用代码职责。`ConversationStore.delete_conversation` 收集对话的完整子树，然后在一个事务中删除 FTS 行、条目和标签，最后删除对话行本身——先子后父。第二个事务随后清理 Omnigent 侧的行：评论、策略、会话权限、对话元数据和会话级代理。该事务在对话已被删除后运行，并且是尽力而为的——如果失败，孤立的 Omnigent 行会存在于一个已不存在的对话中。不要因为假设数据库级联覆盖了这些清理逻辑而移除任何清理代码；实际上并没有级联。

`conversation_items.response_id` 不引用任何表——它是一个轮次/响应分组 ID（参见上面的 `tasks（已移除）` 说明），自 `tasks` 表删除后没有支撑表。

### 带 JSON 数据列的单 conversation_items 表

我们从不按条目内部字段进行过滤——所有查询都基于 conversation_id、response_id 或 position。通过 `type` + JSON 的判别联合比按条目类型分表更简单，并且可以扩展到未来的条目类型（压缩、mcp_tool_call 等），而无需修改 Schema。

### 用于条目排序的 position

应用管理的整数，从 `conversations.next_position` 计数器分配，在与 INSERT 相同的事务中在 `_lock_conversation` 下读取并递增（一次性的 `MAX(position)` 扫描为在计数器存在之前创建的对话回填计数器）。保证每个对话内严格、无间隙的排序。

为何不采用其他方案：
- **自增：** 是全局的，不是按对话的——会在不同对话之间产生间隙和任意数字。
- **时间戳：** 当多个条目在一个事务中插入时（例如批量追加），可能产生并列。
- **可排序时间 ID（ULID/UUIDv7）：** 我们的类型前缀 ID（`msg_`、`fc_`）破坏了字典序排序。
- **读取时计算**（`ROW_NUMBER()`）：读取较慢，使游标分页变得复杂。

在 `ConversationStore.append()` 已持有的对话行锁下，分配是 O(1) 的，因此不会产生额外成本。游标分页很简洁：`WHERE conversation_id = ? AND position > ?`。

### 使用 TEXT 存储 JSON，使用 Integer 存储布尔值

可跨 SQLite 和 PostgreSQL 移植。应用层使用 json.loads/json.dumps。SQLite 在内部将 Boolean 存储为 INTEGER，因此使用 Integer(0/1) 可以避免 ORM 强制转换的差异。

### agent（模型）存在于数据块中，而非作为列

`agent`/`model` 字段已经是 JSON `data` 数据块中类型特定的字段，适用于需要它的条目类型（助手消息、函数调用、推理）。没有查询按模型过滤 conversation_items，因此顶层列将是冗余的。

### 对话条目的全文搜索

搜索需要在单个对话内以及跨所有对话中工作。可搜索内容位于 JSON `data` 数据块内部，因此我们在写入时将其提取到专用的 `search_text` 列中，并为该列建立索引以进行 FTS。

#### search_text 提取

由 `ConversationStore.append()` 在插入前填充。按条目类型的提取方式：

- **message：** 连接 `content` 数组中的所有 `text` 值（input_text、output_text 条目）
- **function_call：** `"{name} {arguments}"`——函数名及其参数
- **function_call_output：** `output` 值
- **reasoning：** 连接 `summary` 数组中的所有 `text` 值

这是一个共享代码路径——两个后端都填充相同的 `search_text` 列。

#### 后端特定索引

**PostgreSQL — tsvector + GIN 索引：**

```sql
ALTER TABLE conversation_items
  ADD COLUMN search_vector tsvector
  GENERATED ALWAYS AS (to_tsvector('english', search_text)) STORED;

CREATE INDEX ix_conversation_items_search
  ON conversation_items USING GIN (search_vector);
```

查询使用 `tsquery`：
```sql
SELECT * FROM conversation_items
WHERE conversation_id = :conv_id
  AND search_vector @@ plainto_tsquery('english', :query)
ORDER BY ts_rank(search_vector, plainto_tsquery('english', :query)) DESC;
```

**SQLite — FTS5 虚拟表：**

```sql
CREATE VIRTUAL TABLE conversation_items_fts USING fts5(
  search_text,
  content='conversation_items',
  content_rowid='rowid'
);
```

通过针对 conversation_items 的 INSERT/DELETE 触发器保持同步。查询使用 `MATCH`：
```sql
SELECT ci.* FROM conversation_items ci
JOIN conversation_items_fts fts ON ci.rowid = fts.rowid
WHERE ci.conversation_id = :conv_id
  AND fts.search_text MATCH :query
ORDER BY fts.rank;
```

#### 存储层抽象

`ConversationStore` 暴露一个单一的 `search()` 方法：

```python
def search(
    self,
    query: str,
    conversation_id: str | None = None,
    limit: int = 20,
) -> list[ConversationItem]:
```

SQLAlchemy 存储实现在初始化时检测后端（`engine.dialect.name`）并分派到相应的查询。调用者永远不知道底层运行的是哪个 FTS 引擎。

在 Postgres 上，`search_vector` 生成列是自动的——除了填充 `search_text` 外，无需额外的写入时工作。在 SQLite 上，FTS5 虚拟表及其同步触发器在 `ConversationBase.metadata.create_all()` 期间（conversations 表位于 Conversation 基类上）通过 `after_create` DDL 事件监听器创建。

---

## 存储方法 → 数据库操作映射

`TaskStore` 与 `tasks` 表一起被移除。轮次生命周期（开始、引导/注入、取消、状态）目前是运行器拥有的内存状态——参见 `omnigent/runner/app.py` 中的 `_active_turns` / `_session_message_buffers` / `_check_and_start_next_turn`；这些都不是数据库操作。

### ConversationStore

| 方法 | 数据库操作 |
|---|---|
| `create_conversation()` | INSERT INTO conversations |
| `get_conversation_id(response_id)` | SELECT conversation_id FROM conversation_items WHERE response_id = ? LIMIT 1 |
| `get_latest_response_id(conversation_id)` | SELECT response_id FROM conversation_items WHERE conversation_id = ? ORDER BY position DESC LIMIT 1 |
| `search_messages(conversation_id, after, ...)` | SELECT FROM conversation_items WHERE conversation_id = ? [AND position > ?] ORDER BY position LIMIT ? |
| `append(conversation_id, messages)` | **事务：** 锁定对话，从 `next_position` 分配；INSERT conversation_items（使用从 data 中提取的 search_text），并递增 position |
| `search(query, conversation_id?, limit)` | 针对 search_vector（Postgres）或 conversation_items_fts（SQLite）的 FTS 查询，可选择限定在某个对话内 |

### API 级别（不在运行时存储中）

| 操作 | 数据库操作 |
|---|---|
| 列出对话 | SELECT FROM conversations ORDER BY created_at，使用游标分页 |
| 删除对话 | 取消运行器上任何进行中的轮次，DELETE conversation_items，DELETE conversation |
| 列出代理 | SELECT FROM agents ORDER BY created_at，使用游标分页 |
| 删除代理 | `AgentStore.delete` → DELETE FROM agents。目前没有 API 端点暴露此功能；会话级代理行由 `delete_conversation` 移除 |
| CRUD 文件 | 待定——可能由制品存储而非数据库支持 |

---

## 基于游标的分页

所有列表端点使用相同的模式。对于排序列（agents/files/conversations 使用 created_at，conversation_items 使用 position）：

```
after 游标：  WHERE sort_col > (SELECT sort_col FROM table WHERE id = :after_id)
before 游标： WHERE sort_col < (SELECT sort_col FROM table WHERE id = :before_id)
order "asc"：  ORDER BY sort_col ASC LIMIT :limit + 1
order "desc"： ORDER BY sort_col DESC LIMIT :limit + 1
```

获取 `limit + 1` 行。如果返回的行数超过 `limit`，则设置 `has_more = true` 并丢弃多余的行。`first_id` / `last_id` 取自返回的页面。