# 委托认证 — 设备授权许可 (RFC 8628)

> **已实现。**
>
> 一种通用的、与客户端无关的委托登录机制。Slack 是第一个使用者
> (`integrations/slack/`)，但服务端不包含任何 Slack 特定概念——请求应用
> 使用 RFC 8628 `client_id`（一个公共字符串，如 `"slack"`；仅用于展示/审计）来标识自身。
> 默认情况下它是一个公共 OAuth 客户端（无客户端密钥），并带有一个**可选的**
> 共享密钥（`OMNIGENT_DEVICE_CLIENT_SECRET`），设置后将对客户端端点进行门控——
> 详见下文的反钓鱼缓解措施。
>
> 服务端：`omnigent/server/routes/device_auth.py`（端点 + 其拥有的
> `mint_delegated_token` / `DELEGATED_SCOPE`）、
> `omnigent/server/device_grant_store.py`、`SqlDeviceGrant` +
> `device_grants` 迁移（`d1e2f3a4b5c6`），以及 `omnigent/server/auth.py`
> 中的作用域和撤销强制（`delegated_path_allowed`、
> `set_grant_revocation_check`）。在 `omnigent/server/app.py` 中接入，
> 通过 `OMNIGENT_DEVICE_GRANT_ENABLED` **选择启用且默认关闭**
> （除非其为真值，否则 `/oauth/*` 路由不会挂载），并且仅在
> **accounts** 模式下（OIDC 通过 cli-ticket 流程将登录委托给 IdP，
> 且从不挂载这些路由）。
> Slack：`integrations/slack/src/omnigent_slack/oauth.py`、
> `tokens.py`（Fernet 加密的 `oauth_tokens`）、`auth_manager.py`，以及
> `omnigent.py` 中的 bearer/refresh 接线（`ClientAuth`、
> 按 `(server,user)` 的池）。登录已整合到 `/omnigent` 设置
> 模态框中；`/omnigent logout` 执行撤销 + 清除。
>
> **认证模式选择（Slack）。** 机器人探测服务器的模式
> （`oauth.probe_auth_mode` → `GET /v1/me`，与 CLI 一致）并选择
> 流程：**accounts → 此设备授权**；**oidc → 服务器的
> cli-login 票据流程**（`/auth/cli-login` + `/auth/cli-poll`），
> 用户在该流程中于 IdP 登录，机器人存储服务器的会话
> JWT（无设备授权，无刷新令牌）。两者都通过一个
> `oauth.PendingLogin` 形状呈现，因此设置/认证管理器代码与流程无关。
> **不支持 header/proxy 模式**——该模式下服务器不铸造
> 令牌，也不挂载设备授权/cli-login 路由器
> （`app.py`：设备认证仅限 `oidc`/`accounts`），因此 `start_login`
> 会抛出明确错误，而不是发起一个服务器会返回 404 的请求。
>
> 测试：`tests/server/test_device_auth.py`，以及 Slack 的
> `test_oauth.py` / `test_tokens.py` / `test_client_auth.py` /
> `test_auth_manager.py`。

## 问题

Slack 集成（`integrations/slack/`）是一个独立的 Socket-Mode
进程，通过 HTTP + SSE 调用每个用户的 Omnigent 服务器
（`OmnigentClient` / `OmnigentClientPool`）。每个 Slack 用户的轮次必须
**以该用户自身的认证身份**到达 Omnigent 服务器——这样
服务器才能界定权限并审计谁做了什么——**而 Slack
进程绝不处理用户的 Omnigent 凭据**。未认证的
客户端只能访问禁用认证的服务器，并且会呈现一个服务器无法区分
每个用户的共享匿名身份。

## 拓扑与信任

```
  omnigent 服务器   <->   slack socket 服务器   <->   slack.com   <->   用户
  (认证 + 资源              (OAuth 客户端 /             (传输)        (浏览器 =
   服务器)                   "设备")                                   资源所有者)
```

Slack 在用户和 socket 服务器之间中继所有消息，因此 **任何
Omnigent 凭据都不得经过 Slack**。用户在其自己的浏览器中
直接针对 Omnigent 服务器进行认证，带外进行。这正是
**OAuth 2.0 设备授权许可（RFC 8628）** 的形态：一个无法承载浏览器的设备
获取代码，用户带外批准，设备轮询获取令牌。

角色映射：

| RFC 8628 角色            | 此处                                            |
|--------------------------|-------------------------------------------------|
| 授权服务器     | Omnigent 服务器（`/oauth/device/*`、`/oauth/token`） |
| 资源服务器          | Omnigent 服务器（现有 `/v1/**` API）        |
| 客户端 / "设备"        | Slack socket 服务器                             |
| 资源所有者           | Slack 用户，在其浏览器中认证 |
| 带外通道      | Slack（仅传递验证链接）     |

## 共享基础（复用，而非重建）

设备授权构建在现有服务器原语之上：

- **原子性单次使用令牌兑换** — `SqlAlchemyAccountStore.redeem_token`
  使用 `UPDATE … WHERE redeemed_at IS NULL` + 行计数，使得并发下
  最多只有一个调用者成功（`accounts_store.py`）。授权存储遵循
  相同的模式。
- **会话 JWT 铸造** — `mint_session_token(user_id, secret, ttl, provider)`
  （`oidc.py`），HS256，包含 `sub`/`iat`/`exp`/`provider`。
- **Bearer 验证** — `UnifiedAuthProvider._check_cookie` 接受
  `Authorization: Bearer <jwt>` 并验证相同的声明结构
  （`auth.py`）。委托访问令牌通过此路径验证，无需修改。
- **accounts 模式下的浏览器同意** — `accounts` 提供方
  通过其会话 cookie 建立浏览器身份；同意页面在其后运行。
  （这就是授权仅在 accounts 模式下挂载的原因——见
  下方的挂载限制。）
- **开放重定向加固** — `_sanitize_return_to`（`routes/auth.py`）保护
  登录后跳回同意页面的过程。

## 设计决策（已商定）

1. **默认公共，可选客户端密钥。** 基线边界是
   客户端持有的秘密 `device_code`、临时验证链接，以及经过认证的浏览器内同意；
   发起按 IP 限流，且在没有真实用户批准前不授予任何内容。在此之上，
   在服务器上设置 `OMNIGENT_DEVICE_CLIENT_SECRET` 将**面向客户端的**
   端点（authorize / token / revoke）门控在一个共享密钥头之后
   （`X-Omnigent-Client-Secret`，常量时间比较），因此
   只有授权客户端才能驱动该流程。**浏览器**端点
   （consent GET / approve / deny）永不受其门控——用户的浏览器
   不持有该密钥；其信任基于会话 cookie + Origin 检查。
   未设置 ⇒ 端点保持公共（向后兼容）。将密钥交付给
   Slack 客户端是安全的，因为其目标是**固定的运维配置**
   （`OMNIGENT_SERVER_URL`），而非用户提供的 URL，因此该密钥只会
   传送到受信任的服务器。
2. **刷新令牌** — 短期访问令牌（≤ 1 小时）加上轮换的、
   可撤销的刷新令牌，绝对授权生命周期为 30 天。Slack
   服务器静默刷新；被盗的访问令牌会快速过期，授权
   可以集中终止或自行到期。

## 流程

```
 1. Slack 用户针对 accounts 模式服务器打开 `/omnigent` 设置
       模态框；模态框检测到需要认证并启动
       设备流程（没有单独的登录命令）。

 2. Slack 服务器 ─ POST /oauth/device/authorize ─────────────▶ Omnigent
       body: { client_id }        # 公共应用名称，例如 "slack"
    Omnigent ─────────────────────────────────────────────────▶ Slack 服务器
       { device_code,            # 秘密，仅由 SLACK 服务器持有
         user_code,              # 简短、人类可读
         verification_uri,       # 例如 https://srv/oauth/device
         verification_uri_complete,   # verification_uri?user_code=XYZ
         expires_in: 600, interval: 5 }

 3. Slack 服务器在设置模态框中显示验证链接（verification_uri_complete，
       代码已预填，一键访问）（仅发起者），
       同时显示 user_code 以便用户确认匹配。
       device_code 不包含在内——它永远不会离开服务器对。

 4. 用户点击 → Omnigent 同意页面（verification_uri）。
       该页面要求为此流程启动登录：如果浏览器的
       会话早于授权（session iat < grant.created_at），它会
       通过登录页面以 ?reauth=1 跳转——即使对于已登录用户
       也会强制重新输入密码——然后返回此处。
       重新认证后，页面显示："<client_id> 正在请求
       在此 Omnigent 服务器上以您的身份（alice@example.com）执行操作。
       [批准] [拒绝]" 以及仅批准自行启动登录的警告。
       强制重新认证意味着授权不能通过用户未亲自启动的
       链接上的一个反射性点击被批准（见威胁 #2）。

 5. 用户批准 → 授权绑定到已认证身份
       （alice@…）。client_id 仅记录用于展示/审计，绝不作为
       授权密钥。

 6. Slack 服务器轮询 ─ POST /oauth/token ──────────────────▶ Omnigent
       grant_type=urn:ietf:params:oauth:grant-type:device_code
       { device_code }
    响应：400 authorization_pending | 429 slow_down |
               400 expired_token | 400 access_denied |
               400 invalid_grant |
               200 { access_token, refresh_token, expires_in, token_type }

 7. Slack 服务器存储  (team_id, slack_user_id, server_url)
       → { access_token, refresh_token }  静态加密，
       并在该用户之后每个请求上附加
       Authorization: Bearer <access_token>。

 8. 在 401 / 接近过期时：POST /oauth/token grant_type=refresh_token →
       新的 access + 轮换的 refresh。刷新失败时（已撤销/过期）：
       丢弃令牌并在设置模态框中重新提示登录。
```

Slack 的 `(team_id, slack_user_id)` → 身份映射完全位于
Slack 侧（步骤 7）。服务器端授权与客户端无关：它
只知道 RFC 8628 `client_id` 和批准它的 Omnigent 身份。

## 服务端变更

### 路由器 `omnigent/server/routes/device_auth.py`

仅在 **`OMNIGENT_DEVICE_GRANT_ENABLED` 为真值**时在 `app.py` 中挂载
（选择启用，**默认关闭**——否则 `/oauth/*` 路由不存在），并且
**仅在 `accounts` 模式下**（OIDC 通过 cli-ticket 流程将登录委托给 IdP，
且从不挂载这些路由；header 模式没有服务器可铸造的
身份——见 `create_device_auth_router`，它为任何其他来源构造时会抛出异常）。
`device_grants` 表由迁移无条件创建，无论该标志如何；只有路由器
挂载被门控。此路由器**拥有** `mint_delegated_token` 和
`DELEGATED_SCOPE`。

- `POST /oauth/device/authorize` — **公共**（限流）。生成
  高熵 `device_code`（`secrets.token_urlsafe`，以**哈希**存储）、
  短 `user_code`、`expires_in`、`interval`。持久化一个仅携带
  公共 `client_id` 的 `pending` 授权。返回 RFC 8628 authorize
  响应。机会性地清理过期授权（无调度器）。
- `GET /oauth/device` — 同意页面（`verification_uri`）。通过
  活动提供方要求浏览器身份；如果未认证，则通过
  提供方的正常登录跳转并返回此处（`_sanitize_return_to`）。
  从 `verification_uri_complete` 预填 `user_code`。
- `POST /oauth/device/approve` / `POST /oauth/device/deny` — 已认证的
  浏览器操作，由 `_require_browser_origin` 进行 CSRF 门控（拒绝
  缺失 Origin）。`approve` 将授权绑定到已认证的 `user_id`（`sub`）、
  盖上 `approved_at` 时间戳（绝对生命周期时钟），并将状态翻转为
  `approved`；`deny` 翻转为 `denied`。
- `POST /oauth/token`：
  - `grant_type=…:device_code` — 按哈希后的 `device_code` 查找；返回
    `authorization_pending` / `slow_down`（间隔强制）/
    `expired_token` / `access_denied` / `invalid_grant`，或在批准时铸造
    **访问令牌**（`mint_delegated_token`，TTL ≤ 1 小时）+ **刷新令牌**并
    返回。单次使用：原子性的 `approved → redeemed` 转换意味着
    device_code 不能被兑换两次。
  - `grant_type=refresh_token` — 针对存储的哈希验证提交的刷新令牌，
    **轮换**它（签发新的，使旧的失效），铸造新的
    访问令牌。拒绝超过 30 天绝对生命周期的轮换
    （`expired_token`）。**重用检测**：提交已轮换的
    刷新令牌会撤销整个授权（令牌被盗信号）。
- `POST /oauth/revoke` — 撤销授权：置空刷新令牌，标记为已撤销
  （然后 `grant_id` 在黑名单检查中读作已撤销）。接受
  `refresh_token`，或回退到调用者自身 bearer 上的 `grant_id`，
  使得仅持有访问令牌的客户端也能登出。幂等。
  支持 `/omnigent logout`。

### 新存储 `omnigent/server/device_grant_store.py`

仿照 `SqlAlchemyAccountStore` 建模——工作区作用域、秘密以哈希存储、
原子性单次使用兑换、`purge_expired`。新表 `device_grants`：

| 列               | 说明                                              |
|----------------------|----------------------------------------------------|
| `id`（授权 id）      | 与 `workspace_id` 组成主键                             |
| `device_code_hash`   | device_code 的 HMAC/SHA-256；绝不存储原始值   |
| `user_code`          | 用户显示/输入的短代码                 |
| `client_id`          | RFC 8628 客户端 id——请求应用（例如 `slack`）；展示 + 审计 |
| `status`             | `pending` / `approved` / `denied` / `redeemed` / `revoked` |
| `user_id`            | 绑定的 Omnigent 身份，批准时设置           |
| `refresh_token_hash` / `prev_refresh_token_hash` | 当前 + 先前摘要（轮换 + 重用检测） |
| `created_at` / `expires_at` / `approved_at` / `last_polled_at` | TTL、绝对生命周期时钟、`slow_down` 计时 |

### 令牌声明与验证（`auth.py`、`device_auth.py`）

委托访问令牌（由 `mint_delegated_token` 铸造）保持现有的
HS256 结构（因此 `_check_cookie` 接受它们）加上四个仅委托的声明：

- `act` — 来源，RFC 8693 风格：`{ "client_id": "slack" }`，命名
  获取授权的应用，使每个委托操作都可归属于它。
- `scope` — 设置为 `DELEGATED_SCOPE`（`"sessions"`）。认证层的
  故障关闭白名单 `delegated_path_allowed` 将携带此作用域的令牌
  限制为 `/health`、`/v1/agents`、`/v1/hosts`、`/v1/sessions`、
  `/v1/runners`、`/oauth/token`、`/oauth/revoke`（精确或 `prefix/…`）；
  其他所有内容——包括管理员/用户管理（`/auth/users*`、邀请、
  设置）——均被拒绝。
- `grant_id` — 在**每个**委托令牌请求上针对已撤销授权黑名单
  （`is_revoked`，通过 `set_grant_revocation_check` 接入）检查，
  因此撤销授权会立即终止令牌。携带 `grant_id` 的委托令牌
  跳过凭据缓存（它们在缓存写入前返回），
  保持每请求撤销检查的诚实性，而不使普通
  （非委托）会话有状态。故障关闭：未知的 `grant_id` 读作
  已撤销。
- `jti` — 用于审计/日志关联的唯一令牌 id（非撤销密钥；
  撤销是授权作用域的，而非每令牌）。

## Slack 侧变更

- **`oauth.py`** — 设备授权 → 发布临时链接 → 轮询令牌
  端点（遵循 `interval` / `slow_down`）→ 存储令牌。
- **`omnigent.py`** — 按 `(server_url, slack_user_id)` 附加
  `Authorization: Bearer`；在 401 时刷新一次并重试；刷新
  失败时，显示重新登录提示。`OmnigentClientPool` 以
  `(server_url, slack_user_id)` 而非仅 `server_url` 为键对客户端进行键控。
- **`store.py`** — 新 `oauth_tokens` 表 `(team_id, user_id, server