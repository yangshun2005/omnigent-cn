# 平台资源

用于 Omnigent Web UI 包装器的共享原生平台资源。

- `AppIcon.icon` 是应用图标的 Apple Icon Composer 源文件。
  iOS 项目直接引用它。Electron 使用 `electron/icons/` 中生成的构建产物（`Assets.car`、`icon.icns`、`icon.png` 和
  `icon.ico`），因此打包不需要 Xcode 26。
- `logos/` 包含设置屏幕的 Logo SVG 文件。Electron 在运行时从
  `platform-assets` 加载它们；iOS 将它们符号链接到其资源目录中，以便 SwiftUI 设置屏幕使用相同的源文件。