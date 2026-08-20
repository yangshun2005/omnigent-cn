# PRD：项目（Projects）

- 状态：草稿
- 作者：Serena Ruan
- 相关文档：[`designs/SESSION_PROJECTS_SIDEBAR.md`](./SESSION_PROJECTS_SIDEBAR.md)（v1，基于标签的侧边栏分组）、Issue [#863](https://github.com/omnigent-ai/omnigent/issues/863)、PR [#869](https://github.com/omnigent-ai/omnigent/pull/869)

## 1. 概述

**项目（Project）** 是一个用户定义的容器，用于对相关会话进行分组，并携带所有者私有配置（记忆、上下文、默认工作目录）。它为用户提供了一个超越单个会话的持久“工作区”，这样重复性工作无需每次重新配置，也不会散落在扁平列表中。

本 PRD 界定了**完整愿景**。**v1** 版本已存在（§4）：项目作为保留的 `omni_project` 标签，在侧边栏中分组——这仅涵盖分组功能。其他所有功能（空项目、重命名/重新排序、记忆/上下文/默认值）都需要将项目从*标签*提升为*一级实体*。

有两个决策塑造了整个设计，值得预先说明：
- **项目是所有者私有元数据。** 共享保持**按会话**进行，与现状完全一致；**不存在项目级 ACL**（§9）。
- **记忆和上下文是所有者私有的**，绝不会传递给共享会话的接收者。共享会话在接收者看来是**未分组**的（§9）。

## 2. 摘要——我们支持什么及用户体验影响

按产品方向划分的优先级顺序（从高到低）：

| # | 能力 | 支持？ | 机制 | 用户体验影响 |
|---|---|---|---|---|
| 1 | **创建空项目** | ✅ | 一级 `projects` 表（空项目必需） | 侧边栏中始终可见的**项目**部分；“新建项目”创建一个包含零个会话的项目 |
| 2 | **将会话移入 / 在项目中创建会话** | ✅ | 会话上的 `project_id` 外键 | 会话行菜单“添加到 / 移动 / 从项目中移除”；从项目头部“在此新建会话”，预填其默认值 |
| 3 | **重命名项目** | ✅ | `PATCH /projects/{id}` 更新 `name`（成员不受影响） | 从项目头部内联重命名 |
| 4a | **默认工作目录 / 主机 / 工具链** | ✅（软提示） | 项目上的默认列 | “在此新建会话”预填新聊天对话框；无法满足的提示（主机离线 / 非所有者）被静默丢弃 |
| 4b | **项目记忆**（所有者私有） | ✅ | 数据库支持，限定于项目，与主机无关 | 代理在项目的各会话间积累学习成果；绝不暴露给共享会话的接收者 |
| 4c | **项目上下文**（所有者私有） | ✅ | 附加到项目的精选文档/指令 | 所有者精选的输入为项目中启动的每个会话提供种子 |
| 5 | **项目级共享 / ACL** | ❌ 有意为之 | — | 共享保持**按会话**（现有 ACL）。共享会话在接收者的“与我共享”中显示为**未分组**——无项目、无记忆、无上下文 |
| 可选 | **项目重新排序** | 🔵 可选 | 仅客户端（localStorage，无数据库列） | 侧边栏中拖拽重新排序；锦上添花，非发布必需——见 §7.2 |

**两行模型：**
- 项目 = **所有者私有组织器**，携带默认值 + 记忆 + 上下文。
- 共享 = **仅按会话**；共享会话跨越 ACL 边界，其项目成员关系、记忆和上下文**不会**随之跨越。

## 3. 当前状态（基础）

对当前代码库的探索确立了以下内容，以下所有需求均基于此：

- **会话 = `Conversation`**（`omnigent/entities/conversation.py`）。关键字段：`id`、`title`、`runner_id`、`host_id`、`workspace`（绝对路径，**创建后不可变**）、`git_branch`、`model_override`、`reasoning_effort`、`harness_override`、`cost_control_mode_override`、`labels`、`session_state`、`archived`。
- **会话创建** 通过 `POST /v1/sessions`（`SessionCreateRequest`，`omnigent/server/schemas.py`）进行，包含 `agent_id`、`host_type`（`external` | `managed`）、`host_id`、`workspace`、可选的 `git` worktree 规范以及按会话的覆盖项。用户体验位于 `web/src/shell/NewChatDialog.tsx`。
- **工作目录和主机**：`workspace` 是 `host`（运行 `omnigent host` 的机器，或服务器管理的沙箱）上的路径。在创建时绑定，之后不可变。Git worktree 在创建时可选择启用。
- **当前的记忆/上下文**：仅有 `session_state`（用于策略回调的按会话键值对）和 `session_usage`。**不存在跨会话或项目级记忆**，也没有共享上下文存储。
- **权限**：按 `(user_id, conversation_id)` 行，级别为 read(1)/edit(2)/manage(3)/owner(4)（`omnigent/db/db_models.py`、`omnigent/entities/permission.py`）。`__public__` 哨兵授予公共读取权限。无组织/团队模型。`workspace_id` 是多租户分区键，不是面向用户的分组。
- **项目 v1 已存在**：`conversation_labels` 中的保留标签 `omni_project`；端点 `GET /v1/sessions/projects` 和 `?project=<name>` 过滤；`useProjects()` / `useMoveToProject()` 钩子；侧边栏分组。项目是**隐式**的——一个项目存在当且仅当有非归档会话引用它，当最后一个成员离开时消失。**没有项目行，因此项目不能为空、重命名或携带自己的配置。**

## 4. 关键架构决策：隐式标签 vs. 一级实体

这是基础性决策。除纯分组外的以下所有需求都需要将项目从标签提升为一级实体。

| 能力 | 隐式标签（当前 v1） | 一级实体（本 PRD） |
|---|---|---|
| 会话分组 | ✅ | ✅ |
| 空项目 | ❌（项目 = 其成员） | ✅ |
| 重命名（廉价、安全） | ❌（重写每个成员） | ✅（重命名行） |
| 项目默认值（目录/主机/模型） | ❌ 无处存储 | ✅（项目上的列） |
| 项目记忆/上下文 | ❌ 无处附加 | ✅（指向项目的外键） |
| 需要数据库迁移 | ❌ 无 | ✅ 新表 + 回填 |

**建议：** 先发布 v1（标签）用于分组，然后**提升为一级 `projects` 实体**作为其余功能的基础。
迁移：根据每个所有者的不同 `omni_project` 标签值创建 `projects` 行，将会话指向 `project_id`，并停用该标签。这是一次性的回填，对用户不可见。

建议的模型，全文引用：
- 新的 `projects` 表：`id`、`workspace_id`、`name`、`owner`、`created_at`、`updated_at`，以及 §8 中的配置列。（无 `position` 列——重新排序被推迟且仅限客户端，§7.2。）
- 会话→项目成员关系 = 会话元数据上可空的 `project_id` 外键。`null` = 未归档。外键（优于标签 ID）对于重命名和引用完整性更清晰。
- CRUD 端点：`POST /v1/projects`、`GET /v1/projects`、`PATCH /v1/projects/{id}`、`DELETE /v1/projects/{id}`。

## 5. 优先级 1 — 创建空项目

### 5.1 内容
创建一个包含**零个会话**的项目，然后稍后填充它。

### 5.2 为何需要一级实体
在隐式标签模型下，项目*就是*其成员会话的集合——空项目没有行，因此不存在。支持空项目**需要 §4 中的 `projects` 表**。

### 5.3 用户体验
- 侧边栏始终显示**项目**部分，即使零个项目，这样“先创建空项目再填充”的流程是可发现的（不是隐藏的标签操作）。
- “新建项目”创建一个有名称的空项目（`POST /v1/projects`）。
- **删除：** 删除包含成员的项目会提示——（a）删除项目并取消归档其会话（会话保留）或（b）阻止直到为空。**建议：（a）** 并附带确认。绝不级联删除会话。这取代了 v1 中“归档所有成员以使项目消失”的行为。

### 5.4 为何先发布空项目创建功能

这是正确的第一个切片——不仅因为它是 P1，还因为它是**强制引入一级实体的最小变更**，其他所有功能都可以在此基础上免费构建。空项目在 v1 标签模型下定义上是不可能的（标签项目*就是*其成员），因此“创建空项目”*就是* `projects` 表 + `project_id` 成员列。一旦这些存在，移动/重命名/重新排序/默认值就是在同一模式上的小增量。

因此，阶段 1 恰好是两个模式变更：一个新的 `projects` 表，以及会话元数据行上的 `project_id` 列。配置/记忆/上下文列（§8）**推迟到阶段 2/3**——从一个精简的表开始，使阶段 1 保持小而可逆。

### 5.5 建议的阶段 1 模式

遵循仓库中最近一张表（`scheduled_tasks`，迁移 `z6…`，`omnigent/db/db_models.py`）的约定：`workspace_id` 领先主键，**无数据库外键**（模式规则 R032——关系在应用中强制），通过 `*_user_id` 列进行所有者范围限定，纪元秒时间戳。

```python
class SqlProject(OmnigentBase):
    """一个用户定义的、所有者私有的容器，用于对会话进行分组。"""
    __tablename__ = "projects"

    workspace_id: Mapped[int] = mapped_column(
        BigInteger, primary_key=True, nullable=False,
        server_default="0", default=current_workspace_id,
    )
    # "proj_" 前缀的字符串 id（非 Uuid16），使其读起来与会话 id 类似，
    # 并自然地存在于元数据 String 列中。
    id: Mapped[str] = mapped_column(String(64), primary_key=True)
    name: Mapped[str] = mapped_column(String(256), nullable=False)
    # 所有者标记在行上（如 scheduled_tasks），不是像会话所有权那样从
    # 权限表派生。这里正确正是因为项目没有 ACL 且是所有者私有的（§9）——
    # 参见下面的“所有权归属”说明。在单用户/OSS 模式下为 None。
    user_id: Mapped[str | None] = mapped_column(String(128), nullable=True)
    created_at: Mapped[int] = mapped_column(Integer, nullable=False)
    updated_at: Mapped[int | None] = mapped_column(Integer, nullable=True)
    # 无 `position` 列：排序被推迟，并且添加时将仅是客户端关注点
    # （localStorage），而非服务器状态——见 §7.2。

    __table_args__ = (
        # “列出我的项目”：对 (workspace_id, owner) 进行前缀扫描。服务器
        # 返回稳定顺序（例如 created_at / name）；客户端可以本地重新排序。
        Index("ix_projects_owner", "workspace_id", "user_id", "id"),
        # 按所有者的名称唯一性（§7.1）是存储级检查
        # （`_name_taken`），不是唯一索引——见下表。
    )
```

成员关系是现有元数据表（`SqlConversationMetadata`，`omnigent_conversation_metadata`）上的一个可空列：

```python
# 关联到 projects.id；无数据库外键（规则 R032）。NULL = 未归档。
project_id: Mapped[str | None] = mapped_column(String(64), nullable=True)
# 在 __table_args__ 中 — “列出项目 X 中的会话” + 计数（GROUP BY project_id）：
Index("ix_conversation_metadata_project_id", "workspace_id", "project_id", "id"),
```

**需要签署的列决策：**

| 选择 | 建议 | 理由 / 替代方案 |
|---|---|---|
| `id` 类型 | `String(64)`，`proj_` 前缀 | 读起来像 `conv_…` id 的同类；存在于元数据 String 列中。最新表使用 `Uuid16`——此处为可读性和列对称性而偏离。 |
| 成员位置 | `omnigent_conversation_metadata` 上的 `project_id` | 元数据已包含主机/工作区/运行器；`list_conversations` 可以内联过滤它。 |
| 名称唯一性 | 存储级检查，**无**唯一索引 | 匹配 §7.1；大小写敏感性仍待定（Q3）。阶段 1a 中发布的唯一索引在 `d5e6f7a8b9c0` 中被移除：它从未在单用户模式下成立（NULL 所有者，且 SQL 将 NULL 视为不同），且 `name` 是可变的，因此在每次重命名时都需要维护。并发创建/重命名为同一名称现在可以同时成功。 |
| 所有权 | 行上的 `user_id` **列** | 参见下面的“所有权归属”——有意与会话不同。 |
| 排序 | **无 `position` 列** | 重新排序被推迟且仅限客户端（§7.2）；在证明需要之前不设服务器状态。 |
| 延迟列 | 默认主机/工作区/工具链/模型、记忆/上下文引用 | 在阶段 2/3 中添加，而不是现在。 |

**所有权归属（为何是列，而非权限表）。** 仓库有两种所有权约定，哪种正确取决于实体是否可共享：

- **会话** *没有*所有者列——所有权从 `session_permissions` 派生为 `LEVEL_OWNER` 被授权者（`get_session_owner`、`list_projects(owned_by=...)`）。这是必需的*因为会话是共享的*：所有权只是许多 `(user, level)` 授权中的最顶层。
- **`scheduled_tasks`** ——一个个人、不可共享、无 ACL 的工件——而是将 `user_id` 直接标记在行上（`db_models.py:1298`），索引为 `(workspace_id, user_id, id)`。

项目遵循 `scheduled_tasks` 而非会话，**因为 §9 赋予它们无项目级 ACL**——它们是所有者私有的、单所有者的、从不授予其他人。由于没有 `project_permissions` 表可派生，行上的 `user_id` 是正确且一致的选择。（v1 基于标签的 `list_projects` 仅从 `session_permissions` 派生所有权，因为标签没有自己的行可标记——一级表移除了该约束。）如果 §9 被推翻且项目变得可共享，我们将移除该列并从 `project_permissions` ACL 派生所有权，镜像会话的做法。

**迁移（镜像 `z6…`）：** `op.create_table("projects", …)` 包含两个索引；`op.add_column("omnigent_conversation_metadata", project_id)` 及其索引。**空项目支持不需要回填**——现有会话保持 `project_id = NULL`（未归档）。`omni_project`-标签 → `project_id` 的回填是一个**单独的、后续的**步骤（仅在迁移 v1 标签项目时），保持在此迁移之外，使阶段 1 保持干净且可逆。

## 6. 优先级 2 — 将会话移入 / 在项目中创建会话

### 6.1 内容
将现有会话移入（或移出）项目，并启动已归档到项目中的新会话。

### 6.2 用户体验——会话如何加入项目

我们刻意**不**在通用新聊天对话框中添加项目选择器。该对话框已经很密集（代理、主机、工作区、git、模型、努力程度、权限模式）；选择器会使最常用的“直接开始聊天”流程复杂化。会话改为从项目界面加入项目：

| 路径 | 行为 |
|---|---|
| **在项目内新建会话**（主要） | 从项目头部，“在此新建会话”打开新聊天对话框，项目已预设，其默认值（主机/工作区/工具链——§8）已预填。这就是“在项目中创建”发生的地方。 |
| **创建后**（会话行菜单） | “添加到 / 更改 / 从项目中移除”子菜单，`PATCH /v1/sessions/{id}`——用于重新组织现有会话。 |

- “移入/移出会话” = 更新 `project_id`。移为 `null` = 未归档。
- 成员关系是**所有者**的私有元数据（见 §9）：会话的项目限定于其所有者，不会传递给其他查看者。

### 6.3 侧边栏与导航
- 可折叠的项目部分，按项目计数（通过 `GET /v1/sessions/projects` 服务器权威，而非已加载页面）。
- 部分优先级，最高者胜出：**已归档 > 已固定 > 项目 > 聊天**（来自 v1 设计 §7）。确认这在向一级实体迁移后仍然成立。
- 过滤：`GET /v1/sessions?project=<id>`，包括未归档。
- 分页正确性：服务器 `GROUP BY` 的计数；展开时获取项目的完整成员列表（v1 设计 §8）。

## 7. 优先级 3 — 重命名项目

- 一级实体使得这成为对 `name` 的单个 `PATCH /v1/projects/{id}`——成员不受影响