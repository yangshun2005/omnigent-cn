# Omnigent for VS Code

一个极简的 VS Code 扩展，可在编辑器内打开你**正在运行的本地 Omnigent 服务器**——一个编辑器侧边窗格，以 iframe 方式嵌入你在 `http://127.0.0.1:6767` 看到的同一界面。它是本地服务器现有 HTTP API（`server/API.md`）的轻量客户端；服务器端无需运行任何新内容。

这是第一个刻意保持小体量的捐赠（跟踪 [omnigent-ai/omnigent#1219](https://github.com/omnigent-ai/omnigent/issues/1219)）：本地主机发现、编辑器 iframe 窗格以及活动栏/编辑器标题图标。会话、差异对比、发送选中内容以及远程/嵌入式渲染目前有意不在范围内。

## 工作原理

- 激活时，扩展通过 `~/.omnigent/local_server.pid` 和 `/health` 探测发现本地运行的服务器（或在设置为 localhost URL 时使用 `omnigent.serverUrl`）。
- Omnigent 活动栏视图提供 **Open Omnigent** 按钮。**Omnigent: Open** 命令（`omnigent.open`）——也位于编辑器标题栏和命令面板中——打开一个嵌入运行中服务器的编辑器侧边窗格。
- iframe 路径仅用于**本地**服务器；本地服务器是回环地址且无需认证，因此 iframe URL 中永远不会出现令牌。

## 设置

| 设置项 | 默认值 | 用途 |
|---|---|---|
| `omnigent.serverUrl` | `""` | 手动 **localhost** 服务器 URL 覆盖（例如 `http://127.0.0.1:6767`）；为空 = 自动发现。此版本不支持非 localhost URL。 |

## 已知限制

在 macOS 上，VS Code 不会将 `Cmd+A/C/V` 按键传递到 webview 内的跨源 iframe 中，因此通过键盘粘贴到嵌入应用的输入框在该平台上无法工作。这是 VS Code 的上游问题，无法从扩展的 iframe 渲染路径修复——参见 microsoft/vscode#129178 和 microsoft/vscode#182642。（页面上的复制按钮和 `navigator.clipboard` 路径仍然有效。）

## 构建 / 测试 / 打包

```bash
pnpm install --frozen-lockfile
pnpm run type-check   # tsc --noEmit
pnpm run test         # vitest run
pnpm run build        # esbuild -> dist/extension.js
pnpm run package      # @vscode/vsce package -> omnigent-vscode-<version>.vsix
```

通过扩展视图 → “从 VSIX 安装…”安装生成的 `.vsix` 文件。`.vsix` 运行时为 `dist/extension.js` + `media/`。

## 目录结构

```
src/
├── extension.ts        # activate()/deactivate() — 连接发现 + 面板 + 命令 + 视图
├── commands/openPanel.ts  # omnigent.open 命令
├── panel/              # EditorPanelController、host.ts（渲染）、iframeHtml.ts、csp.ts
├── config/             # 设置 + localhost 服务器目标解析
└── discovery/          # 本地服务器发现（pidfile / health / liveness）
```

基于 Apache-2.0 许可（参见 `LICENSE`）。根据仓库的 `CONTRIBUTING.md`，贡献需要 DCO 签署（`git commit -s`）。