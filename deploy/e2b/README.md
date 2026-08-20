# 在 E2B 上运行 Omnigent

[E2B](https://e2b.dev) 沙箱为您提供可随时丢弃的云端机器，用于运行 Omnigent 主机，有两种方式：

- **CLI 启动**：`omnigent sandbox create` / `connect` 从您的终端配置一个沙箱，将您的本地代码副本发送到沙箱中，并将其注册为您服务器上的一个主机。
- **服务器管理**：当使用 `"host_type": "managed"` 创建会话时，服务器会自动配置一个沙箱，并在会话删除时终止它。

> [!IMPORTANT]
> **E2B 从预构建的*模板*启动，而不是镜像仓库镜像。** 与 Modal / Daytona / CoreWeave 启动器（它们直接拉取 `ghcr.io/omnigent-ai/omnigent-host`）不同，E2B 无法在创建时启动任意的镜像仓库镜像。您必须先将 Omnigent 主机镜像构建到 E2B 模板中（一次性步骤，见下文）；然后启动器的 `template` 字段指向*该模板*，而不是 `ghcr.io/...` 引用。这是与其他沙箱提供商唯一真正的区别。此目录**不是**服务器部署目标。

## 前提条件

```bash
pip install 'omnigent[e2b]'   # 安装 e2b SDK 扩展
npm i -g @e2b/cli             # E2B CLI，用于构建模板
```

在 [E2B 仪表板](https://e2b.dev/dashboard) 中创建 API 密钥，并使其在启动器运行的位置可用——对于 CLI 流程是您的 shell，对于托管沙箱是**服务器**进程：

```bash
export E2B_API_KEY=e2b_…
e2b auth login                # 一次性操作，同时验证 E2B CLI
```

> [!NOTE]
> **生命周期有上限且无法禁用。** E2B 沙箱带有单一超时时间（默认 5 分钟；账户最大值为 **Pro 24 小时，Hobby 1 小时**），没有“永不过期”选项。Omnigent 在创建时请求 24 小时的最大值，但 E2B **拒绝**（而非截断）超过账户上限的请求，因此 `provision` 会自动**重试并将上限截断为账户最大值**（例如 Hobby 为 1 小时）——已实时验证。设置 `OMNIGENT_E2B_MAX_LIFETIME_S` 可请求特定生命周期并跳过重试。托管会话超过上限时依赖死沙箱重启路径（与 Modal 的 24 小时限制相同），因此对于超出短期演示的任何用途，建议使用 **Pro 账户**。

## 构建主机模板（一次性）

E2B 从 Dockerfile 构建模板，其基础镜像必须是**基于 Debian** 且**单阶段**的。Omnigent 主机镜像（`python:slim`，Debian）满足这两个要求——因此模板 Dockerfile 是一行代码，在已发布的镜像之上不添加任何内容：

```bash
mkdir -p omnigent-e2b && cd omnigent-e2b
cat > e2b.Dockerfile <<'EOF'
# 单阶段，基于 Debian——满足 E2B 的两个要求。主机镜像
# 已包含完整的 omnigent 安装以及 git / tmux / curl，
# 因此这里不需要其他内容。
FROM ghcr.io/omnigent-ai/omnigent-host:latest
EOF

e2b template build --name omnigent-host --dockerfile e2b.Dockerfile
```

`omnigent-host` 是启动器查找的默认模板名称（[`DEFAULT_E2B_TEMPLATE`](../../omnigent/onboarding/sandboxes/e2b.py)），因此使用该名称的部署无需进一步配置。使用不同的名称（或固定 `:sha-<short>` 主机镜像）并通过 `sandbox.e2b.template` / `OMNIGENT_E2B_TEMPLATE` 将启动器指向它。

要运行您自己的主机镜像，请构建 [`deploy/docker/Dockerfile`](../docker/Dockerfile) 的 `host` 目标（`--platform linux/amd64`），将其推送到 E2B 可以拉取的任何位置，然后在 `e2b.Dockerfile` 中 `FROM` 该引用。每当主机镜像更改时重新构建模板（CLI 流程仍会在每个沙箱之上叠加您的*本地* wheel 包，因此日常代码更改不需要重新构建模板）。

## CLI 启动的沙箱

配置一个沙箱并将您的本地代码副本发送到其中：

```bash
omnigent sandbox create --provider e2b
```

这会从 `omnigent-host` 模板启动一个沙箱，从您的本地代码副本构建 wheel 包，并将它们叠加在模板之上——因此沙箱运行的是*您的*代码，而不是模板构建时的内容。然后将其注册为您服务器上的一个主机：

```bash
omnigent sandbox connect --provider e2b \
  --sandbox-id <id-printed-by-create> \
  --server https://your-host
```

`connect` 在沙箱内运行 `omnigent host` 并在您的终端中保持连接打开——Ctrl-C 会将其拆除（并终止远程进程；E2B 暴露了真正的终止句柄）。针对该主机的新会话现在在沙箱中运行。

在一个服务器上运行多个沙箱？为每个 `connect` 传递唯一的 `--host-name <label>`——服务器以（所有者，名称）为键来标识主机，共享主机名的沙箱会发生冲突。

沙箱是可丢弃的。当您的代码更改时，创建一个新的沙箱——并删除旧的沙箱（通过[仪表板](https://e2b.dev/dashboard)或 `e2b sandbox kill <id>`），不过 E2B 也会在其超时时自动回收。

要向 CLI 启动的沙箱注入 LLM/git 凭据，请在运行 `create` 之前，在您的 shell 中设置 `OMNIGENT_E2B_SANDBOX_ENV` 为逗号分隔的变量名列表（例如 `ANTHROPIC_API_KEY,GIT_TOKEN`）——这些命名变量会在配置时从您的环境复制到沙箱中。

> [!NOTE]
> E2B 没有本地→沙箱端口转发（它仅通过公共 URL 将沙箱端口*向外*暴露）。因此，沙箱内的交互式 `omnigent login` / App OAuth 步骤会自动跳过（与 Modal / Daytona 相同）：请将 E2B 用于不需要沙箱内 App 认证的服务器，或通过注入的凭据进行认证（见下文）。

## 服务器管理的沙箱

在服务器配置中添加 `sandbox:` 部分（`omnigent server -c config.yaml`，或 `<data_dir>/config.yaml`）：

```yaml
sandbox:
  provider: e2b
  server_url: https://your-host    # 沙箱回连的公共 URL
```

顶层 `sandbox.host_config:`（提供商无关）包含沙箱内 `~/.omnigent/config.yaml` 的逐字内容——例如，一个 `providers:` 块将 harness 路由到自托管网关——在 `omnigent host` 启动之前安装到沙箱中。该块由服务器管理：先前启动注入的条目会在下次启动/恢复时被替换或移除，而在沙箱内创建的配置则保留。通过 `api_key_ref: env:VAR` 避免机密信息（在沙箱中针对注入的环境变量解析）。有关格式，请参阅 [sandbox-runners 配置表](../kubernetes/overlays/sandbox-runners/README.md#configuration-sandbox-configyaml)。

`server_url` 必须可从 *E2B 的云*访问——一个公共 HTTPS URL，而不是 `localhost`。使用 `host_type: "managed"`（API 调用或 Web UI 的“新建沙箱”选项）创建的会话随后在全新的 E2B 沙箱上运行；创建立即返回，配置在后台进行，与 [Modal 托管流程](../modal/README.md#server-managed-sandboxes)完全相同——包括仓库工作区、首条消息会合和死沙箱重启。

可选的 `e2b:` 设置：

```yaml
sandbox:
  provider: e2b
  server_url: https://your-host
  e2b:
    template: omnigent-host          # E2B 模板名称（默认：omnigent-host）
    env: [OPENAI_API_KEY, ANTHROPIC_API_KEY, GIT_TOKEN]
```

> [!NOTE]
> `sandbox.e2b.template` 是一个 **E2B 模板名称**（上面构建的），而不是镜像仓库镜像引用——在其他提供商上该字段保存 `ghcr.io/...` 引用。省略它则使用默认的 `omnigent-host` 模板。

## 沙箱的凭据（LLM 密钥、git 令牌）

`sandbox.e2b.env` 列出要从**服务器自身环境**复制到每个沙箱的变量**名称**（传递给 `Sandbox.create(envs=…)`）。值永远不会存在于配置文件中——在服务器运行的位置设置它们：

```bash
export OPENAI_API_KEY=sk-…       # 在服务器上
export GIT_TOKEN=github_pat_…    # 私有仓库克隆/获取/推送
```

```yaml
sandbox:
  provider: e2b
  server_url: https://your-host
  e2b:
    env: [OPENAI_API_KEY, GIT_TOKEN]
```

列出的名称如果在服务器环境中**未**设置，会导致启动大声失败（否则它会在沙箱内部以不透明的 harness 认证失败的形式在更晚的时候出现）。

要注入哪些变量——提供商、网关、订阅、git——与 Modal 相同；请参阅[变量表和按计划配方](../modal/README.md#llm-credentials-for-managed-sandboxes)以及 [git 凭据](../modal/README.md#git-credentials-private-repositories)。沙箱内的主机将相同的标准集转发给其运行器，`OMNIGENT_RUNNER_ENV_PASSTHROUGH`（作为注入变量）指定任何额外变量。

相同的环境注入也携带**连接服务器本身的凭据**，适用于使用用户凭据而非启动令牌进行回连认证的主机。托管启动永远不需要这个：服务器会自动注入每次启动的主机令牌。但是，当服务器需要认证时，[CLI 启动](#cli-launched-sandboxes)的主机需要——在 `create` 之前在 `OMNIGENT_E2B_SANDBOX_ENV` 中指定密钥名称（例如 `DATABRICKS_HOST` + `DATABRICKS_TOKEN`）。请参阅 Modal 指南中的[连接到已认证服务器](../modal/README.md#connecting-to-an-authenticated-server)。

## 安全注意事项

- **注入的凭据会到达 E2B 的控制平面。** `sandbox.e2b.env` 的值作为字面沙箱环境变量发送到 E2B 的 API。请优先使用**受限、短期**的凭据：一个限定于会话所需仓库的细粒度 PAT，一个网关令牌而非根提供商密钥。（Modal 的启动器附加命名的 Modal 机密，因此其值保留在 Modal 的机密存储中——更强的姿态；与 Daytona 提供商相同的权衡。）
- **所有托管沙箱共享一个 E2B 账户 + API 密钥。** Omnigent 用户之间的跨用户隔离依赖于 E2B 的沙箱边界，共享密钥可以枚举和终止任何用户的沙箱。请将该账户限定于此工作负载。
- **启动令牌的生命周期约为 25 小时，基于*请求的*生命周期计算。** E2B 沙箱与 Modal 共享 24 小时的硬上限，因此每次启动的主机令牌比沙箱多存活一小时，以便在重连时重新认证隧道。TTL 在服务器启动时根据 `OMNIGENT_E2B_MAX_LIFETIME_S`（默认 24 小时）计算，因此它限定了*最长可能*的沙箱。在受限账户上，`provision` 将沙箱截断得更短（例如 Hobby 的 1 小时），令牌覆盖了现在更短的沙箱——对重新认证是安全的，但泄露的令牌在整个窗口内可重放。要收紧这一点，**将 `OMNIGENT_E2B_MAX_LIFETIME_S` 设置为您的账户上限**，使令牌 TTL 跟踪授予的生命周期（或在直接构造的 `ManagedSandboxConfig` 上设置更短的 `token_ttl_s`）。重新启动会生成新令牌。
- **沙箱 URL 默认是公共的。** E2B 通过公共的 `*.e2b.app` URL 暴露沙箱端口；Omnigent 从不打开一个（主机*向外*拨号到您的服务器），但请注意，沙箱中的任何内容都不应绑定期望私有的服务，除非有 E2B 的访问令牌门控。

## 故障排除

- **“E2B 沙箱创建失败：模板 '…' 不可用”** —— 主机镜像从未构建到 E2B 模板中，或名称不匹配。使用 `--name omnigent-host` 运行[模板构建](#build-the-host-template-one-time)（或将 `sandbox.e2b.template` 设置为您的名称）。
- **“托管主机未在 120 秒内上线”** —— 沙箱无法回连到 `server_url`。确认它是一个可从 E2B 云访问的公共 HTTPS URL（不是 `localhost`），并检查沙箱内的 `/tmp/omnigent-host.log`。
- **沙箱约 1 小时后停止** —— 您使用的是 Hobby 账户（1 小时上限）；`provision` 会自动截断到该上限（您会看到一行警告）。升级到 Pro 以获得 24 小时最大值，或预期死沙箱重启路径会在下一条消息时重新配置。

## 生命周期说明

- **硬性生命周期上限，无法禁用空闲停止。** `provision` 请求 `OMNIGENT_E2B_MAX_LIFETIME_S`（默认 24 小时 Pro 最大值）；E2B 拒绝超过账户上限的请求，因此创建会重试并截断到该上限（例如 Hobby 为 1 小时）。`keep_alive` 在重连时重新延长活动沙箱，但没有永不过期选项——超过上限的托管会话由死沙箱重启路径替换（与 Modal 相同）。
- **模板，而非镜像仓库镜像。** 请参阅[构建主机模板](#build-the-host-template-one-time)。资源（vCPU / 内存）在模板构建时固定——向 `e2b template build` 传递 `--cpu-count` / `--memory-mb`——而不是在沙箱创建时。
- **自定义镜像**需要重新构建模板：在 `e2b.Dockerfile` 中 `FROM` 您的镜像并 `e2b template build`，然后设置 `sandbox.e2b.template` / `OMNIGENT_E2B_TEMPLATE`。

## 环境变量参考

| 变量 | 读取位置 | 用途 |
|---|---|---|
| `E2B_API_KEY` | CLI 机器 / 服务器 | E2B API 凭据（必需） |
| `OMNIGENT_E2B_TEMPLATE` | CLI 机器 / 服务器 | 要配置的 E2B 模板名称（`sandbox.e2b.template` 优先；默认 `omnigent-host`） |
| `OMNIGENT_E2B_SANDBOX_ENV` | CLI 机器 / 服务器 | 要注入的逗号分隔的启动器侧环境变量名称（托管时 `sandbox.e2b.env` 优先） |
| `OMNIGENT_E2B_MAX_LIFETIME_S` | CLI 机器 / 服务器 | 请求的沙箱生命周期（秒）（默认 24 小时）；如果超过则自动截断到账户上限 |