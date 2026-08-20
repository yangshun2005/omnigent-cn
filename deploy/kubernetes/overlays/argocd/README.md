# ArgoCD overlay

通过 ArgoCD 使用 Kubernetes 沙箱提供商部署 Omnigent。此 overlay
在 [`sandbox-runners`](../sandbox-runners/README.md) overlay 的基础上添加了安全注解：

- **命名空间和制品 PVC 上设置 `Prune=false`**，防止意外清理或删除 Application 时级联删除操作者创建的 Secrets 和 runner Pods。
- **Ingress 位于 wave 1**，使其健康检查（需要 ingress 控制器）不会阻塞其余资源的同步。

ArgoCD 内置的 kind 排序已按依赖顺序应用资源（Namespace → SA → Role → ConfigMap → Secret → Service → Deployment → Ingress），
因此无需为每个资源显式指定 sync-wave 顺序。

ArgoCD 原生渲染 Kustomize——无需插件或 Helm chart。

## 快速开始

1. **Fork 仓库** —— ArgoCD 从 Git 读取，而非本地磁盘。以下所有编辑
   都需在你的 fork 中进行，并必须提交并推送到 `targetRevision` 指定的分支（默认：`HEAD` / 你的默认分支）。

2. **替换占位符 Secrets** —— `base/secret.yaml` 中带有 `changeme` 值。在你的 fork 中设置真实值并提交：

   ```yaml
   # deploy/kubernetes/base/secret.yaml
   DATABASE_URL: "postgresql+psycopg://user:pass@your-db-host:5432/omnigent"
   OMNIGENT_ACCOUNTS_COOKIE_SECRET: "<运行: openssl rand -hex 32>"
   ```

   对于生产环境，请在外部管理 `omnigent-secrets`（使用 sealed-secrets 或
   external-secrets），并通过 `$patch: delete` 将 `secret.yaml` 从 overlay 渲染中移除——参见 `openshift/kustomization.yaml:12-20` 中的模式。
   Application 的 `ignoreDifferences` 条目可防止 `selfHeal` 将带外编辑的此 Secret 数据还原。

3. **配置服务器认证** —— 默认的 `accounts` 认证方式会拒绝受管 runner 的回拨（`403`）。请为服务器配置 **header 或 OIDC 认证**，或使用单用户模式。参见
   [`sandbox-runners/README.md` § 服务器认证](../sandbox-runners/README.md#server-auth-managed-hosts)。

4. **设置你的域名** *（可选）* —— 替换 `base/ingress.yaml` 中的 `omnigent.example.com`。如需完全跳过 Ingress，可在你的 fork overlay 中添加 `$patch: delete`（参见 `openshift/kustomization.yaml:12-20` 中的模式——不要删除 `base/ingress.yaml` 本身，因为它被所有 overlays 共享）。

5. **编辑并应用 Application CR：**

   ```bash
   # 在 application.yaml 中，将 repoURL 设置为你的 fork，targetRevision 设置为
   # 你推送的分支：
   kubectl apply -f deploy/kubernetes/overlays/argocd/application.yaml
   ```

6. **等待同步** —— ArgoCD 异步创建命名空间（无 webhook 时最多
   3 分钟）。在创建 harness Secret 之前请等待：

   ```bash
   kubectl wait --for=jsonpath='{.status.phase}'=Active \
     namespace/omnigent-sandboxes --timeout=300s
   ```

7. **创建 harness-credentials Secret** —— runner Pods 的 LLM API 密钥。
   不存放在 Git 中（凭据不属于那里）：

   ```bash
   kubectl create secret generic omnigent-creds -n omnigent-sandboxes \
     --from-literal=ANTHROPIC_API_KEY=sk-ant-... \
     --from-literal=OPENAI_API_KEY=sk-...
   ```

   对于生产环境，请使用
   [sealed-secrets](https://github.com/bitnami-labs/sealed-secrets) 或
   [external-secrets](https://external-secrets.io/) 进行管理。

## ArgoCD 不会创建的内容

ArgoCD 不会*创建*以下资源——但它**拥有这些资源所在的命名空间**。删除 Application（使用默认 finalizer）将删除两个命名空间及其内部的所有内容，包括：

- **`omnigent-creds` Secret**（上述第 7 步）——缺少它时，runner Pods 会卡在 `CreateContainerConfigError`。参见 [sandbox-runners README](../sandbox-runners/README.md#apply) 了解需要设置哪些密钥。
- **OIDC / 外部认证 Secrets** —— 如果你为服务器配置 OIDC 前端，请单独创建提供商 Secret（参见 [base README](../../README.md#use-your-own-idp-instead-oidc--optional)）。

`Prune=false` 注解在**同步**期间保护命名空间和 PVC（防止 Git 重命名导致的意外清理），但 Application finalizer 在**删除**时会绕过这些注解。若要让 `kubectl delete application` 孤立资源而非级联删除，请从 `application.yaml` 中移除 `resources-finalizer.argocd.argoproj.io` finalizer。

## 自动同步的行为

- **`prune: true`** —— 从 Git 中移除的资源将在下次同步时从集群中删除。命名空间和 PVC 上的 `Prune=false` 注解使其豁免。
- **`selfHeal: true`** —— 手动修改集群将被还原以匹配 Git。`omnigent-secrets` 和 `omnigent-artifacts` 上的 `ignoreDifferences` 使其数据豁免，因此带外的凭据编辑和卷扩容会被保留。
- **删除 Application** —— 使用 finalizer 时，将删除两个命名空间、制品 PVC 及其内部所有内容。不使用 finalizer 时，所有内容将被孤立。

## 自定义

Fork 仓库、编辑、提交并推送——ArgoCD 将在下次同步时获取更改。常见调整：

- **沙箱配置** —— `../sandbox-runners/sandbox-config.yaml`（命名空间、镜像、节点选择器、资源限制、PVC 挂载）。注意：ConfigMap 的更改需要重启 Pod 才能生效（服务器在启动时读取配置）。使用带名称后缀哈希的 `configMapGenerator` 可触发自动滚动更新，或在同步后手动重启 Deployment。
- **服务器资源** —— `../../base/deployment.yaml`。
- **Ingress** —— `../../base/ingress.yaml`（主机名、TLS、注解）。如需移除 Ingress，请在 overlay 中添加 `$patch: delete`（参见 `openshift/kustomization.yaml`）。
- **集群内 Postgres** —— 使用 `overlays/openshift-postgres/` 作为组合两个共享 base 的 overlays 的参考；将 `../postgres/` 作为直接资源添加会导致重复 base 错误。或者，单独应用 Postgres StatefulSet。

## ApplicationSet（多环境）

对于 staging/production 环境拆分，请使用 ArgoCD
[ApplicationSet](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/)
配合列表生成器。将每个条目指向不同的 `targetRevision`（分支），或为每个环境 fork overlay 目录并配置各自的配置值。