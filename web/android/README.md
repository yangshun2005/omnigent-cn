# Omnigent Android

Omnigent 的轻量 Kotlin/`WebView` 外壳。与 Electron 应用和 iOS 外壳（`web/ios`）类似，此目标加载服务器提供的 Web UI，而不是随附 SPA 的重复副本。它是一个原生_外壳_，而非重写。

## 开发

在 Android Studio Meerkat（AGP 9.1+）中打开 `web/android`，并在 API 36 模拟器上运行 `app` 配置。需要 JDK 17 和 Android SDK（`compileSdk 36`、`targetSdk 36`、`minSdk 28`）。

调试构建允许通过 `res/xml/network_security_config.xml` 对 localhost 和私有范围主机进行明文（`http://`）访问，以用于本地开发；发布构建保持平台默认（仅 HTTPS），与 iOS 的 `NSAllowsArbitraryLoadsInWebContent` 仅限调试的姿态保持一致。

## 与 Web 包的关系

同一个 `web/` 包可在浏览器标签页、Electron 外壳、iOS WKWebView 外壳以及此 Android WebView 中运行。检测在运行时基于特性通过 `window.omnigentNative` 进行——参见 `web/src/lib/nativeBridge.ts`。此外壳注入带有 `kind: "android"` 的对象；Web 层除了 `kind` 判别器（`isAndroidShell()`）之外，无需按特性进行分支。

Web→原生传输是一个 `WebViewCompat.addWebMessageListener` 通道（`OmnigentBridgeListener`），**其来源白名单固定为指定的服务器**，并以 `isMainFrame` 为门控，而非使用 `addJavascriptInterface`。这在结构上等同于 iOS 桥接器的框架来源 + `isMainFrame` 检查：传输对象永远不会传递给沙盒化/跨来源的 agent-HTML iframe，因此注入的产物无法触及原生表面。

## 范围（第一版）

提供原生设置界面（通过 `ConnectActivity` 输入服务器地址 + 最近使用的服务器）、`WebView` 加载、带点击路由回 SPA 的前台本地通知、尽力而为的应用角标、边到边插入管道（测量的插入区域作为 `--omnigent-android-safe-area-*` 注入，由 Web 插入系统消费）、正确的系统返回/预测性返回处理、文件下载——包括通过 fetch→base64→MediaStore 桥接器实现的 `blob:` / `data:` 导出，这解决了 omnigent-ai/omnigent#969（iOS 外壳会丢弃这些）——文件**上传**（通过 `WebChromeClient.onShowFileChooser` 处理 `<input type=file>`），以及用于语音输入的**麦克风**捕获（`onPermissionRequest`，仅授予固定的来源，并带有运行时 `RECORD_AUDIO` 请求）。

### 有意推迟到 Web 页内回退

以下是仅限 iOS 的原生界面；当桥接方法不存在时，SPA 已经渲染了自己的等效实现，因此 Android 外壳暂时省略了这些：

- **交互式侧边栏边缘滑动抽屉。** 不可移植：在 Android 10+ 上，系统返回手势拥有两个屏幕边缘，且 `View.setSystemGestureExclusionRects()` 不适用于此。侧边栏从页内汉堡菜单打开，与浏览器标签页中完全相同。
- **原生浮动服务器切换器**和**聊天/终端栏。** 由 SPA 在页内渲染。

## Databricks 工作区

Databricks 工作区在根路径提供自己的登录页面，并将 Omnigent SPA 挂载在 `/omnigent` 下，因此外壳会将**裸**工作区根路径重写为该挂载点（`Origins.databricksWorkspaceUiUrl`）：

- `https://dbc-a5d4177a-49dc.cloud.databricks.com` →
  `https://dbc-a5d4177a-49dc.cloud.databricks.com/omnigent`
- `?o=<org>` 和任何片段均保留；已带有路径的 URL（深层链接或 `/omnigent` 本身）则保持不变。

重写发生在读取固定的服务器 URL 时（`ServerStore.currentServerUrl`），以及在所有三个可能观察到 WebView 到达根路径的 `OmnigentWebViewClient` 回调中，因为没有一个回调能覆盖所有情况：

- `shouldOverrideUrlLoading` — 链接/重定向导航。外壳自身启动的加载以及 POST 驱动的加载不会调用此方法。
- `onPageStarted` — 每次提交的主框架加载，包括登录链的 POST 回传。
- `doUpdateVisitedHistory` — 页内路由（`pushState`/`replaceState`、后退/前进），不加载任何内容，因此上述两个回调都不会触发。

跳转次数限制为每次应用页面加载一次（`MAX_ROOT_BOUNCES`）：如果工作区对 `/omnigent` 的响应是重定向回根路径，则用户停留在根路径而不是循环，并且成功的应用页面加载会重新武装该预算。它们也会发布到主循环器——在 WebView 正在提交导航时发出的 `loadUrl` 可能会被丢弃。

主机匹配按域名进行（`*.databricks.com`、`*.azuredatabricks.net`）——无需探测请求。`*.databricksapps.com` 被排除：Apps 在根路径提供自己的应用，且没有工作区挂载。请注意，桌面和 iOS 外壳在 `server: databricks` 探测后仍会扩展到 `/ml/omnigents`；这种差异目前是有意为之（参见 `web/electron/src/url.js` 中的注释）。

## 托管配置（组织预设服务器）

组织可以预配置服务器 URL，这样用户就无需手动输入。该应用发布了一个 [Android 托管配置](https://developer.android.com/work/managed-configurations)（`app/src/main/res/xml/app_restrictions.xml`），其中包含一个键，任何 EMM（Intune、Jamf、Workspace ONE、Google Workspace、Android Management API）都可以将其推送到已注册设备：

| 键          | 类型   | 值                                                           |
| ------------ | ------ | --------------------------------------------------------------- |
| `serverUrls` | string | 服务器 URL，以逗号或换行符分隔，最优先的排在前面。 |

```json
{ "serverUrls": "https://omnigent.corp.example.com" }
```

行为（`ManagedConfig` + `ServerStore`）：

- 这些 URL 会被**提供**，在连接屏幕和服务器切换器中列在用户最近使用的服务器之前。用户仍需点击一个才能连接——无论是单个 URL 还是多个 URL 都是如此。
- 应用绝不会自动连接到预设服务器，也绝不会跳过连接屏幕，因此策略无法静默地将某人切换到不同的服务器。
- 预设也不是锁定：用户仍然可以输入任何其他服务器，并且他们选择的服务器会保持为当前服务器。
- 预设永远不会写入应用的首选项，因此管理员稍后的编辑会在下次显示列表时被获取。
- 无法解析的条目会被丢弃；没有方案的条目会加上 `https://`；同源重复项会合并；列表上限为 8 个。

要在没有 EMM 的情况下进行测试，请在无账户的模拟器（已擦除的 AVD）上使用 Google 的 **Test DPC**：

```bash
adb install -r TestDPC_<ver>.apk      # github.com/googlesamples/android-testdpc 发布版本
adb shell dpm set-device-owner com.afwsamples.testdpc/.DeviceAdminReceiver
```

然后 Test DPC → _托管配置_ → 选择 Omnigent → **加载清单限制**（这会渲染我们的模式，确认清单接线）→ 设置 `serverUrls` → **保存**。使用以下命令验证策略确实已生效：

```bash
adb shell dumpsys device_policy | grep serverUrls
```

已有公司工作配置文件的实体设备不能用于此测试：Test DPC 无法接管现有的托管配置文件，而设备所有者模式要求设备没有账户。

iOS 目前没有等效功能；当它落地时，应通过托管应用配置原样复用 `serverUrls` 键。

### 已知的对等差距

- **应用角标计数。** Android 没有通用的数字角标 API。我们设置 `NotificationCompat.setNumber()`（某些启动器会显示；AOSP/Pixel 仅显示一个点），并将通知点视为有保证的表面。`setBadgeCount(0)` 是空操作——我们不会取消通知来清除角标。

## 分发

Gradle 会组装发布 APK/AAB。Google Play 限制“网站 WebView”类应用，因此初始渠道是直接 APK / F-Droid；用户配置的服务器客户端在 Play 上更有说服力，但此类别的审核不可预测。

### 发布签名

当签名凭据可用时，`bundleRelease` 会对产物进行签名；没有凭据时，发布构建保持未签名，以便调试构建仍然可用。凭据来自 gitignored 的 `keystore.properties`（复制 `keystore.properties.example`）或用于 CI 的以下环境变量：

- `OMNIGENT_KEYSTORE_FILE` — 上传密钥库的路径
- `OMNIGENT_KEYSTORE_PASSWORD`
- `OMNIGENT_KEY_ALIAS`
- `OMNIGENT_KEY_PASSWORD`

创建一次上传密钥库并备份（然后 Play App Signing 管理应用签名密钥）：

```sh
keytool -genkeypair -v -keystore omnigent-upload.jks \
  -keyalg RSA -keysize 2048 -validity 10000 -alias omnigent-upload
```

构建 Play 就绪的应用包（Play 要求 `.aab`，而非 APK）：

```sh
./gradlew bundleRelease   # → app/build/outputs/bundle/release/app-release.aab
```

### 版本控制

`versionCode` 和 `versionName` 默认为 `app/build.gradle.kts` 中的值，两者都可以在构建时覆盖——一次性构建无需编辑源代码：

```sh
./gradlew bundleRelease -PversionCode=10 -PversionName=0.2.0
```

每次上传 Play 时都要递增 `versionCode`（Play 拒绝重复的代码）。`Android Bundle` 工作流将两者作为 `workflow_dispatch` 输入；将 `version-name` 留空则保留已检入的默认值。

### 自动发布（Gradle Play Publisher）

在首次发布手动上传后（Google 会阻止 Play API，直到应用有一次人工上传），`./gradlew publishReleaseBundle` 会构建已签名的 AAB 并将其上传到**内部**轨道。它需要 Google Play 服务账户密钥：

1. 在 Google Cloud 中，创建一个服务账户和一个 JSON 密钥。
2. 在 Play Console → _用户与权限_ 中，邀请该服务账户并授予其发布权限。
3. 将 `PLAY_SERVICE_ACCOUNT_JSON` 指向 JSON，或将其放在 `web/android/play-credentials.json`（两者均为 gitignored）。

```sh
export PLAY_SERVICE_ACCOUNT_JSON=/path/to/play-credentials.json
./gradlew publishReleaseBundle   # 签名 + 上传到内部轨道
```

当没有凭据文件时，发布任务是惰性的，因此普通构建不受影响。通过 `app/build.gradle.kts` 中的 `track.set(...)` 更改目标轨道（`internal` → `alpha` → `beta` → `production`）。

> 状态：构建干净——`gradlew :app:assembleDebug :app:lintDebug` 生成一个包含 0 个 lint 错误的调试 APK（JDK 17、Gradle 9.3 wrapper、`compileSdk 36`）。为 omnigent-ai/omnigent#1604 实现；尚未在设备上测试（此处无运行时/插桩测试），因此请将设备行为视为未经验证。