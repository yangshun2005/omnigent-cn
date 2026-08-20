# 服务端流式听写

## 问题

编辑器麦克风按钮（`web/src/components/ComposerMicButton.tsx`）依赖浏览器 Web Speech API。该 API 仅在官方 Chrome/Safari 版本（Google/Apple 云语音）中由真正的识别器支持；在 Electron、Firefox、Chromium 以及大多数自托管环境中不可用。目前，该按钮在这些环境中不渲染任何内容（或显示“听写不可用”）——`web/electron/README.md` 记录了该缺口并规定了修复方案：在客户端捕获音频并在 Omnigent 服务器上进行转写。

本设计增加了该路径：服务器上基于本地 [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 模型（CPU、无云、无按请求成本）的流式语音转文本 WebSocket，当 Web Speech 不可用时，麦克风按钮将回退到该路径。

## 目标

- 听写在 Electron、Firefox/Chromium 以及 iOS/Android 封装中均可使用（麦克风权限已在三者中接通）。
- 音频永不离开运营方的基础设施。
- 用户说话时，实时部分转写流式进入编辑器（当前 Web Speech 路径仅插入最终话语）。
- 零新增必需依赖：STT 引擎作为可选附加组件（`omnigent[dictation]`）提供，延迟导入，与 `s3`/`modal`/`daytona` 附加组件的定位一致。没有该附加组件（或没有模型）的服务器报告 `available: false`，Web UI 静默保持当前行为。

## 非目标

- 语音*对话*（TTS 回复、唤醒词、免提轮流说话）。
- 替换当前可用的 Web Speech 路径。
- 终端 REPL 听写（可能的后续工作；共享引擎）。
- 说话人分离、翻译、以及操作员安装的 sherpa-onnx 模型之外的非英语模型。

## 服务器

### 引擎 — `omnigent/server/dictation.py`

一个轻量引擎层将识别器隔离在协议之后，使测试（以及替代后端，如 Whisper 或兼容 OpenAI 的转写 API）无需原生依赖：

```python
class DictationStreamHandle(Protocol):
    def feed_pcm16(self, data: bytes) -> DictationUpdate: ...  # 解码一个块
    def finish(self) -> str: ...                              # 刷新尾部，最终文本
    def close(self) -> None: ...                              # 释放（客户端消失）

@dataclass(frozen=True)
class DictationUpdate:
    partial: str          # 当前进行中的话语，可直接显示（可修订）
    finalized: str | None # 通过端点检测完成的话语（如有）
```

输出的文本是**可直接显示的**——需要标点/大小写的引擎在返回前内部应用这些处理，因此路由和协议保持引擎无关。大多数现代模型（Whisper、Parakeet）自带标点；sherpa 是例外（见下文）。

**引擎注册表。** 引擎按名称注册，并通过 `OMNIGENT_DICTATION_ENGINE` 选择：

```python
register_engine("sherpa", lambda: SherpaDictationEngine(...), available=_sherpa_available)
register_engine("fake", FakeDictationEngine)
```

添加引擎（Whisper、Parakeet、托管 API）只需一次 `register_engine` 调用，包含工厂函数和可选可用性探测——无需修改 `get_engine` 或 `engine_availability`。第三方引擎在导入时自行注册。默认（未设置环境变量）为 `sherpa`。

`SherpaDictationEngine` 使用进程级 `OnlineRecognizer`（流式转导器：`encoder/decoder/joiner + tokens`）实现该协议，跨连接共享——约 650 MB 权重仅加载一次——每个 WebSocket 一个识别器*流*。端点检测将完成的话语合并到 `finalized` 并重置流，与 pi-voice 中验证的循环完全一致。可选的 `OnlinePunctuation` 模型重新为部分/最终结果添加标点（先转小写并去除标点，再重新添加，限流），使实时预览读起来像句子。该标点功能是 sherpa 引擎的**内部**功能——原始转导器输出小写、无标点的文本，因此流在返回前进行美化；它不是协议的一部分。

解码调用为 CPU 密集型 → 通过 `asyncio.to_thread` 运行，由每个引擎的 `threading.Lock` 串行化（sherpa 识别器流未记录为线程安全），模块级信号量限制并发听写连接数（默认 2，`OMNIGENT_DICTATION_MAX_STREAMS`）。

### 配置

| 环境变量 | 默认值 | 含义 |
|---|---|---|
| `OMNIGENT_DICTATION_MODEL_DIR` | `~/.omnigent/models/dictation/asr` | 包含 `encoder*.onnx`、`decoder*.onnx`、`joiner*.onnx`、`tokens.txt` 的目录 |
| `OMNIGENT_DICTATION_PUNCT_DIR` | `~/.omnigent/models/dictation/punct` | 可选的在线标点模型目录（`model*.onnx` + `bpe.vocab`） |
| `OMNIGENT_DICTATION_MAX_STREAMS` | `2` | 并发听写 WebSocket 数 |
| `OMNIGENT_DICTATION_ENGINE` | 未设置（`sherpa`） | 按注册名称使用的引擎（`sherpa`、`remote`、`fake`） |
| `OMNIGENT_DICTATION_REMOTE_URL` | 未设置 | `remote` 引擎的工作流 URL，如 `ws://venus:8100/v1/dictation/stream` |

`scripts/fetch-dictation-models.sh` 将一对已知良好的模型（流式 Nemotron 0.6 B int8 + 英文在线标点，均为 Apache-2.0 上游）下载到默认位置。可用性延迟计算并缓存：附加组件已安装**且** ASR 模型目录已填充。

**硬件规格。** 任何 sherpa-onnx 流式转导器目录均可使用——将 `OMNIGENT_DICTATION_MODEL_DIR` 指向它。流式听写需要 ≥1× 实时解码；使用此引擎循环（int8、4 线程、100 ms 块）实测：

| 模型 | Apple M 系列 | Intel N95（4 个 E 核，负载机器） | 内存 |
|---|---|---|---|
| Nemotron 0.6 B（获取脚本默认） | ~9× 实时 | 0.6–0.7× — **太慢** | ~1.0 GB |
| `streaming-zipformer-en-2023-06-26` | — | 1.4–2.3× 实时 | ~190 MB |
| `streaming-zipformer-en-20M` | — | 3.6–4.9× 实时 | ~130 MB |

在 N100/N95 级迷你 PC 服务器上，使用中型 zipformer（抽查中准确率保持；20 M 模型可听地退化）并考虑 `OMNIGENT_DICTATION_MAX_STREAMS=1`。

**其他语言。** 引擎与语言无关——听写使用所安装模型训练的语言。 [sherpa-onnx 流式模型目录](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/index.html) 包含中文、中英双语（`sherpa-onnx-streaming-zipformer-bilingual-zh-en-2023-02-20`）、法语（`sherpa-onnx-streaming-zipformer-fr-2023-04-14`）、韩语等；将 `OMNIGENT_DICTATION_MODEL_DIR` 指向其中任何一个。两个注意事项：获取脚本的标点模型仅支持英文，因此其他语言请保持 `OMNIGENT_DICTATION_PUNCT_DIR` 未填充（原始识别器输出按原样输出），且麦克风按钮的 `lang` 属性仅影响 Web Speech 路径——服务器路径的语言由操作员的模型选择决定。

### 远程工作器

当迷你 PC 服务器无法以实时速度运行操作员想要的模型时，`remote` 引擎将每次采集转发到局域网中更强大机器上的**听写工作器**。该工作器只是独立运行的 `create_dictation_router`——它使用与浏览器完全相同的线上协议（PCM 帧上行，转写事件下行），因此无需新协议或代码路径。浏览器从不直接与工作器通信；主服务器在自己的路由上认证用户，然后通过 `websockets` 客户端中继。

在模型所在的任何位置运行工作器（它是**未认证的**——仅绑定到可信 LAN/VPN）：

```
pip install omnigent[dictation] && scripts/fetch-dictation-models.sh
python -m omnigent.server.dictation_worker --host 0.0.0.0 --port 8100
```

然后通过环境变量在主服务器上选择 `remote` 引擎——无需 CLI 集成：

```
OMNIGENT_DICTATION_ENGINE=remote \
OMNIGENT_DICTATION_REMOTE_URL=ws://<worker-host>:8100/v1/dictation/stream \
omnigent server ...
```

`RemoteDictationEngine` 像其他引擎一样按名称注册（无需更改路由、协议或选择逻辑）。`_RemoteStream` 通过守护读取线程将工作器的异步推送事件桥接到同步句柄接口，`close()` 及时释放工作器的容量槽位。回退按次进行：如果工作器不可达且本地模型已安装，延迟构建的本地 sherpa 引擎将代替服务该次采集（其权重在工作器实际宕机前不消耗内存）；每次新采集首先重试工作器。

客户端超时（`web/src/lib/dictation.ts`）已加宽以超过工作器的冷加载预算（`dictation.py` 中的 `_REMOTE_READY_TIMEOUT_S` / `_REMOTE_STOP_TIMEOUT_S`），因此中继采集不会在工作器刚完成模型加载时在浏览器端超时。

### 路由 — `omnigent/server/routes/dictation.py`

`create_dictation_router(*, auth_provider=None, engine_provider=None)`，像其他路由器一样在 `create_app` 中注册在 `/v1` 下。听写不限定会话范围（新聊天编辑器尚无会话），因此认证仅为身份级别：配置了认证提供程序时要求已认证用户，单用户/开发模式下开放——与 `GET /v1/harnesses` 相同的定位。

可用性沿用现有的启动时能力探测——`GET /v1/info` 上的 `dictation_available`——而非专用端点；UI 每次页面加载只需要一个布尔值。

- **`WS /v1/dictation/stream`** — 线上协议（在模块文档字符串中记录，镜像 `terminal_attach.py`）：
  - **客户端 → 服务器，二进制帧**：原始 16 kHz 单声道 s16le PCM。
  - **客户端 → 服务器，文本帧**：JSON 控制消息。`{"type": "stop"}` 请求刷新；未知形状为向前兼容而忽略。
  - **服务器 → 客户端，文本帧**：JSON 事件。
    - `{"type": "ready"}` — 接受后发送一次；客户端可开始流式传输音频。
    - `{"type": "partial", "text": ...}` — 可修订的进行中话语，限流至约 6 Hz。
    - `{"type": "final", "text": ...}` — 通过端点检测完成的话语；客户端追加它并清除部分区域。
    - `{"type": "stopped", "text": ...}` — 对 `stop` 的响应：刷新后的尾部话语（可能为空）。服务器发送后关闭。
    - `{"type": "error", "message": ...}` — 致命错误；服务器关闭。

路由不持有会话状态；一个连接即一次听写采集。

## Web

### 捕获 — `web/src/lib/dictation.ts`

`DictationSession` 拥有完整客户端流水线：
`getUserMedia({audio})` → `AudioContext` → `AudioWorkletNode`（worklet 内联为 Blob 模块，从上下文采样率降采样至 16 kHz 并将 Float32 → Int16，每 100 ms 发布一块）→ 通过 `resolveWebSocketUrl("/v1/dictation/stream")` 发送二进制 WS 帧（与终端附加和会话更新套接字相同的宿主接缝，因此嵌入宿主和 Vite 开发代理保持工作）。回调：`onPartial`、`onFinal`、`onError`；`stop()` 发送 `{"type":"stop"}`，以刷新后的尾部解析，并释放麦克风轨道和音频上下文。

可用性来自现有的 `/v1/info` 能力上下文（`useServerInfo().dictation_available`）——无需额外请求。

### 麦克风按钮 — `ComposerMicButton.tsx`

模式选择：**浏览器有可用 Web Speech 时使用 Web Speech，否则使用服务器听写**——Chrome/Safari 用户无行为变化；Electron、Firefox 和 Chromium 获得可用按钮。“可用”无法静态检测：Electron 和纯 Chromium 暴露 `SpeechRecognition` 构造函数，但其云后端在运行时以 `network` 错误拒绝。因此只要构造函数存在，Web Speech 保持首选，以 `network` 错误终止的采集**在该次采集**回退到服务器（立即重试，因此用户的点击仍然生效）；下一次采集再次尝试 Web Speech，因此真实 Chrome 中的瞬时故障永远不会永久降级页面。完全没有构造函数时（Firefox），采集直接发送到服务器。

新增可选属性 `onInterim?: (text: string) => void`。在服务器模式下，按钮为部分帧发出 `onInterim`，为最终结果发出现有的 `onTranscript`。两个编辑器（`ChatPage`、`NewChatDialog`）共享一个小型 hook `useDictationInsert(setValue)`，它追加最终结果并在 textarea 值中维护可替换的尾部临时区域，使文本在说话时实时形成。当 `onInterim` 不存在时（Web Speech 模式），行为与当前完全一致。

## 测试

- **服务器（pytest，`tests/server/routes/test_dictation.py`）**：使用 `TestClient.websocket_connect` 和通过 `engine_provider` 注入的假引擎驱动真实路由——CI 中无 sherpa 依赖。用例：`/v1/info` 可用性（有和没有引擎）、ready→partial→final→stopped 流程、停止刷新、无身份提供程序时的认证拒绝、流容量拒绝。
- **引擎单元测试** 仅在 sherpa-onnx 和模型存在时跳过（开发机器），保持 CI 封闭。
- **Web（Vitest，`ComposerMicButton.test.tsx` + `dictation.test.ts`）**：模式选择、针对模拟 WebSocket 和模拟 AudioWorklet 捕获的部分/最终回调流程。
- **e2e（Playwright，`tests/e2e_ui/`）**：通过环境变量选择的假引擎（`OMNIGENT_DICTATION_ENGINE=fake`，发出脚本化转写）使完整的浏览器→WS→服务器→编辑器循环无需麦克风即可无头运行：测试授予假麦克风权限，点击麦克风按钮，并断言脚本化文本落入编辑器。

## 发布 / 兼容性

- 无 Schema 更改、无迁移、无新增必需依赖。
- 没有附加组件的服务器：`/v1/info` 报告 `dictation_available: false`；Web UI 行为与当前完全一致。
- 旧 Web 客户端对新服务器：不受影响（仅新增路由 + 一个 `/v1/info` 字段）。
- 新 Web 客户端对旧服务器：`/v1/info` 缺少该字段 → 视为不可用 → 当前行为。