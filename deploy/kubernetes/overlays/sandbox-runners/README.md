# Kubernetes 沙箱运行器（按需主机 Pod）

此 Kustomize overlay 启用了 **`kubernetes`** 托管沙箱提供程序：一个 `host_type: managed` 会话会生成一个 **batch/v1 Job**，其子 Pod 以 `omnigent host` 作为容器入口点运行，并通过现有的启动令牌隧道回连服务器。它将该提供程序所需的 RBAC 和配置分层到基础服务器部署之上。

## 启动模型：入口点即主机

运行器作为 **batch/v1 Job**（一个 Pod，`backoffLimit: 6`）启动。该 Job 的子 Pod 以 `omnigent host` 作为容器命令运行。一个 **init 容器** 准备工作区（`mkdir` + 可选的 `git clone`）；**主容器** 随后在一个微型 PID-1 收割器下运行 `omnigent host`。主机将运行器进程的父进程重新设置为 PID 1，由收割器进行收割；SIGTERM 被转发以实现优雅关闭。

启动令牌通过 **每个 Job 一个 Kubernetes Secret** 传递，由 Pod 的 `secretKeyRef` 引用——它永远不会进入 Pod 规范、命令行或审计日志。启动器在配置时创建该 Secret，并在终止时与 Job 一起删除它。

由于主机**永远不会通过 `exec` 进入已运行的容器来启动**，此提供程序**不需要 `pods/exec` 授权**——并且完全避免了 exec 进入运行中容器这类运行时问题。服务器 SA 的权限是启动器调用的最低要求：创建/获取/删除 Job、列出/获取 Pod（以轮询 Job 的子 Pod）、获取 `pods/log`（仅用于启动失败诊断）、创建/删除 Secret（每个 Job 的令牌）以及列出事件。

## 双命名空间、最小爆炸半径设计

| 命名空间 | 包含内容 |
|---|---|
| `omnigent` | 服务器、其数据库/PVC、其 Secrets、`omnigent-server` SA |
| `omnigent-sandboxes` | 运行器 Job（及其子 Pod）、每个 Job 的令牌 Secrets、harness-creds Secret、无权限的 `omnigent-runner` SA、作用域 Role + RoleBinding |

服务器 SA 的 Job/Pod/Secret 权限是一个 **命名空间 Role**，仅（跨命名空间）绑定到 `omnigent-sandboxes`——因此，即使服务器被攻破，也只能管理运行器 Job，但**不能**删除服务器/数据库 Pod、读取服务器的 Secrets 或在任何 Pod 内执行命令。运行器命名空间强制执行 Pod Security `restricted`；生成的运行器 Pod 已符合 restricted 要求（非 root uid 1000，删除 `ALL` 能力，`seccompProfile: RuntimeDefault`，无特权提升）。

## Agent 分类标签（`omnigent.ai/agent`）

每个运行器 Pod 都带有 `omnigent.ai/agent: <name>` 标签，指明其会话运行的内置 agent，因此准入策略（或任何 Pod 选择器）可以判断托管运行器正在运行哪个 agent 并对其进行增强——典型的用例是仅向运行特定 agent 的 Pod 注入工作负载范围的凭据。

该值是一个**您写入策略中的连接键**：它与 agent 名称完全一致。仅当两个条件同时成立时才打上该标签，否则**省略**——服务器永远不会发出损坏或冲突的值：

- 会话绑定到**真正的内置**（操作员植入的）agent。仅名称与内置 agent 匹配的会话级 agent 会按设计无法通过此门禁，因此调用者不能将运行器自我分类为另一个 agent 的身份并获取其凭据。
- agent 名称**已经是有效的 Kubernetes 标签值**。需要丢失性重写的名称会被丢弃而不是强制转换，因为两个不同的名称绝不能合并到一个选择凭据的值上。

### 生命周期——当会话失去标签时

分类器在每次启动和重新启动时都会从绑定的 agent 重新派生；它永远不会持久化。因此，一些普通的 UI 操作会使其丢失：

- **Fork** 和 **switch-agent** 会生成一个全新的*会话级* agent 克隆。该克隆无法通过内置门禁，因此 fork/switch 后会话的运行器**不会**获得 `omnigent.ai/agent` 标签——因此也不会获得策略注入的凭据。
- **切换回来不会恢复标签。** 切换回来走相同的路径并生成另一个会话级克隆，因此切换后的会话无法通过 UI 重新获得该标签。请改为在内置 agent 上启动新会话。
- **正在运行的 Pod 会保留先前 agent 的标签，直到被替换。** 该标签是启动时的快照；Pod 不会被原地重新标记。更改后的值会出现在下一个运行器 Pod 上（沙箱死亡后重新启动时），而不是当前运行的 Pod 上。

无论哪个条件失败，省略都会被记录——当运行器 Pod 意外地未携带凭据时，请首先检查这些日志：

- 未通过内置门禁会从 `resolve_managed_agent_label`（`omnigent/server/managed_hosts.py`）记录日志，例如“agent … is not a genuine built-in; omitting agent label”。
- 不是有效标签值的名称会从 `build_job_manifest`（`omnigent/onboarding/sandboxes/kubernetes.py`）记录 `WARNING`，例如“agent … is not a valid omnigent.ai/agent value; runner Pod … stays unclassified”。请注意，上游门禁已经将此 agent 记录为已分类，因此此行解释了标签缺失的原因。

### 标签不做什么

服务器不会标记会话无权拥有的值，但标签的可信度取决于读取它的层。**Pod 标签是 Pod 创建者的断言**，因此在基于它做任何特权操作之前：

- **限制谁可以在运行器命名空间中创建 Pod。** 任何对该命名空间中的 Pod 具有 `create`（或 `patch`）权限的主体都可以将 `omnigent.ai/agent` 设置为任何值。服务器的门禁仅约束*服务器*标记的内容，不约束其他任何内容。
- **让 Webhook 验证创建者身份**，而不仅仅是标签——例如，验证 `AdmissionReview.request.userInfo.username` 是服务器的服务账户。否则，仅凭标签很容易被命名空间邻近的主体伪造。
- **将策略编写为故障关闭**：*当*标签匹配时注入，而不是为没有标签的 Pod 授予宽松的基线权限。解析是尽力而为的——瞬态存储错误会降级为未分类的运行器——因此缺失绝不能意味着“更多访问权限”。请注意，如果您基于标签设置*限制*，则存在反向风险：失去标签的 Pod 也会离开受限集合，因此请将限制构建为默认拒绝的基础，并将此标签作为允许例外。
- **将凭据视为绑定到 Pod，而不是会话。** 变更 Webhook 在 Pod 创建时注入，而 `switch-agent` 会保持相同的运行器（主机和工作区不变），因此从具有凭据的 agent 切换过来的会话会在 Pod 的剩余生命周期内保持该凭据的挂载，同时运行新的 agent。如果这很重要，请避免对具有凭据的 agent 使用 switch-agent，或保持沙箱的空闲超时较短。

## 前提条件

1. **使用 `kubernetes` 扩展构建的服务器镜像。** Overlay 的 `images:` 块已指向包含它的官方 `omnigent-server-kubernetes` 变体——无需构建。如果您改为自行构建，请在 `OMNIGENT_EXTRAS` 中保留 `kubernetes`（参见 `deploy/docker`），否则 `_ensure_sdk()` 会在每次启动时失败，并将 `images:` 指向您的构建。
2. **Harness 凭据。** 运行器从 `secret_name`（默认 `omnigent-creds`）指定的 Secret 中读取其 LLM / git 凭据；您在应用 overlay 后带外创建它——参见 **Apply** 的步骤 2。它故意不检入；对于生产环境，首选 sealed-secret / external-secrets Secret。

## 应用

```sh
# 1. RBAC、运行器命名空间、服务器沙箱配置和 Deployment 补丁。
kubectl apply -k deploy/kubernetes/overlays/sandbox-runners

# 2. 运行器读取的 harness-credentials Secret——带外创建，类似于
#    ../../README.md 中的 OIDC secret。仅添加您的 agent 使用的键。
kubectl create secret generic omnigent-creds -n omnigent-sandboxes \
  --from-literal=ANTHROPIC_API_KEY=sk-ant-... \
  --from-literal=OPENAI_API_KEY=sk-...
```

步骤 1 创建运行器命名空间、两个 ServiceAccount、作用域 Role + RoleBinding 以及服务器 `sandbox:` 配置，并修补服务器 Deployment 以 `omnigent-server` 身份运行并挂载该配置。步骤 2 提供模型 / git 凭据——有关要设置的键，请参见下面的 [模型凭据](#模型凭据-llm-密钥) 和 [Git 凭据](#git-凭据-私有仓库)（以及用于生产环境的 sealed-secret / external-secrets 操作器）。

> **`secret_name` Secret 必须在首次托管启动之前存在。** 其 `envFrom` 是非可选的，因此缺少 Secret 的运行器 Pod 永远不会启动——它会停滞在 `CreateContainerConfigError`，而不是在没有凭据的情况下启动。在步骤 1 的 `kubectl apply -k` 之后立即创建它（步骤 2）。

## 服务器认证（托管主机）

这里有两种凭据：下面的**服务器连接**认证和下一节中的**模型**密钥——请将它们分开。

托管沙箱会向服务器打开两个连接。**主机隧道**由每次启动的令牌直接认证——每个 Pod 的令牌 Secret，始终有效。但每个会话的**运行器隧道**（由主机生成的运行器打开）使用它可以解析的任何*服务器*凭据进行认证——**不是**主机令牌。因此，您如何前置服务器很重要：

- **Header / OIDC 代理认证，或单用户（无认证）服务器**——运行器隧道不需要额外的身份；托管主机开箱即用。（已在 header 认证服务器上端到端验证：一个 `host_type: managed` 会话启动了一个运行器 Pod，并在注入的 `CLAUDE_CODE_OAUTH_TOKEN` 上运行了一个 Claude 回合。）
- **内置 `accounts` 提供程序（`OMNIGENT_AUTH_ENABLED=1`）**——运行器隧道额外需要*用户*身份，而每次启动的主机令牌不携带该身份，因此运行器回连被拒绝（`403`），即使主机隧道已连接。这是**所有**沙箱提供程序（Modal / Daytona / Islo / …）共有的框架级托管主机交互，并非 Kubernetes 特有。

因此，请使用 **header 或 OIDC 认证**前置服务器——反向代理 / IdP 在每个请求上注入用户身份，包括运行器 WebSocket（参见 [`deploy/README.md`](../../../README.md#auth)）——或将其作为单用户运行。

## 模型凭据（LLM 密钥）

全新的运行器 Pod 没有模型密钥。它们通过 **`omnigent-creds` Secret**（`secret_name`，通过 `envFrom` 投影到每个 Pod 中）传递，该 Secret 在 [Apply](#apply) 中创建；沙箱内的主机将标准 harness 凭据变量转发给其运行器。要注入哪些变量——第一方 API、网关（`*_BASE_URL`）、订阅——与 Modal 相同；请参见 [变量表和按计划配方](../../../modal/README.md#llm-credentials-for-managed-sandboxes)。对于 Claude **订阅**，请在您自己的机器上运行 `claude setup-token`（一次性浏览器认证），并将长期令牌注入为 `CLAUDE_CODE_OAUTH_TOKEN`。对于标准 harness 集之外的环境变量，还要设置 `OMNIGENT_RUNNER_ENV_PASSTHROUGH=NAME1,NAME2`。

## Git 凭据（私有仓库）

将 HTTPS 令牌作为 `GIT_TOKEN`（GitLab：添加 `GIT_USERNAME=oauth2`）注入到 `omnigent-creds` Secret 中。主机镜像的 git 凭据助手会从中响应 HTTPS 认证，用于启动时的克隆和 agent 后续的 `fetch` / `push`，不写入磁盘——请使用 HTTPS 仓库 URL。各提供程序的详细信息与 [Modal git 指南](../../../modal/README.md#git-credentials-private-repositories) 一致。

## 配置（`sandbox-config.yaml`）

| 键 | 含义 |
|---|---|
| `server_url` | 运行器 Pod 的主机回连的 URL（默认为集群内服务 DNS）。 |
| `host_config` | 可选，位于 `sandbox:` 下的顶层（提供程序无关，不在 `kubernetes:` 内）：在 `omnigent host` 启动之前安装的逐字沙箱内 `~/.omnigent/config.yaml` 内容——例如，一个 `providers:` 块，将 `pi` harness 路由到自托管网关（LiteLLM/vLLM）。服务器管理：先前启动注入的条目会在下次启动/恢复时被替换或删除；沙箱内创建的配置会保留。通过 `api_key_ref: env:VAR` 保持机密性，在运行器 Pod 内针对 `secret_name` Secret 解析。在服务器启动时验证。 |
| `namespace` | 运行器 Pod 命名空间（默认为 `omnigent-sandboxes`）。 |
| `secret_name` | 通过 `envFrom` 投影到每个 Pod 中的 Harness-creds Secret。 |
| `service_account` | 运行器 Pod 以（无权限）身份运行的 ServiceAccount。 |
| `image` | 可选的运行器镜像覆盖（默认为官方多架构 amd64/arm64 主机镜像）。 |
| `env` | 可选的要作为字面 Pod 环境变量注入的 SERVER 环境变量名称列表（对于凭据，优先使用 `secret_name`）。 |
| `node_selector` | 可选的额外节点标签，与默认的 `kubernetes.io/arch: amd64` 合并——将该键设置为 `arm64` 以在 arm64 节点上调度运行器。 |
| `resources` | 可选的 `requests` / `limits`（`cpu` / `memory`）覆盖。 |
| `in_cluster` | 可选的集群配置来源：`true`（仅集群内 SA）、`false`（仅 kubeconfig）、省略（先尝试集群内，然后 kubeconfig）。 |
| `kubeconfig` | 可选的集群外回退的 kubeconfig 路径（环境变量：`OMNIGENT_KUBERNETES_KUBECONFIG`）。 |
| `pvc_mounts` | 可选的预先创建的 PersistentVolumeClaims，挂载到每个运行器 Pod 中——参见 [持久存储挂载](#持久存储挂载-pvc_mounts)。 |

## 持久存储挂载（`pvc_mounts`）

运行器 Pod 按设计是临时的——工作区位于 `emptyDir` 上，随 Pod 消亡。要暴露持久数据（数据集、模型缓存、共享输出目录），请挂载预先创建的 PersistentVolumeClaims：

1. 在**运行器命名空间**（`omnigent-sandboxes`）中带外创建 PV/PVC——通过您的 GitOps 仓库，使用您的集群提供的任何后端（NFS/SMB CSI 驱动、SAN、云磁盘）。Omnigent 仅引用该声明；它从不创建卷，因此服务器 RBAC 保持不变。
2. 在 `sandbox.kubernetes.pvc_mounts` 下列出声明（参见 `sandbox-config.yaml`）。挂载路径不能与 `/home/omnigent`、操作系统目录或其祖先目录（例如 `/home`、`/var`）重叠——服务器会在启动时拒绝此类配置。

注意事项：

- **多个运行器并发共享可写声明**——对任何可写内容使用支持 `ReadWriteMany` 的后端（NFS/SMB/CephFS），并在其他所有地方优先使用 `read_only: true`（默认值）：可写的共享挂载会让一个会话的 agent 读取和修改另一个会话写入的内容，并且写入其中的任何内容都会比 Pod 及其启动令牌存活更久。
- 运行器 Pod 以 uid/gid 1000660000 和 `fsGroup` 运行。NFS `root_squash` 和 SMB 所有权映射必须允许该身份（导出到该 uid，或对 SMB 使用 `uid=`/`gid=` 等 CSI 挂载选项）；`fsGroupChangePolicy: OnRootMismatch` 避免每次启动时重新 chown 大型导出。
- `ReadWriteOnce` 声明会将所有运行器固定在一个节点上——请谨慎地与 `node_selector` 结合使用，否则第二个 Pod 将处于 `Pending` 状态。
- Pod 中可见的挂载不会自动对 harness 自身的操作系统级沙箱可见（OmniBox 路径授权是单独的）。

要针对实时集群端到端验证 `host_config`，请运行 `python tests/e2e/integrations/deploy/kubernetes/e2e_managed_host_config.py --server <url>`——它会创建一个托管会话并断言运行器 Pod 内注入的配置。

## 故障排除

- **启动快速失败并带有明确原因。** 当 Pod 无法调度、拉取镜像或克隆仓库时，启动错误会携带诊断信息——最近的 Pod 事件和失败容器日志的尾部（例如 init 容器中的 `git clone` 错误）。无需在 Pod 被回收之前捕获它。
- **检查卡住的启动：** `kubectl describe pod <pod> -n omnigent-sandboxes` 和 `kubectl logs <pod> -n omnigent-sandboxes -c host`（或用于克隆步骤的 `-c workspace-prep`）。
- **启动时 403：** 服务器 SA 缺少 Role——重新应用此 overlay 并确认跨命名空间 RoleBinding 的主题命名空间是 `omnigent`。
- **运行器 Pod 卡在 `CreateContainerConfigError`：** `secret_name` Secret（`omnigent-creds`）在运行器命名空间中不存在——其 `envFrom` 是非可选的，因此 Pod 无法启动。创建它（参见 [Apply](#apply)）。
- **主机上线但会话挂起 / 第一条消息 403：** 服务器正在使用内置 `accounts`