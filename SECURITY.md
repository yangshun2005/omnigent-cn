# 安全政策

如需报告安全漏洞，请使用
[GitHub 私有安全公告](https://github.com/omnigent-ai/omnigent/security/advisories/new)。

请勿针对安全问题公开 Issue，且在任何报告中都不要包含真实的
凭据、令牌或客户数据。

## 贡献者 PR 安全门禁

针对不受信任的 PR 的 CI 被置于确定性安全扫描之后，以确保在差异（diff）经过审查之前，不受信任的代码不会被检出、构建或运行在我们的运行器上——也不会触碰 Actions 缓存。该流程分为两个部分，以便扫描工作仅在**每个 PR 上执行一次**：

- **`.github/workflows/security-scan.yml`** — 在 `pull_request` 上运行一次确定性扫描，并生成 `Security Scan` 检查。
- **`.github/workflows/security-gate.yml`** — 一个可复用的轮询器，作为每个 CI 工作流（`ci`、`lint`、`e2e`、`e2e-ui`、web 测试）的第一个作业（`gate`）运行；实际作业声明 `needs: gate`。它不会重新扫描——对于不受信任的 PR，它会等待 `Security Scan` 检查并镜像其结果（失败 → 依赖的 CI 作业被跳过）；受信任的作者和非 PR 事件则立即继续。

按信任层级（GitHub `author_association`）：

- **受信任**（`OWNER` / `MEMBER` / `COLLABORATOR`）以及所有非 PR 事件（push、schedule、dispatch）：门禁立即通过，无需扫描。
- **回归贡献者**（`CONTRIBUTOR`）：门禁运行扫描；结果干净则 CI 自动继续，发现问题时则阻止所有 CI。
- **首次贡献者**：GitHub 原生的 *“要求批准后才能运行 Fork PR 工作流”* 仓库设置会先挂起所有工作流，直到维护者点击 **Approve and run**；批准后，门禁的扫描仍然生效。

扫描会检查 PR 差异中是否存在已提交的密钥、密钥外泄形态（同一文件中的密钥命名凭据源加网络汇点、`os.environ` 转储、解码后执行或反向 Shell）、对特权仓库配置的更改（CI 工作流、`.github/MAINTAINER`、`CODEOWNERS`、`.github/scripts`）、CI 工作流滥用（`pull_request_target` + PR 头部检出、未固定版本的 Actions）以及已知的代码执行/混淆模式（semgrep、本地规则集）。它仅对差异进行**静态**分析，并在 Fork PR 上以**无密钥**方式运行，且扫描器本身始终从 `main` 分支运行，因此 PR 无法削弱自身的扫描。

这**不是**合并必需的检查：它门禁的是 CI，而非直接门禁合并按钮。在执行强制时，合并会通过传递关系保持阻塞（被跳过的 pytest/e2e 检查是必需的），且 `Maintainer Approval` 仍然是最终门禁。

它是**阻塞性**的：发现问题会导致 `Security Scan` 检查失败，轮询器镜像该失败，依赖的 CI 作业被跳过。检测器采用快速失败模式，因此一个干净的 PR 必须通过所有检测。

### 维护者豁免

维护者可以通过 **`skip-security-scan`** 标签（与 `skip-e2e-ui-test` 约定相同）豁免特定 PR 的扫描。该豁免仅在满足*维护者生效*条件时才会被认可：标签存在**且** PR 作者是维护者，或维护者最新的决定性审阅为 `APPROVED`。仅标签本身无效——应用标签需要分类访问权限，额外的维护者检查是纵深防御——因此 Fork 贡献者无法自行豁免。标签和审阅状态从 API 读取，决策逻辑在 `main` 分支上的 `should-scan.sh` 中运行，因此 PR 无法修改豁免逻辑。

使用方法：维护者审阅/批准 PR 并应用 `skip-security-scan`；`Security Scan` 检查重新运行并通过，然后被阻塞的 CI 工作流重新运行（或贡献者推送），以便其门禁作业看到现已绿色的扫描结果。在维护者批准有效期间，豁免在多次推送后仍然有效——移除标签（或撤销批准）即可重新启用扫描。