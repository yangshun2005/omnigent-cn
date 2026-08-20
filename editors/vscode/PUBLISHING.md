# 发布 Omnigent VS Code 扩展

本目录包含 Omnigent VS Code 扩展。该扩展在共享的 **`databricks`** VS Code Marketplace 发布者（以及 `databricks` Open VSX 命名空间）下发布，这意味着发布流程需经过 Databricks 安全加固的发布路径——本仓库直接发布被策略阻止。

工作分为两部分：

- **本仓库** 构建一个 SHA256 校验的 `.vsix` 文件，并将其附加到 GitHub 发布版本中。此处不存放任何 Marketplace 令牌。
- **Databricks 内部安全发布仓库** 下载该 `.vsix` 文件，验证校验和，进行扫描，并发布到 VS Code Marketplace 和 Open VSX。该仓库持有令牌和审批门禁。

安全仓库中现有的两个工作流是参考：Databricks VS Code 扩展发布流程（需要适配的流程）和 omnigent 的 PyPI 发布流程（该流程已跨组织检出 `omnigent-ai/omnigent`）。维护者：仓库名称和工作流路径见维护者发布运行手册。

## 发布步骤

不手动推送标签——版本从经过审查的 PR 流入 `.vsix` 和发布标签，因此它们不会出现分歧。`.vsix` 是从**冻结的 `release/vscode-v<version>` 分支**构建的，而不是 `main` 分支，因此发布期间提交到 `main` 的代码不会泄漏到构建产物中。两个分发工作流默认 `dry_run: true`；将其切换为 `false` 以实际推送分支/创建发布版本。

1. **创建发布分支。** 运行 **VS Code Extension Release PR** 工作流（`vscode-release-pr.yml`），指定目标版本（例如 `0.2.0`）和 `dry_run: false`。该工作流创建 `release/vscode-v0.2.0` 分支，更新 `editors/vscode/package.json`，起草 `CHANGELOG.md` 部分，并打开一个 `Release (vscode): v0.2.0` PR。（`dry_run: true` 运行仅在运行摘要中显示差异，不推送。）审查 PR——但**先不要合并**。
2. **构建草稿发布版本。** 运行 **VS Code Extension Release** 工作流（`vscode-extension-release.yml`），指定**相同版本**和 `dry_run: false`。该工作流检出 `release/vscode-v0.2.0` 分支（不是 `main`），验证分支的 `package.json` 匹配，构建 `.vsix` + `.sha256` 文件，并创建一个**草稿** `vscode-v<version>` 发布版本（一个专用的标签命名空间，与 Python 发布标签 `v[0-9]*` 分开）。`dry_run: true` 运行仅构建和校验，不创建发布版本。
3. **发布草稿版本。** 工作流将发布版本保留为草稿：它不公开，`vscode-v<version>` git 标签在您发布之前不会创建。在 GitHub 上，打开仓库的 **Releases** 页面，找到草稿，确认附加的 `.vsix` + `.sha256` 文件和说明无误，然后点击 **Publish release**。发布会在冻结分支提交上创建标签，并使发布版本可供安全仓库工作流下载。
4. **将发布 PR 合并到 `main`**（现在标签已创建），以便版本更新和 CHANGELOG 进入 `main`。
5. **本地冒烟测试 `.vsix` 文件。** 从已发布的版本下载 `.vsix` 文件，安装到干净的 VS Code 中，然后确认扩展能够激活并打开本地服务器：

   ```bash
   gh release download vscode-v<version> --repo omnigent-ai/omnigent --pattern '*.vsix'
   code --install-extension omnigent-vscode-<version>.vsix
   ```

   重新加载 VS Code，启动本地服务器（`omnigent server`），并运行 **Omnigent: Open** 命令——确认它打开一个编辑器面板，显示运行中服务器的 UI（而不是空白面板或错误）。这可以在任何内容到达 Marketplace 之前捕获打包问题（缺少文件、损坏的 bundle）。
6. **发布到 Marketplace。** 在安全发布仓库中分发 `omnigent-vscode.yml`（一旦存在），指向 `vscode-v<version>` 标签；先以 `dry-run: true` 运行，然后正式发布。

实现此功能的一次性设置如下所示。

## 设置（一次性）


| #   | 步骤                                                                                                                                                                                                                                                                                                                                           | 位置                                                                                                                                                                       | 阻塞于          |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| 1   | 在 `package.json` 中设置 `"publisher": "databricks"`                                                                                                                                                                                                                                                                                              | `editors/vscode`                                                                                                                                                            | — (已完成)            |
| 2   | 维护 `CHANGELOG.md`（移除 Jira 引用，保留 GitHub Issue 引用）                                                                                                                                                                                                                                                                                  | `editors/vscode`                                                                                                                                                            | — (已完成)            |
| 3   | 验证构建：`pnpm install --frozen-lockfile && pnpm run build && pnpm run package` → 生成有效的 `.vsix` 文件                                                                                                                                                                                                                                                                 | 本地 / CI                                                                                                                                                                  | — (已完成)            |
| 4   | 发布 PR 工作流更新版本 + CHANGELOG；手动分发发布工作流构建 `.vsix` 文件并将其（+`.sha256`）附加到草稿 GitHub 发布版本                                                                                                                                                                                | `.github/workflows/vscode-release-pr.yml`, `vscode-extension-release.yml`                                                                                                   | — (已完成)            |
| 5   | 请求 DECO 在 `databricks` 发布者下注册 `omnigent-vscode`，并添加专用的 `OMNI_VSCE_TOKEN` / `OMNI_OVSX_PAT` 密钥（以及用于审查门禁的 `omnigent-vscode-marketplace` 环境）                                                                                                                                    | Slack `#dev-ecosystem-discuss` ([https://databricks.slack.com/archives/C01KSAWFXG8/p1782971196701749](https://databricks.slack.com/archives/C01KSAWFXG8/p1782971196701749)) | 人工审批      |
| 6   | 在安全仓库中添加 `omnigent-vscode.yml` 发布工作流，适配现有的 Databricks VS Code 扩展工作流——该工作流已在一个工作流中完成下载 → 扫描 → `vsce publish` + `ovsx publish` | 内部安全发布仓库                                                                                                                                            | DECO 授权 (步骤 5) |
| 7   | 填充专用的 `OMNI_VSCE_TOKEN` + `OMNI_OVSX_PAT` 密钥；在 `go/npp-release-status` 中注册行；在 `#unblock-releases-public` 中获得签字                                                                                                                                                                                       | 安全仓库 + Slack                                                                                                                                                         | 步骤 5–6           |


步骤 1–4 已在本仓库中完成。步骤 5–7 需要 DECO 授权和安全仓库参考工作流。

## 安全仓库工作流注意事项

- `databricks-vscode.yml` 使用 `gh release download -R databricks/databricks-vscode` 从发布版本下载 `.vsix` 文件。omnigent 变体必须将 `-R` 指向 `omnigent-ai/omnigent`，并放宽文件名检查（它硬编码了 `databricks-*-${VERSION}.vsix`；我们的是 `omnigent-vscode-*.vsix`）。
- 我们自己编写 `omnigent-vscode.yml`——这是我们自己的流水线，不是 `databricks-vscode.yml` 的 Fork，因此我们只需编写它以期望我们的 `vscode-v*` 标签。`databricks-vscode.yml` 仅作为结构模板；其 `Validate tag format` 步骤硬编码了 `^release-v([0-9]+\.[0-9]+\.[0-9]+)$`，这是*他们*的约定——复制该步骤时，请将正则表达式改为匹配 `vscode-v*`。唯一必须一致的是我们的两端（`vscode-extension-release.yml` 和 `omnigent-vscode.yml`），而这两端都由我们控制。
- 从公共 `omnigent-ai/omnigent` 仓库跨组织获取已是可接受的模式——`omnigent.yml` 为 PyPI 发布检出 `omnigent-ai/omnigent`。因此，从加固运行器读取公共 omnigent 发布版本不是新的阻塞项。
- Marketplace 发布读取**专用的 `OMNI_VSCE_TOKEN` / `OMNI_OVSX_PAT` 密钥**，与 databricks-vscode 的 `VSCE_TOKEN` / `OVSX_PAT` 分开。相同的 `databricks` 发布者，但使用不同的令牌，以便两个团队的发布计划和强制性的发布后撤销步骤永远不会冲突。（注意：仅使用 GitHub `environment:` 不会隔离仓库级密钥——不同的密钥名称才是隔离令牌的关键。作业还绑定了一个 `omnigent-vscode-marketplace` 环境，用于独立的审查门禁。）DECO 必须在首次发布前添加这些密钥（步骤 5）。