# Omnigent iOS

Omnigent 的轻量级 SwiftUI/WKWebView 外壳。与 Electron 应用类似，此目标加载服务器托管的 Web UI，而不是随附 SPA 的重复副本。

## 开发

在 Xcode 26 或更高版本中打开 `Omnigent.xcodeproj`，并在 iOS 26 模拟器上运行 `Omnigent` scheme。

调试构建通过启用 `NSAllowsArbitraryLoadsInWebContent` 允许 `http://` Web 内容用于本地开发。发布构建保持 App Transport Security 默认设置，并要求远程服务器使用 `https://`。

## 范围

第一个版本提供原生设置界面、最近服务器、WKWebView 加载、前台本地通知、应用角标更新以及通知点击路由回 SPA。它不实现 APNs、后台轮询或 localhost 代理/CORS 行为。

## 托管应用配置

管理员可以通过托管应用配置预设应用提供的服务器 URL，这样受管用户可以从连接界面选择其组织的服务器，而不是输入 URL。有关已发布的规范（键、错误代码、示例载荷），请参阅 [`docs/managed-app-configuration.md`](docs/managed-app-configuration.md) — 该文档是管理员阅读的内容，因此请保持其与 `ManagedConfiguration.swift` 同步。

支持两种分发渠道：`com.apple.configuration.app.managed` 声明（首选 — 经过验证，错误会报告给管理员）和经典的 `com.apple.configuration.managed` 默认键（任何 MDM，无错误报告）。当两者同时存在时，声明式优先。

预设服务器是提供而非强制：不会自动连接任何内容，用户仍然可以输入任何 URL，并且预设条目永远不会持久化到最近服务器中，因此撤回配置会将其从应用中移除。

实际载荷通过声明式设备管理到达，而模拟器完全无法执行此操作 — 它没有 MDM 注册，`simctl` 也没有配置文件安装命令。要测试 UI，请传入仅限 DEBUG 的启动参数：

```
--omnigent-managed-servers https://one.example.com,https://two.example.com
```

在 scheme 的参数中设置它（Product › Scheme › Edit Scheme › Run › Arguments）以进行手动运行；`ManagedServersUITests` 使用相同的接缝。要从命令行驱动它，请向 `xcodebuild` 询问应用的位置，而不是猜测 DerivedData 路径 — 通常有多个路径，安装过时的路径看起来就像功能不工作一样：

````sh
cd web/ios
DEVICE='platform=iOS Simulator,name=iPhone 17,OS=26.5'
xcodebuild build -project Omnigent.xcodeproj -scheme Omnigent -destination "$DEVICE" -quiet
APP="$(xcodebuild -project Omnigent.xcodeproj -scheme Omnigent -destination "$DEVICE" \
  -showBuildSettings | awk -F' = ' '/ BUILT_PRODUCTS_DIR/{print $2; exit}')/Omnigent.app"

xcrun simctl boot 'iPhone 17' 2>/dev/null
xcrun simctl install booted "$APP"
xcrun simctl launch booted ai.omnigent.ios --omnigent-reset-state \
  --omnigent-managed-servers 'https://omnigent.corp.example.com,https://my-workspace.cloud.databricks.com/ml/omnigents'
````

要测试真实的配置管道而不是测试接缝，请将经典配置推入应用自身的默认设置 — 这与 MDM 写入的键相同，因此应用代码路径没有任何部分是伪造的：

```sh
xcrun simctl spawn booted defaults write ai.omnigent.ios com.apple.configuration.managed \
  '{ serverUrls = ("https://omnigent.corp.example.com", "https://my-workspace.cloud.databricks.com/ml/omnigents"); }'
xcrun simctl terminate booted ai.omnigent.ios
xcrun simctl launch booted ai.omnigent.ios

# 模拟管理员稍后更改：重写键，然后离开并重新进入应用。
# 进程外写入不会通知应用，因此列表会在下次变为活动状态时重新读取。
xcrun simctl spawn booted defaults delete ai.omnigent.ios com.apple.configuration.managed
```

声明式渠道无法通过这种方式测试；只有真正注册的设备才能传递声明。解码和验证由 `ManagedConfigurationTests` 覆盖，无需任何设备管理。验证真实配置已传递，以及错误值报告回管理控制台，需要在支持声明式应用配置的 MDM 中注册的受监督设备。

## 深链接

`omnigent://<hostname>/c/<session_id>` URL 在应用中打开该服务器上的该会话，与 Electron 桌面外壳保持一致（共享设计请参阅 `designs/desktop-deep-link.md`）：

````

omnigent://localhost:8000/c/conv_abc → http://localhost:8000/c/conv_abc
omnigent://my-workspace.cloud.databricks.com/c/x → https://…/ml/omnigents/c/x

```

链接通过**主机**（如果非默认端口则包含端口）来标识服务器，并且不携带 `http`/`https`；协议方案使用与设置页面相同的规则推断（回环地址使用 `http`，远程主机使用 `https`），因此深链接和粘贴的 URL 永远不会不一致。Databricks 工作区挂载路径（`/ml/omnigents`）**不**在链接中；它由 `WorkspaceURLExpander` 发现。v1 仅接受 `/c/<session_id>`。

**处理**（单窗口，不同于桌面的多窗口）：

- 如果应用已在链接的服务器上，SPA 路由器会**就地**导航（不重新加载）— 路径会延迟到页面加载完成，因此冷启动时指向已保存服务器的链接不会丢失。
- 应用当前不在的**已知**服务器（在最近列表或已保存的默认值中）会切换过去，直接加载对话；无提示。
- **从未连接过**的服务器会弹出原生确认提示 — 固定新源是权限授予（通知、角标、麦克风），因此点击的链接不得静默连接到攻击者选择的服务器。工作区探测仅在**同意后**运行，因此指向未知主机的链接不会在同意前发出网络请求。

对话路径永远不会进入已保存的服务器 URL 或最近列表（只有加载 URL 携带它），因此后续的深链接会针对干净的服务器身份进行解析。该协议方案通过两个 Info plist 中的 `CFBundleURLSchemes` 注册；使用 `xcrun simctl openurl booted 'omnigent://...'` 从模拟器测试。必须重新构建 Web UI（`pnpm --filter web run build`），SPA 的 `onOpenPath` 订阅者才会出现在提供的 bundle 中。