# 更新日志

Omnigent VS Code 扩展的所有重要更改均记录在此。

## [0.1.0]

初始发布版本 — 一个极简的、仅包含 iframe 的客户端，用于连接本地运行的 Omnigent 服务器。

- 在编辑器侧边面板中打开正在运行的本地 Omnigent 服务器。
- **Omnigent: 打开** 命令，可从编辑器标题栏和命令面板中使用，同时活动栏中提供一个带有“打开 Omnigent”按钮的视图。
- 通过 `~/.omnigent/local_server.pid` 自动发现本地服务器，或通过 `omnigent.serverUrl` 设置将扩展指向特定服务器。此版本仅支持本地主机服务器。