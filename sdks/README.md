# SDK

用于与 omnigent 集成的 Python 包。

## 结构

```
sdks/
  python-client/           # 无界面 HTTP/SSE 客户端
    pyproject.toml
    omnigent_client/    # 导入 omnigent_client
  ui/                      # 终端 UI 层（基于 Rich + prompt_toolkit）
    pyproject.toml
    omnigent_ui_sdk/    # 导入 omnigent_ui_sdk
      terminal/
```

用于 SDK 开发的 Claude Code 技能位于 `.claude/skills/` 目录下。

## `omnigent_client` — 无界面客户端

纯 HTTP/SSE 客户端。不依赖 Rich、prompt_toolkit 或任何终端相关库。适用于以下场景：

- 调用代理并收集输出的脚本。
- Web 前端、Slack 机器人、测试框架——任何非终端场景。
- 作为下方 `omnigent_ui_sdk` 的基础层。

提供三个抽象级别：

1. **原始事件** — `session.send()` 生成类型化的线上事件（`ResponseCreated`、`TextDelta`、`ToolCallDone` 等）。与 SSE 一一对应。
2. **语义块** — `BlockStream` 将事件折叠为更高级别的单元（`TextChunk`、`ToolGroup`、`ReasoningBlock` 等）。使用这些单元的框架无需重新实现流状态机。
3. **可组合变换** — `pipe`、`skip_blocks`、`skip_intermediate_ends`、`merge_text_across_iterations`、`only_agent`。

### 安装

```bash
pip install -e sdks/python-client
```

### 最小调用示例

```python
import asyncio
from omnigent_client import OmnigentClient

async def main():
    async with OmnigentClient(base_url="http://localhost:8080") as client:
        session = client.session(model="archer")
        async for event in session.send("hello"):
            print(event)

asyncio.run(main())
```

### 使用语义块（Web、Slack 或任何自定义 UI）

```python
from omnigent_client import (
    BlockStream, TextChunk, ToolGroup, ResponseEndBlock,
    pipe, skip_intermediate_ends,
)

async def handle(websocket, session, text):
    block_stream = BlockStream()
    async for block in pipe(
        block_stream.stream(session, text),
        skip_intermediate_ends(),
    ):
        match block:
            case TextChunk(text=t):
                await websocket.send_json({"type": "text", "chunk": t})
            case ToolGroup(executions=execs):
                await websocket.send_json({"type": "tools", "data": [
                    {"name": e.name, "output": e.output} for e in execs
                ]})
            case ResponseEndBlock(status=s):
                await websocket.send_json({"type": "done", "status": s})
```

## `omnigent_ui_sdk` — 终端前端

基于 `omnigent_client` 的轻量层，用于构建终端 REPL。提供：

- **RichBlockFormatter** — 将 `StreamBlock` 值转换为 Rich 可渲染对象。子类化并重写一个方法即可自定义。
- **TerminalHost** — 管理 prompt_toolkit：固定输入栏、后台流式输出、Escape 取消、持久历史记录。

### 安装

```bash
pip install -e sdks/ui
```

（会自动拉取 `omnigent-client` 作为依赖。）

### 最小 REPL 示例

```python
import asyncio
from omnigent_client import (
    OmnigentClient, LocalServer, BlockStream,
    pipe, skip_intermediate_ends,
)
from omnigent_ui_sdk import RichBlockFormatter, TerminalHost

async def main():
    async with LocalServer(agent_path="./my-agent/") as server:
        client = server.client
        session = client.session(model="my-agent")
        block_stream = BlockStream()
        fmt = RichBlockFormatter()
        host = TerminalHost(model_name="my agent")

        async def on_input(text):
            host.output(fmt.user_message(text))
            async for block in pipe(
                block_stream.stream(session, text),
                skip_intermediate_ends(),
            ):
                for item in fmt.format(block):
                    host.output(item)
                await asyncio.sleep(0)

        async with host:
            host.output(fmt.welcome("my agent"))
            await host.run(on_input)

asyncio.run(main())
```

### 自定义

重写一个格式化器方法：

```python
class MyFormatter(RichBlockFormatter):
    def format_tool_group(self, block):
        from rich.tree import Tree
        tree = Tree("Tools")
        for ex in block.executions:
            tree.add(f"{ex.name} → {(ex.output or '')[:50]}")
        return [tree]
```

使用变换来重塑块流：

```python
from omnigent_client import pipe, skip_blocks, ReasoningBlock

stream = pipe(
    block_stream.stream(session, text),
    skip_blocks(ReasoningBlock),  # 隐藏思考过程
)
```

## 参考实现

内置 REPL 位于 `omnigent/repl/`，演示了所有功能：流式输出、工具调用、推理、斜杠命令、对话切换、耗时计时器。参见 `omnigent/repl/_repl.py`。