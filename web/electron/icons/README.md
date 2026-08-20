# 应用图标

- `../../platform-assets/AppIcon.icon` — Apple 平台图标的源文件：一个 Apple Icon Composer 包（分层图像 + 渐变背景），由 Electron 和 iOS 共享。
- `Assets.car` + `icon.icns` — 由 `actool` 从 `AppIcon.icon` 编译生成（已检入仓库，因此构建无需 Xcode 26+）。`Assets.car` 在 macOS 26+ 上提供原生动态图标（液态玻璃、浅色/深色/着色）；`icon.icns` 是旧版 macOS 使用的静态回退图标，也用作 electron-builder 的 `mac.icon`。`build/afterPack.js` 钩子会将 `Assets.car` 复制到应用包中，`CFBundleIconName=AppIcon`（在 `mac.extendInfo` 中）告诉 macOS 查找该图标。electron-builder 目前尚不支持原生 `.icon` 格式 — 请参阅 https://github.com/electron-userland/electron-builder/issues/9254。
- `icon.ico` / `icon.png` — Windows / Linux 图标。

## 编辑 AppIcon.icon 后重新生成

需要 Xcode 26+（actool 支持 Icon Composer `.icon` 格式）：

```bash
cd web/electron/icons
TMP=$(mktemp -d)
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun actool ../../platform-assets/AppIcon.icon \
  --compile "$TMP" --platform macosx --minimum-deployment-target 11.0 \
  --app-icon AppIcon --output-partial-info-plist "$TMP/partial.plist"
cp "$TMP/Assets.car" Assets.car
cp "$TMP/AppIcon.icns" icon.icns
rm -rf "$TMP"
```