# omnigent-client

用于 [omnigent](https://github.com/omnigent-ai/omnigent) 服务器 API 的 Python 客户端 SDK。

`omnigent-client` 是一个类型化客户端，用于通过服务器的 HTTP + SSE API 驱动 omnigent 会话——创建会话、发送轮次以及流式接收响应。它与服务器发出的 `StreamEvent` / `SessionStreamEventType` 类型共享，因此流式信封会根据单一事实来源进行验证。

它与核心 `omnigent` 包以匹配版本同步发布：

```bash
pip install omnigent-client
```

完整文档请参阅 [omnigent 仓库](https://github.com/omnigent-ai/omnigent)。