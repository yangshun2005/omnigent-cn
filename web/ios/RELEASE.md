# 发布 Omnigent iOS

发布版本使用 [fastlane](https://fastlane.tools) 在本地构建。`beta` lane 会归档已签名的 Release 构建并上传至 TestFlight；`release` lane 则上传至 App Store Connect（仅二进制文件——审核提交是后续步骤）。

## 一次性设置

1. **Xcode 16+**，并已选择命令行工具
   （`xcode-select -p` 应指向你的 Xcode）。
2. **安装 fastlane**（通过 `Gemfile` 固定版本）：
   ```sh
   cd web/ios
   bundle install
   ```
3. 在 [App Store Connect](https://appstoreconnect.apple.com) 中为 bundle ID `ai.omnigent.ios` **创建应用记录**（我的 App → +），如果尚不存在的话。
4. **生成 App Store Connect API 密钥**：用户和访问权限 → 集成 →
   App Store Connect API → 使用 **App 管理员** 角色生成密钥。
   下载 `.p8` 文件（只能下载一次）并将其放置在
   `ios/fastlane/` 目录下——该文件已被 git 忽略。
5. **配置环境变量**：
   ```sh
   cp fastlane/.env.example fastlane/.env
   # 编辑 fastlane/.env：设置 ASC_KEY_ID、ASC_ISSUER_ID、ASC_KEY_PATH
   ```
   `.env` 文件已被 git 忽略，fastlane 会自动加载。这些 lanes
   也接受 `APPLE_API_KEY_ID`、`APPLE_API_ISSUER` 和 `APPLE_API_KEY`
   （`.p8` 文件路径），以便与本地 shell 导出兼容。

## 构建 TestFlight 版本

```sh
cd web/ios
bundle exec fastlane beta
```

此命令会将构建号提升至 TestFlight 上最新构建号的下一个，归档
Release 配置（仅 HTTPS，使用团队 `8RMX4WU6F8` 自动签名），
并上传 `.ipa` 文件。在 Apple 完成处理后，该构建会出现在 App Store Connect → TestFlight 中。

## 版本管理

- **构建号**（`CFBundleVersion = $(CURRENT_PROJECT_VERSION)`）在每次上传时计算为
  `latest_testflight_build_number + 1`，并在归档时通过 xcodebuild
  `CURRENT_PROJECT_VERSION=…` 覆盖注入。仓库中的任何内容都不会被修改，
  因此每次 `beta`/`release` 上传都会获得唯一且单调递增的构建号，
  不会在 git 中产生版本变动。请勿手动修改。
- **市场版本号**（`CFBundleShortVersionString`，当前为 `0.1.0`）是手动设置的。
  在发布新的面向用户的版本时，请在 Xcode 中为 **Omnigent** target 的 Debug 和 Release
  配置同时提升 `MARKETING_VERSION`（或通过 `fastlane increment_version_number`）。
- **应用图标** 是共享的 Icon Composer 源文件，位于
  `platform-assets/AppIcon.icon`，iOS target 直接包含该文件以支持 Liquid Glass 应用图标渲染。

## App Store 提交（后续步骤）

```sh
bundle exec fastlane prod
```

准备 App Store 版本但不提交审核。该 lane 会复用
最新上传的 TestFlight 构建，并上传 `fastlane/metadata` 和
`fastlane/screenshots`。设置
`OMNIGENT_PROD_BUILD_NUMBER=4` 可指定特定的已处理构建。

## 其他命令

- `bundle exec fastlane tests` — 运行 `OmnigentTests` 单元测试套件。
- `bundle exec fastlane screenshots` — 使用 `OmnigentUITests` 快照 target 构建并捕获 App Store 截图到 `fastlane/screenshots` 目录。该 lane 会重新构建 Web UI，通过 `uv` 在非 6767 端口启动一个隔离的本地 Omnigent 服务器，并自动将模拟器连接到该服务器。
- `bundle exec fastlane release` — 上传新二进制文件到 App Store Connect，但不提交审核。在 TestFlight 构建已上传后，建议优先使用 `prod`。
- `bundle exec fastlane lanes` — 列出可用的 lanes。