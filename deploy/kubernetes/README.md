# 在 Kubernetes 上部署 Omnigent

使用 Kustomize 将 Omnigent 部署到任何 Kubernetes 集群。这些清单会拉取预构建镜像，并设置持久化卷和健康检查。它们还包含一个 Ingress，以便您可以通过 HTTPS 在公共 Web 地址上提供服务，但该部分是可选的——仅当人们需要通过互联网访问服务器时才需要，并且它会引入两个额外的附加组件（ingress-nginx 和 cert-manager）。对于本地或开发用途，请忽略它，并使用 `kubectl port-forward` 连接（参见[验证部署](#验证部署)）。

## 预置内容

- **Deployment** — 单副本 Pod，运行 `ghcr.io/omnigent-ai/omnigent-server`，在 8000 端口提供服务。
- **Service** — ClusterIP，端口 80 → 8000。
- **Ingress** *（可选）* — 通过 HTTPS 在公共 Web 地址上提供服务，使用 cert-manager 管理证书。如果服务器不面向互联网，请跳过此项。
- **PVC** — 10 Gi 卷，挂载于 `/data/artifacts`，用于工件存储、生成的 Cookie 密钥和管理员凭据。
- **ConfigMap + Secret** — 环境配置和数据库凭据。

## 前提条件

- 一个 Kubernetes 集群（1.25+）
- 支持 Kustomize 的 `kubectl`（`kubectl kustomize` 或独立的 `kustomize`）
- 一个 PostgreSQL 数据库（托管或集群内——见下文）
- *仅当您将服务器部署到公共 Web 地址时：* 一个 Ingress 控制器（例如 ingress-nginx）和 cert-manager

### 安装用于 Ingress 和证书管理的集群附加组件（可选）

除非您要将服务器部署到公共 Web 地址，否则请跳过此步骤。（对于本地或开发用途，您可以使用 `kubectl port-forward` 访问它，或者让您自己的负载均衡器或代理处理 HTTPS。）否则，如果您的集群尚未安装 Ingress 控制器和 cert-manager，请安装它们（按需固定版本）：

```bash
# ingress-nginx — 使用与您的集群匹配的提供商清单
# （这是 kind 的；对于 EKS/GKE/AKS，请使用该提供商的清单或 Helm chart）：
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# cert-manager：
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml

# 等待两者就绪：
kubectl wait -n ingress-nginx --for=condition=Ready pod \
  -l app.kubernetes.io/component=controller --timeout=180s
kubectl wait -n cert-manager --for=condition=Available deployment --all --timeout=180s
```

### 创建 cert-manager Issuer（可选）

除非您使用 Ingress，否则请跳过此步骤。cert-manager 会从名为 `letsencrypt-prod` 的 `ClusterIssuer` 获取 Ingress 的 HTTPS 证书（`base/ingress.yaml` 中的 `cert-manager.io/cluster-issuer` 注解）。该 Issuer **不**随附于此——请在部署前创建一个，或修改注解以匹配您已有的 Issuer。两种常见选择：

```yaml
# 生产环境 — 来自 Let's Encrypt 的真实证书
# （需要公共域名和可从互联网访问的 Ingress）：
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: you@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            ingressClassName: nginx
```

```yaml
# 本地 / 开发环境 — 自签名（无需公共 DNS；浏览器会发出警告）：
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  selfSigned: {}
```

使用 `kubectl apply -f <file>` 应用您选择的 Issuer。如果没有它，cert-manager 会记录 `IssuerNotFound` 且不会签发证书（服务器仍会运行——仅 TLS 受影响）。

## 发布功能

发布功能是部署级别的，默认关闭。在 `base/configmap.yaml` 中设置逗号分隔的 `OMNIGENT_FEATURES` 值，应用您的 Kustomize 目标，然后重启 Deployment，以便每个 Pod 都能获得一次全新的启动快照：

```bash
kubectl kustomize deploy/kubernetes/base/ | kubectl apply -f -
kubectl rollout restart deployment/omnigent
kubectl rollout status deployment/omnigent
```

移除某个功能后，使用相同的重启操作进行回滚。有关已知键，请参阅 [`designs/FEATURE_FLAGS.md`](../../designs/FEATURE_FLAGS.md)。

## 使用外部数据库部署

当您拥有托管的 Postgres（RDS、Cloud SQL、Neon 等）时，请使用此路径。

1. **编辑 Secret** — 设置您真实的 `DATABASE_URL` 并生成一个 Cookie 密钥：

   ```bash
   # deploy/kubernetes/base/secret.yaml
   DATABASE_URL: "postgresql+psycopg://user:pass@your-db-host:5432/omnigent"
   OMNIGENT_ACCOUNTS_COOKIE_SECRET: "$(openssl rand -hex 32)"
   ```

2. **设置您的域名** *（如果您不使用 Ingress，请跳过）* — 将 `base/ingress.yaml` 中的 `omnigent.example.com` 替换为您的域名，并确保 `letsencrypt-prod` ClusterIssuer 存在（参见[创建 cert-manager Issuer](#创建-cert-manager-issuer)）。

3. **应用：**

   ```bash
   kubectl kustomize deploy/kubernetes/base/ | kubectl apply -f -
   ```

4. **创建第一个管理员。** 打开应用（通过您的 Ingress 主机名，或使用 port-forward 快速检查——参见[验证部署](#验证部署)）。使用默认的 `accounts` 提供商，第一个访问者将认领该实例：设置界面会提示输入用户名和密码，最先完成此操作的人将成为管理员。

## 使用集群内 Postgres 部署

`overlays/postgres/` overlay 添加了一个单副本 Postgres 16 StatefulSet，带有自己的 10 Gi PVC。适用于开发/测试集群。

1. **编辑 Secrets** — 在 `overlays/postgres/secret-patch.yaml` 中，将 `changeme` 替换为真实密码：

   ```bash
   POSTGRES_PASSWORD: "<strong-password>"
   DATABASE_URL: "postgresql+psycopg://omnigent:<strong-password>@postgres:5432/omnigent"
   OMNIGENT_ACCOUNTS_COOKIE_SECRET: "$(openssl rand -hex 32)"
   ```

2. **设置您的域名** *（如果您不使用 Ingress，请跳过）* — 编辑 `base/ingress.yaml` 中的主机名，并确保 `letsencrypt-prod` ClusterIssuer 存在（参见[创建 cert-manager Issuer](#创建-cert-manager-issuer)）。

3. **应用：**

   ```bash
   kubectl kustomize deploy/kubernetes/overlays/postgres/ | kubectl apply -f -
   ```

## 使用 OpenShell 沙箱部署

`overlays/openshell/` overlay 将服务器配置为为托管会话提供 [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) 沙箱，并在网关使用 Kubernetes 计算驱动时，包含 [kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) CRD 的 RBAC。

1. **编辑 ConfigMap 补丁** — 将 `OMNIGENT_SANDBOX_SERVER_URL` 设置为沙箱将回拨的公共 URL，并可选择将 `OPENSHELL_GATEWAY` 设置为特定的网关名称：

   ```bash
   # deploy/kubernetes/overlays/openshell/configmap-patch.yaml
   OMNIGENT_SANDBOX_SERVER_URL: "https://omnigent.example.com"
   OPENSHELL_GATEWAY: "my-gateway"
   ```

2. **编辑 Secrets** — 在 `overlays/openshell/secret-patch.yaml` 中，设置数据库 URL、Cookie 密钥以及您的 harness 所需的 LLM API 密钥：

   ```bash
   DATABASE_URL: "postgresql+psycopg://omnigent:<password>@your-db-host:5432/omnigent"
   OMNIGENT_ACCOUNTS_COOKIE_SECRET: "$(openssl rand -hex 32)"
   ANTHROPIC_API_KEY: "sk-ant-..."
   ```

3. **网关访问** — 服务器 Pod 需要访问 OpenShell 网关的 gRPC 端点。如果网关在集群内运行，请确保 NetworkPolicy 允许访问（附带的策略允许 443 端口的所有出站流量——请按需收紧）。如果网关将其配置/TLS 材料存储在 Secret 中，请在 `omnigent` 命名空间中创建 `openshell-gateway-config`，Deployment 会将其挂载到 `~/.config/openshell`。

4. **安装 agent-sandbox CRD** *（可选）* — 如果 OpenShell 网关委托给 kubernetes-sigs/agent-sandbox 控制器：

   ```bash
   kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/agent-sandbox/main/config/crd/bases/sandbox.agent.k8s.io_agentsandboxes.yaml
   ```

   该 overlay 的 RBAC 已授予服务器的 ServiceAccount 管理 `AgentSandbox` 资源的权限。

5. **应用：**

   ```bash
   kubectl kustomize deploy/kubernetes/overlays/openshell/ | kubectl apply -f -
   ```

对于 OpenShell + 集群内 Postgres，请将 postgres overlay 叠加在其上（在新的 kustomization 中组合两个 base，或单独应用 postgres StatefulSet）。有关沙箱侧出站允许列表（服务器 URL + LLM 提供商主机），请参见[网络出站策略](../openshell/README.md#network-egress-policy)。

## 构建 UBI 镜像（Red Hat / OpenShift）

对于需要 UBI 兼容容器的 RHEL 和 OpenShift 环境，请使用 Dockerfile 的 UBI 变体。它使用 Red Hat Universal Base Image 9（`ubi9/python-312`、`ubi9/nodejs-20`），并默认以非 root 用户（UID 1001）身份运行服务器——开箱即兼容 OpenShift 的 `restricted-v2` SCC。

```bash
# 从仓库根目录
docker build -t omnigent-server:ubi -f deploy/docker/Dockerfile.ubi .
```

然后，通过修补 Deployment 或将您的 ImageStream 指向该镜像，在 OpenShift overlay 中引用该镜像。

## 在 Red Hat OpenShift 上部署

`overlays/openshift/` overlay 将 Ingress 替换为 OpenShift Route（边缘 TLS，由平台管理），并添加了与 `restricted-v2` 兼容的 SecurityContext。无需 Ingress 控制器或 cert-manager 附加组件。

1. **编辑 Secret** — 在 `base/secret.yaml` 中（与外部数据库路径相同）。

2. **设置您的 Route 主机名** — 将 `overlays/openshift/route.yaml` 中的 `omnigent.apps.example.com` 替换为您集群的 apps 域名。

3. **应用：**

   ```bash
   kubectl kustomize deploy/kubernetes/overlays/openshift/ | oc apply -f -
   ```

对于 OpenShift 上的集群内 Postgres，请改用 `overlays/openshift-postgres/`——它组合了 Postgres StatefulSet、OpenShift Route 和受限安全上下文：

```bash
# 首先使用真实密码编辑 overlays/openshift-postgres/secret-patch.yaml
kubectl kustomize deploy/kubernetes/overlays/openshift-postgres/ | oc apply -f -
```

## 按需沙箱运行器

`overlays/sandbox-runners/` overlay 启用了 **`kubernetes`** 托管沙箱提供商：`host_type: managed` 会话会生成一个运行器 Pod，该 Pod 以 `omnigent host` 作为其入口点，并通过启动令牌隧道回拨。它添加了一个专用的运行器命名空间、一个最小权限的服务器 SA（限定 Pod + Secret 权限，**无 `pods/exec`**）以及 `sandbox:` 服务器配置。该 overlay 会替换为官方的 `omnigent-server-kubernetes` 镜像变体，该变体添加了提供商导入的 `kubernetes` 客户端扩展（基础服务器镜像省略了它）。完整指南请参见 `overlays/sandbox-runners/README.md`。

```bash
kubectl apply -k deploy/kubernetes/overlays/sandbox-runners
# 然后创建 omnigent-creds harness Secret（参见 overlay README）
```

**凭据与认证** — 两个独立的问题，不要混淆：

- **服务器认证。** 使用 `header`/`oidc` 认证或单用户模式为服务器提供前端；内置的 `accounts` 模式会拒绝按会话运行器的回拨（`403`），这是所有沙箱提供商共有的框架级限制——参见[认证](../README.md#auth)。
- **模型密钥**（`ANTHROPIC_API_KEY` / `CLAUDE_CODE_OAUTH_TOKEN` / `OPENAI_API_KEY` / `GIT_TOKEN` / …）通过 `omnigent-creds` Secret 注入到每个运行器 Pod 中。

两者在 [`overlays/sandbox-runners/README.md`](overlays/sandbox-runners/README.md#server-auth-managed-hosts) 中有详细说明。

## 使用 ArgoCD 部署

`overlays/argocd/` overlay 将 ArgoCD 安全注解（有状态资源上的 `Prune=false`、操作员管理的 Secrets 的 `ignoreDifferences`）添加到 `sandbox-runners` 上。ArgoCD 原生渲染 Kustomize——无需插件。

**前提条件：** Fork 仓库并替换您 Fork 中 `base/secret.yaml` 的占位值（ArgoCD 从 Git 读取，而非您的磁盘）。默认的 `accounts` 认证提供商拒绝托管运行器回拨——请使用 header/OIDC 认证或单用户模式（参见 [sandbox-runners README § 服务器认证](overlays/sandbox-runners/README.md#server-auth-managed-hosts)）。

```bash
# 1. 编辑 application.yaml — 将 repoURL 设置为您的 Fork，targetRevision 设置为您的
#    分支 — 然后应用：
kubectl apply -f deploy/kubernetes/overlays/argocd/application.yaml

# 2. 等待 ArgoCD 创建运行器命名空间（无 webhook 时最多 3 分钟）：
kubectl wait --for=jsonpath='{.status.phase}'=Active \
  namespace/omnigent-sandboxes --timeout=300s

# 3. 创建 harness 凭据 Secret（参见 sandbox-runners README）：
kubectl create secret generic omnigent-creds -n omnigent-sandboxes \
  --from-literal=ANTHROPIC_API_KEY=sk-ant-... \
  --from-literal=OPENAI_API_KEY=sk-...
```

对于生产环境，请使用 [sealed-secrets](https://github.com/bitnami-labs/sealed-secrets) 或 [external-secrets](https://external-secrets.io/) 管理 `omnigent-creds`。完整指南请参见 [`overlays/argocd/README.md`](overlays/argocd/README.md)。

## 验证部署

检查 rollout 并在没有公共域名的情况下访问服务器：

```bash
kubectl get pods -n omnigent          # omnigent（以及使用 overlay 时的 postgres）→ Running
kubectl rollout status deploy/omnigent -n omnigent
kubectl logs -n omnigent deploy/omnigent          # 服务器日志

# Port-forward Service 并在本地打开应用：
kubectl port-forward -n omnigent svc/omnigent 8000:80
# → http://localhost:8000   （健康检查：curl localhost:8000/health → {"status":"ok"}）
```

首次启动会在服务器开始监听之前运行数据库迁移；如果在此窗口期间活跃探针触发，Pod 可能会重启一次（参见[资源规格](#资源规格)）。

要测试 Ingress 本身而不是 port-forward，请将其主机名指向一个已解析到 localhost 的域名——`omnigent.localtest.me` 或 `<node-ip>.sslip.io`——使用上面的自签名 Issuer，并通过 Ingress 控制器的已发布端口访问它。

## 后续步骤：连接主机

服务器是控制平面——代理在向其注册的**主机**上运行。全新的部署没有主机，因此请至少连接一台机器：

```bash
omnigent login https://omnigent.example.com          # 认证 CLI
omnigent host  --server https://omnigent.example.com # 注册此机器
```

当您开始新聊天时，该主机将出现在 Web UI 中。完整的 host/auth 参考请参见[主 README](../../README.md)。

## 使用您自己的 IdP（OIDC）— 可选

可选。默认的 `accounts` 提供商（用户名 + 密码）开箱即用；仅当您希望将认证委托给外部 OIDC 提供商时才使用此选项。将 OIDC 环境变量添加到 Secret：

```bash
kubectl create secret generic omnigent-oidc -n omnigent \
  --from-literal=OMNIGENT_AUTH_PROVIDER=oidc \
  --from-literal=OMNIGENT_OIDC_ISSUER=https://github.com \
```