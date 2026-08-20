# 无密钥凭据代理

> **已实现。** 配置面：`os_env.sandbox.credential_proxy`。
> 代码：`omnigent/inner/credential_proxy.py`、
> `omnigent/inner/egress/proxy.py`、`omnigent/spec/parser.py`。

## 问题

沙箱中的工具通常需要向外部主机进行身份验证——例如 `gh api`、`git clone https://github.com/...`、Bearer 令牌 SaaS API。简单粗暴的做法是将真实令牌注入沙箱环境（或沙箱可读取的配置文件中）。这在很大程度上削弱了沙箱的意义：代理运行的任何代码——包括因获取网页中的提示注入载荷或恶意依赖而被诱骗运行的代码——都可以从 `os.environ` / `~/.gitconfig` 中读取令牌，并将其泄露到攻击者控制的主机（该主机恰好位于出口允许列表中，或通过隐蔽信道传输）。

我们希望沙箱内的工具能够进行身份验证，**而真实机密永不进入沙箱**。

## 方案

L7 出口代理已经是所有离开沙箱的 HTTP(S) 流量的强制 MITM（请参阅 `omnigent/inner/egress/` 中的出口允许列表机制）。我们对其进行扩展以附加凭据。默认模型是**访问时替换**：任何凭据形态的内容都不会进入沙箱。

1. **父进程解析真实机密。** 当辅助进程启动时（`_HelperProcessClient._start_locked`），父进程——*不*受沙箱限制——从其来源（`{env: ...}`、`{file: ...}` 或 `{command: ...}`）解析每个已配置的机密。真实机密仅保留在父进程和代理的内存重写表中。

2. **出口代理在访问时注入（默认）。** 工具只需向绑定主机发起请求，**不带 `Authorization` 头**。代理识别绑定主机并在出站时注入 `Authorization: <scheme> <real>`。`git clone`、`curl`、`python`、`node`——任何 HTTP 客户端——无需沙箱内配置即可完成身份验证。沙箱中没有任何可泄露的内容。

3. **为凭据门控客户端提供可选占位符注入。** 某些客户端在本地未检测到凭据时会拒绝发起请求——最典型的是 `gh`，它在*触及网络之前*就会短路并提示“需要身份验证”，因此没有出站请求可供代理装饰。对于这些客户端，条目设置 `env:`（例如 `GH_TOKEN`）。父进程生成一个随机的、一次性使用的占位符，前缀为 `oa_cred_`（`secrets.token_urlsafe`），并仅将*占位符*注入该环境变量。客户端认为已通过身份验证，发起携带占位符的请求，代理将其替换。占位符非机密且绑定到单一主机。

4. **泄露防护（仅占位符路径）。** 针对未绑定主机提交的占位符（泄露尝试）将被拒绝并返回 HTTP 403；未知的 `oa_cred_*` 形态值同样被拒绝。因此，即使工具从其自身环境中读取占位符并针对攻击者主机重放，代理也不会附加任何真实凭据。（纯访问时替换条目不注入占位符，因此沙箱中从一开始就没有可重放的内容。）

5. **不覆盖。** 客户端自行设置的真实的、非占位符的 `Authorization` 头将被原样转发并抑制注入，因此代理永远不会覆盖工具故意发送的无关凭据。

```
  默认 — 访问时替换（沙箱中无任何内容）：

   父进程（非沙箱）                    沙箱                  上游
   ────────────────────               ───────               ────────
   解析真实机密
   （保存在代理表中）         git/curl → GET /repo（无认证）
                                                  │
                             出口 MITM 代理 ◀─────┘
                             主机已绑定？注入 Authorization: <scheme> <real>
                                                  └────────────────▶  200 OK

  可选 — 占位符注入（gh 类客户端）：

   解析真实机密
   生成 oa_cred_XXXX  ──注入 GH_TOKEN──▶  gh 构建
                                          Authorization: token oa_cred_XXXX
                                                  │
                             出口 MITM 代理 ◀─────┘
                             验证主机绑定；替换 → token <real>  ──▶ 200 OK
                             （错误主机 → 403）
```

## YAML 配置面

所有条目都位于 `os_env.sandbox` 下的 `credential_proxy:` 列表中。该块**要求**存在 `egress_rules` 和硬隔离后端（`linux_bwrap` 或 `darwin_seatbelt`）——否则解析器将拒绝，因为只有这两个后端才能保证 MITM 代理是*唯一*的出口路径（工具无法绕过它打开原始套接字）。每个条目的绑定主机也必须可通过 `egress_rules` 访问。

四种类型，两个通用原语和两个预设。全部默认为访问时替换：

| 类型 | 传输方案 | 注入方式 | 说明 |
|------|-------------|-----------|-------|
| `https_bearer` | `Authorization: Bearer <real>` | 访问时替换（可选 `env:`） | 通用 Bearer 令牌 SaaS。 |
| `https_basic` | `Authorization: Basic b64(user:<real>)` | 访问时替换（可选 `env:`） | 通用 Basic 认证；`username` 默认为 `x-access-token`。 |
| `git_https` | `Authorization: Basic b64(user:<real>)` | 访问时替换 | 用于 git-over-HTTPS 的预设；沙箱中无任何内容。 |
| `gh_basic` | git 主机使用 Basic，api 主机使用 `token` | git 使用访问时替换；api 使用 `GH_TOKEN`/`GITHUB_TOKEN` 环境变量 | 用于 GitHub CLI + git 的预设；默认为 `github.com` + `api.github.com`。 |
| `databricks_cli` | 每个工作区主机使用 `Authorization: Bearer <real>` | 占位符 `.databrickscfg` 文件（每个配置文件一个 `oa_cred_*`） | 用于 Databricks CLI 的预设；接受 `profiles`（+ 可选 `default`）。见下文。 |

通用字段：`target`/`targets`（主机 + 可选路径通配符——仅主机绑定凭据；路径范围委托给 `egress_rules`），以及 `source`，一个单键嵌套映射，指定父进程读取真实机密的位置——`{env: VAR}`、`{file: /path}` 或 `{command: ...}`。`https_*` 接受**可选**的 `env`（可选注入垫片——存在时，将合成占位符注入该环境变量）；`https_basic` / `git_https` 接受可选的 `username`。

```yaml
os_env:
  sandbox:
    type: linux_bwrap
    egress_rules:
      - "* github.com/**"
      - "* api.github.com/**"
      - "* mycorp.atlassian.net/**"
    credential_proxy:
      # gh_basic：git 主机为纯访问时替换；api 主机注入
      # GH_TOKEN/GITHUB_TOKEN，因为 gh 依赖本地令牌进行门控。
      - type: gh_basic
        source: {command: gh auth token}
      # git_https：无任何内容进入沙箱——git 发起请求，
      # 代理为绑定主机注入 Basic 认证。
      - type: git_https
        target: github.com/databricks-eng/agent-framework.git
        source: {env: OA_TEST_GITHUB_PAT}
      # 无 `env` 的 https_bearer：访问时替换。curl/python 不发送
      # Authorization 头；代理附加 Bearer <real>。
      - type: https_bearer
        target: mycorp.atlassian.net/rest/**
        source: {env: JIRA_PAT}
      # 带 `env` 的 https_bearer：为需要本地令牌才调用的
      # 客户端提供可选占位符注入。
      - type: https_bearer
        target: gating-saas.example.com
        source: {env: SAAS_PAT}
        env: SAAS_TOKEN
```

`source` 映射由一个小型 pydantic 边界模型（规范解析器中的 `_CredentialProxyItemModel` / `_CredentialSourceModel`）验证，该模型拒绝未知键、强制要求恰好一个 source 键、检查 POSIX 环境变量名——然后转换为运行时消费的 `CredentialSourceSpec` 数据类。

### `databricks_cli` — 配置文件键控、刷新、文件物化

Databricks CLI 是第五种类型，与上述四种主机键控原语不同：

- **配置文件键控，而非主机键控。** 它接受 `profiles: [name, ...]`（以及可选的 `default`），而不是 `target`/`targets`/`source`。每个配置文件背后的工作区主机只有在父进程解析后才能确定，因此配置文件携带在 `DatabricksProxySpec` 上，而不是在主机键控的 `entries` 列表中。仅列出的配置文件会被代理；其他所有配置文件对沙箱不可见。
- **文件物化，而非环境变量注入。** CLI 依赖本地凭据进行门控（如 `gh`），且 `DATABRICKS_HOST`/`DATABRICKS_TOKEN` 只能携带一个工作区，因此按配置文件选择需要配置文件。父进程将仅含占位符的 `.databrickscfg` 写入沙箱临时目录——每个 `[profile]` 节包含真实的 `host` 和合成的 `token = oa_cred_*`——并将 `DATABRICKS_CONFIG_FILE` 指向该文件（当设置 `default` 时，同时设置 `DATABRICKS_CONFIG_PROFILE`）。CLI 发出 `Authorization: Bearer oa_cred_*`，代理按主机进行替换。
- **刷新机密。** Databricks 配置文件通常是 OAuth（`auth_type = databricks-cli`），令牌有效期约 1 小时，因此重写规则持有 `DatabricksProfileTokenProvider`（通过 SDK），而非静态机密。代理在每次替换时调用 `rule.resolve_secret()`；提供者通过 `Config.authenticate()` 在每个节流窗口内最多重新生成一次（SDK 在内存中缓存，仅在接近过期时重新执行），因此长时间会话可跨越令牌过期。提供者需要 `databricks` 额外依赖，缺失时会大声失败。
- **出口由操作员列出。** 访问工作区需要其主机位于 `egress_rules` 中（`* <host>/**`），与其他所有凭据代理类型相同。代理不会自行扩大出口——早期草案会自动添加已解析的主机，但为了保持各类型间出口行为一致而放弃（操作员声明每个可访问的主机）。
- **仅限 Linux。** `databricks` CLI 是 Go 二进制文件，而 macOS 上的 Go 会忽略 `SSL_CERT_FILE`，因此 `databricks_cli` 在 `darwin_seatbelt` 上被拒绝（与 `gh_basic` 理由相同）；请使用 `linux_bwrap`。

```yaml
os_env:
  sandbox:
    type: linux_bwrap
    egress_rules:
      - "* pypi.org/**"
    credential_proxy:
      - type: databricks_cli
        profiles: [dbc-adb7b1a3-9097, oss]
        default: dbc-adb7b1a3-9097
```

## 内部模型

`omnigent/inner/datamodel.py`：

- `CredentialSourceSpec` — `kind`（`env`/`file`/`command`）+ 对应字段。
- `CredentialProxyEntry` — 所有 YAML 类型编译成的规范化内部形态：`host`、`scheme`（`basic`/`bearer`/`token`）、`source`、`username | None`、`inject_env: list[str]`（访问时替换为空；仅由可选的 `env` 垫片填充）。
- `CredentialProxySpec` — 条目列表加上可选的 `databricks: DatabricksProxySpec`；附加到 `OSEnvSandboxSpec.credential_proxy`。
- `DatabricksProxySpec` / `DatabricksProfileBinding` — `databricks_cli` 类型的配置文件列表（+ `default`、`config_env`）。

解析器（`omnigent/spec/parser.py`，`_parse_credential_proxy`）使用 pydantic 边界模型（`_CredentialProxyItemModel`，嵌套 `_CredentialSourceModel` 用于 `source` 映射）验证每个原始条目——类型、target/targets 基数、source 形态、POSIX 环境变量名、未知键拒绝——将任何 `ValidationError` 包装为 `OmnigentError`。然后将四种面向用户的类型规范化为 `CredentialProxyEntry` 列表，并应用 pydantic 无法表达的检查：DNS 安全主机（复用 `is_dns_safe_host`）、重复主机拒绝、`egress_rules` 存在、后端允许列表，以及 macOS 上的 `gh_basic` 防护。

## 运行时

`omnigent/inner/credential_proxy.py`：

- `prepare_credential_proxy_runtime(spec, parent_env)` 在父进程中运行。对于每个条目，它解析真实机密并返回 `CredentialProxyRuntime`，包含：
  - `helper_env_updates` — 每个 `inject_env` 变量的合成值（访问时替换条目为空），
  - `rewrites: list[CredentialRewriteRule]` — `(host, scheme, real_secret | secret_provider, synthetic | None, username)` 供代理使用。`synthetic` 在访问时替换条目中为 `None`；仅在条目设置 `env`（或对于 `databricks_cli`，每个被代理的配置文件）时生成（并注入匹配的占位符）。规则携带静态 `real_secret` 或刷新的 `secret_provider`——代理调用 `rule.resolve_secret()`——加上对于 `databricks_cli` 的 `sandbox_files`（占位符 `.databrickscfg`）。

真实机密**仅**存在于父进程和代理的内存重写表中。它永远不会被序列化到 `SandboxPolicy`（可能进入日志/转储）、永远不会放在 argv 上、也永远不会写入沙箱磁盘。访问时替换在沙箱中放置*零*凭据形态内容；可选路径仅放置非机密的 `oa_cred_*` 占位符。

> **已移除：git 凭据辅助程序。** 早期修订版在沙箱内安装了按主机的 git 凭据辅助程序（通过 `GIT_CONFIG_*` 连接的返回 `oa_cred_*` 的脚本），以便 HTTPS 上的 `git` 发出占位符。访问时替换使其不再必要：`git` 发起未认证请求，代理直接注入真实的 Basic 凭据。该辅助程序、其配置管道载荷以及 `OMNIGENT_CREDENTIAL_PROXY_GIT_HTTPS` 环境变量均已移除。

## 代理重写

`omnigent/inner/egress/proxy.py`：`EgressProxy` 接受 `credential_rewrites` 并构建两个索引——`_cred_by_host`（访问时替换路径）和 `_cred_by_synthetic`（可选占位符路径，仅为携带合成的规则填充）。`_rewrite_authorization`（从 `_forward_https` 和 `_handle_http` 两个调用点调用，与出口允许列表检查相同）：

- 如果内部请求携带 `oa_cred_*` 占位符（跨 `Basic` / `Bearer` / `token`），验证其绑定到此请求的主机（否则返回 403）并使用真实机密重新发出配置的方案。
- 否则，如果规则绑定此主机且请求**不**携带 `Authorization` 头，则注入 `Authorization: <scheme> <real>`（访问时替换）。
- 否则（外部非占位符头，或无绑定规则）原样转发。

头部解析/序列化通过标准库 email 解析器（`BytesParser` + `policy.HTTP`，与 `http.client` 使用的机制相同），而非手写的 `split(b"\r\n")` 循环——它处理大小写不敏感的字段名、空白、折叠和重复头，且 `policy.HTTP` 使用 CRLF 行尾且不折叠进行往返，保证转发请求字节保真。同一辅助函数支持 `_force_connection_close`（丢弃逐跳头）和 `Authorization` 重写。当无匹配时，原始客户端字节原样转发（无需不必要的重新序列化）。

`omnigent/inner/egress/controller.py` 通过 `start_egress_proxy` 传递 `credential_rewrites`，并将 `GIT_SSL_CAINFO` 保留在 CA 环境键中，以便 `git`/libcurl 在连接到绑定主机时信任 MITM CA（CA 信任是代理终止 TLS 并注入头的前提——与凭据的提供方式无关）。

## 接线

- `omnigent/inner/os_env.py` — `_start_locked` 构建作用域父环境，调用 `prepare_credential_proxy_runtime`，将 `helper_env_updates` 合并到辅助环境（仅对可选的 `env` 垫片非空），并将 `rewrites` 传递给出口代理。无配置管道凭据载荷，无辅助端安装步骤。
- `omnigent/inner/sandbox.py` — `SandboxPolicy` 上的 `credential_proxy` 字段，在 `_clone_policy_with` 中保留。它刻意**不**属于 `to_jsonable`/`from_jsonable`：仅父端使用，序列化可能泄露已解析的机密到转储中。子进程仅在其环境中接收可选的 `oa_cred_*` 占位符（访问时替换条目不发送任何内容）；代理仅接收重写表。
- `bwrap_sandbox.py`、`seatbelt_sandbox.py` 和 `landlock_s