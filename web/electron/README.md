# Omnigent 桌面版 (Electron)

一个围绕现有 Omnigent Web UI 的轻量 [Electron](https://www.electronjs.org) 桌面外壳。它展示与浏览器中**相同**的 UI，但增加了原生特性：

- **操作系统原生桌面通知**（通过主进程 `Notification` API）：当智能体完成一轮对话（`running` → `idle`/`failed`）、发起新的征询（请求输入）或运行器断开连接（`online` → `offline`）时触发。除当前正在查看的对话（窗口聚焦_且_该聊天打开）外，任何此类事件都会触发通知。启动时已结束的会话不会触发；只有此客户端观察到的新状态转换才会触发。在回合结束时，通知正文会显示**智能体最终消息的前几行**（如果可获取，通过一次尽力而为的 `GET /items` 调用），否则回退为通用消息“智能体已完成并等待您的输入”。在 macOS 上，每个通知还可以**播放声音**——您在**通知**菜单中挑选的系统声音（见下文）。它**默认关闭（选择加入）**：全新安装后保持静音，直到您开启它，因此声音永远不会让您感到意外。
- **前台注意力提示。** macOS（和 Windows）会抑制**最前端**应用的通知_横幅_——macOS 也会抑制其**声音**——因此通知仍会出现在通知中心，但不会弹出 toast（在 macOS 上也不会播放声音），这给人的感觉是“通知仅在应用处于后台时才有效”。由于 Web 层已经只通知您_未_主动查看的会话，外壳增加了最前端应用_可以_产生的操作系统级提示：它**弹跳 macOS Dock 图标**（或在 Windows/Linux 上闪烁任务栏框架），并在 macOS 上**自行播放所选声音**（通过 `afplay`）而不是被抑制的通知声音。由于外壳播放声音，无论 Omnigent 是在后台还是前台，警报都**可听见**——并且 toast 自身的声音会被静音，因此提示永远不会重复。
- **多窗口**（**服务器 → 新窗口**，`Cmd/Ctrl+N`）。每个窗口都是一个独立视图，打开当前窗口的 URL，以便您可以将其导航到不同的对话并并排查看两个对话。窗口也可以针对**不同的服务器**打开（见下文“多服务器”）。通知和 Dock 徽章是应用级的（所有窗口共用一个徽章）；点击通知会聚焦触发该通知的窗口。
- **Dock / 任务栏徽章**，随时显示未读会话数（macOS Dock 徽章，Linux Unity 启动器计数，通过 `app.setBadgeCount`）。当会话在您未主动查看时完成一轮对话或请求输入，则该会话变为“未读”，并在您查看时立即清除。运行器断开连接会通知但**不计入**徽章。
- **标准原生菜单**（应用 / 编辑 / 视图 / 窗口 / 帮助），由 Electron 的菜单角色构建，因此常规文本编辑快捷键——Cmd/Ctrl-A、C、V、X、Z——可在 webview 的文本字段中工作。我们的自定义操作——**新建窗口**、**在不同服务器上新建窗口…** 和 **更改服务器…**——位于专用的**服务器**子菜单中。在 macOS 上，**通知**子菜单可打开/关闭通知声音（**播放通知声音**，**默认关闭**——用户选择加入）并选择要播放的 macOS 系统声音（**声音 ▸** — Glass、Ping、Hero 等）；选择时会预览，并且选择会持久化在 `settings.json` 中并应用于下一个通知。
- **浏览器式文件拖放**开箱即用：Electron 不会像 Tauri 默认那样拦截文件拖放，因此将图像拖放到文本字段会到达 Web 应用的 HTML5 拖放处理程序，无需额外配置。
- **语音听写的麦克风权限。** 编辑器的听写按钮使用 Web Speech API 加上 `getUserMedia` 音频流（麦克风电平表）。两者都通过 Chromium 的权限层，在 Electron 中会询问_嵌入者_（我们）而不是显示 Chrome 的提示——如果没有连接处理程序，Chromium 默认拒绝，因此 `recognition.start()` 会立即以 `not-allowed` 失败，按钮看起来像死了一样。主进程现在连接了 `setPermissionRequestHandler` / `setPermissionCheckHandler` 来授予音频权限，并在 macOS 上惰性调用 `systemPreferences.askForMediaAccess("microphone")`——在首次实际麦克风请求时（用户点击听写），而不是在应用启动时——因此操作系统级别的麦克风门也已打开（打包构建附带 `NSMicrophoneUsageDescription`）。

  > **注意事项 — Web Speech 在 Electron 中不进行转录。** 授予麦克风权限清除了_权限_门，但 `SpeechRecognition` 还依赖于绑定到官方 Google Chrome 构建的 Google 云语音后端，而 Electron 捆绑的 Chromium **不**包含该后端。因此，Electron 改用**服务器端听写回退**：当连接的服务器具有 `dictation` 扩展且已安装模型（`GET /v1/info` 报告 `dictation_available`）时，使用 Web Speech 的 `network` 错误失败的尝试会回退到将音频流式传输到 `WS /v1/dictation/stream` 并在服务器上进行转录——无需云，不依赖 Chrome。参见 `designs/server-dictation.md`。如果没有服务器扩展，按钮仍会渲染（构造函数存在），但点击时会显示“听写不可用”，与之前一样。

## 工作原理（零 UI 重复）

桌面应用**不**附带 Web UI 的副本。它仅捆绑一个微型的“连接到服务器”页面（`setup/index.html`）。启动时：

1. 如果尚未保存服务器 URL，则显示设置页面（一个输入框 + 连接）。您输入 Omnigent 服务器 URL（默认 `http://localhost:8000`）。
2. 它将 URL 持久化到每用户应用数据目录（Electron `userData` 路径下的 `settings.json`），并**加载服务器自身的源**，服务器在该源上提供真正的 SPA（生产 `web` 构建，与浏览器加载的字节相同）。
3. 在后续启动时，它跳过设置页面并直接加载保存的服务器。

如果保存的服务器加载失败（服务器宕机、DNS 故障、TLS 错误），窗口会回退到设置页面，显示错误并预填失败的 URL——保存的 URL 会被保留，因此“连接”只需重试即可。

为**非本地**主机输入纯 `http://` URL 会先显示警告（网络路径上的任何人都可以充当该服务器）；再次点击“连接”继续。`http://localhost:8000` 连接无阻碍。

稍后通过**服务器 → 更改服务器…** 菜单项更改服务器，它会清除保存的 URL 并将聚焦的窗口返回到设置页面。

使用**服务器 → 新建窗口**（`Cmd/Ctrl+N`）打开另一个视图。它将聚焦窗口的当前 URL 克隆到针对同一服务器的新窗口，因此可以同时观看两个对话。

原生增强功能位于 Web 端的 [`../src/lib/nativeBridge.ts`](../src/lib/nativeBridge.ts) 中。它在运行时检测 Electron 外壳（预加载暴露了 `window.omnigentDesktop`，带有 `kind: "electron"`），并通过 IPC 桥接路由通知/徽章；在普通浏览器中，它回退到 Web Notifications 路径。因此，同一个 `web` 包既可在浏览器中工作，也可在 Electron 下工作。

## 架构

```
electron/
  package.json             # Electron + electron-builder 依赖和构建配置
  src/main.js              # 主进程：窗口、设置、菜单、IPC、徽章、通知
  src/preload.js           # contextBridge: window.omnigentDesktop + omnigentSetup
  src/find_preload.js      # 查找栏的 contextBridge: window.omnigentFind
  src/browserViewRegistry.js  # 每对话 WebContentsView 注册表（浏览器窗格）
  src/browserViewBounds.js    # CSS 像素 → 窗口 DIP 边界转换（浏览器窗格）
  src/browserIpc.js           # omnigent:browser-* IPC 处理程序（从 main.js 提取）
  setup/index.html         # 捆绑的“连接到服务器”设置页面
  find/index.html          # 捆绑的页面内查找栏（Cmd/Ctrl+F）
  icons/                   # 应用图标
```

除通知/徽章外的原生便利功能：右键单击上下文菜单（剪切/复制/粘贴、拼写建议 + 添加到词典、复制链接地址）、跨启动的窗口大小/位置持久化，以及页面内查找（**编辑 → 查找…**，`Cmd/Ctrl+F`）——一个锚定在窗口右上角的小栏；Enter / Shift+Enter 在匹配项之间切换，Esc 关闭。

- **主进程**（`src/main.js`）拥有设置持久化、窗口创建、应用程序菜单、权限处理（麦克风）以及徽章和通知的 IPC 处理程序（`normalize_url`、`change_server`、导航到服务器、新建窗口）。
- **预加载**（`src/preload.js`）是远程（不受信任的）SPA 与主进程之间的唯一桥梁。它在 `contextIsolation` 下运行，并通过 `contextBridge` 暴露一个微小的、可序列化安全的 API——绝不是原始的 `ipcRenderer` 或 Node。
- **安全态势**：`nodeIntegration: false`，`contextIsolation: true`。`window.open` / `target=_blank` 链接在用户的真实浏览器中打开，而不是无边框的 Electron 窗口——有一个狭窄的例外，**OAuth 登录弹出窗口**（下一点）。非 Web 方案（`vscode://`、`ssh://` 等）使用页面控制的参数启动操作系统协议处理程序，因此它们会先提示同意——显示请求来源和完整 URL——并可选择持久化“始终允许来自此服务器的此方案”。除此之外，每个窗口都**固定到用户明确连接的一个服务器源**，该固定——而非导航——是信任边界：
  - 导航_有意_不受限制：服务器可能位于通过外部身份提供商重定向的认证之后，因此窗口在登录过程中可以合法访问外部源。
  - 相反，每个特权 IPC 处理程序都会验证其发送者框架。`notify` / `setBadgeCount` 仅在调用框架_和_窗口的顶层页面都在固定源上时才有效（因此嵌入在恶意页面中的固定源 iframe 什么也得不到）；设置桥接（`omnigentSetup`）仅适用于捆绑的设置页面本身，因此服务器页面永远无法读取或静默重新指向保存的服务器 URL。外部页面获得一个惰性桥接。
  - 麦克风权限授予同样有范围限制：仅音频集，仅针对某个窗口固定到的源上的页面，且仅当请求页面是顶层页面时——其他一切都被拒绝。
- **OAuth 登录弹出窗口**：工作区 UI 的 OAuth 流程（连接 MCP 服务、Catalog Explorer 连接）通过 `window.opener.postMessage` 以及打开者 `localStorage` 中的 nonce 将授权码传回——两者仅存在于真实的、同配置文件的子窗口中，因此将这些弹出窗口发送到外部浏览器会使代码搁浅，登录失败。因此，仅当**所有**以下条件成立时，`window.open` 才被允许作为真实的子窗口（`src/popupPolicy.js`）：它是弹出窗口形状（显式宽度/高度特性），打开者窗口已固定且当前_在_其固定源上，并且目标是固定源本身上的 `https`、众所周知的 OAuth 授权主机（github.com、accounts.google.com、slack.com、mcp.atlassian.com、auth.atlassian.com、login.microsoftonline.com、salesforce.com），或在 `settings.json` 的 `popup_allowed_origins` 下手动列出。子窗口经过加固（`hardenOauthPopup`）：它永远不会获得外壳预加载（而是无操作的 `popup_preload.js`），在沙箱中运行，在每次导航时在其标题中显示**当前主机**（页面无法控制前缀），并且不能打开自己的弹出窗口。它永远不会进入外壳的窗口注册表，因此不会获得该注册表的任何特权——其唯一授权是下面描述的认证面 localhost 信任（登录链在弹出窗口内运行 IdP 设备信任检查，例如 Okta FastPass）。外壳还会从这些弹出窗口中的主框架响应中剥离 `Cross-Origin-Opener-Policy`（仅在那里）：COOP: same-origin 跳转——slack.com 的登录页面提供——会在流程中途切断 `window.opener`，这既会终止代码交接，又会使打开者误读弹出窗口为已关闭，因此首次登录失败而重试成功。其他域上的自定义提供商回退到外部浏览器；将其授权源添加到 `popup_allowed_origins` 以在不离开应用的情况下登录：

  ```json
  { "popup_allowed_origins": ["https://sso.my-git-host.example.com"] }
  ```

## 嵌入式浏览器窗格

桌面外壳托管一个**嵌入式浏览器窗格**：一个真实的 Chromium 页面，用户可以在设计模式下驱动（URL 栏 + 工具栏）并指向提示。此 PR 涵盖该面向用户的窗格以及 Electron/渲染器管道；面向智能体的内置 `browser_*` 工具（导航 / 快照 / 点击 / 输入 / 截图）也可以驱动窗格，将在单独的 PR 中实现。webview/iframe 无法提供截图、任意页面内 JS 或跨源导航，因此每个浏览器都是一个原生 Electron **`WebContentsView`**，定位在 SPA 测量的占位符 `<div>` 上——而不是页面内元素。

```mermaid
sequenceDiagram
    participant A as 智能体（运行器 — 任何主机）
    participant S as Omnigent 服务器
    participant R as 渲染器 / BrowserPane（此 PR）
    participant V as WebContentsView（本地 Chromium）

    Note over A,S: browser_* 工具在单独的 PR 中提供
    A->>S: browser_navigate / click / snapshot …
    S->>R: browser.action_request（SSE，在会话流上）
    R->>R: 认领操作（单赢家令牌）
    R->>V: 通过 IPC 驱动（导航 / 捕获 / …）
    V-->>R: 结果（URL、快照、截图）
    R-->>S: POST 操作结果 + 认领令牌
    S-->>A: 结果 JSON（或干净超时）
```

浏览器在用户的机器上运行（原生 `WebContentsView`）；智能体——可能在不同的主机上运行——纯粹通过消息驱动它：操作请求通过会话流扇出，渲染器认领并针对其本地 Chromium 执行，结果被发布回来。

**组成部分：**

- `src/browserViewRegistry.js` — 每**对话**的 `WebContentsView` 的 `Map`（上限 10）。`setActive` 将一个视图附加到宿主窗口，并**分离（不销毁）**前一个视图，因此后台对话的页面在用户切换离开时继续运行；视图仅在显式关闭或窗口拆除时销毁。每个子视图保持 `nodeIntegration:false, contextIsolation:true, sandbox:true`。
- `src/browserViewBounds.js` — 将占位符的渲染器 CSS 像素转换为窗口设备无关像素（在 `Cmd+/Cmd-` 缩放后它们会发散）。
- `src/main.js` — 为**每个外壳窗口**实例化一个注册表，并将其（加上 `isPinnedOriginSender` 信任门）注入 `registerBrowserIpc(...)`。
- `src/browserIpc.js` — 整个 `ipcMain.handle('omnigent:browser-*')` 表面，从 `main.js` 中提取出来，以便该文件保持有界：`open-or-navigate`、`set-active`、`resize`、`screenshot`（`capturePage().toPNG()` → base64）、`execute`、`has-view`、`close`，以及工具栏处理程序 `go-back`、`go-forward`、`reload` 和 `open-devtools`（切换，停靠在底部），以及设计模式处理程序 `enable-design-mode` / `disable-design-mode` / `signal-design-result`（注入 / 拆除页面内元素选择器并绘制结果反馈）。每个处理程序都以 `isPinnedOriginSender` 为门控（只有连接的服务器自己的页面才能驱动视图），并解析_发送者窗口自己的_注册表，因此一个窗口永远无法操纵另一个窗口的窗格。在视图创建时，它还连接了 `did-navigate` / `did-navigate-in-page` 监听器，将 `browser-url-changed` + `browser-nav-state` 推送到渲染器，以便工具栏的 URL 栏实时跟踪真实 URL（重定向、页面内链接点击、智能体导航）而不是过期。
- `src/preload.js` — 添加 `browserOpenOrNavigate/SetActive/Resize/Screenshot/` `Execute/Close` + `browserHasView`、工具栏方法 `browserGoBack/GoForward/Reload` + `openBrowserDevTools`、设计模式方法 `browserEnableDesignMode/DisableDesignMode/SignalDesignResult`，以及订阅 `onBrowserViewCreated` / `onBrowserHostActiveChanged` / `onBrowserViewClosed` / `onBrowserUrlChanged` / `onBrowserNavState` + `onBrowserElementSelected` / `onBrowserElementPromptSubmit` / `onBrowserElementPromptDismiss` 到 `window.omnigentDesktop`，每个都是薄薄的 `ipcRenderer.invoke` / `ipcRenderer.on`。
- 渲染器端（在 `web/src` 中）：`hooks/useBrowserAgentRelay.ts` 接收 `browser.action_request` SSE 事件（由单独的智能体工具 PR 发出），在服务器上**认领**操作（原子检查并设置，以便一台服务器上的两个窗口不能双重执行），通过预加载桥接运行它，并使用其认领令牌将结果 POST 回去；`components/BrowserPane/BrowserPane.tsx` 测量占位符并保持原生视图定位在其上。两者都在 `isElectronShell()` 上自门控，因此普通浏览器标签页是惰性的（操作在服务器上以干净的“桌面应用是否打开？”错误超时）。

**首次导航激活。** 对话上的第一次