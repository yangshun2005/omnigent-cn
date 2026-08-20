# tests/integration/ — 各 Harness 的完整流程测试套件

真实服务器、真实 LLM 的完整流程测试，每个被封装的 harness 运行一次。这些测试取代了在旧版进程内运行时（PR #1800）中删除 `tests/inner/test_integration.py` 时所丢失的每个 harness 的信号，但它们运行的是生产服务器/运行器路径，而非旧版路径。

不要与 `tests/server/integration/` 混淆，后者是运行在默认 CI 矩阵中的 mock-LLM 服务器集成测试套件。

## 运行方式

- 从默认的 `pytest` 运行中排除（pyproject.toml 中的 `--ignore=tests/integration`），并额外以 `--integration` 作为门控条件。
- 每次调用运行一个 harness，通过 `--harness` 选择（无默认值；必须是 `claude-sdk`、`codex`、`openai-agents` 之一），模型通过 `--model` 固定。
- CI：每个 harness 对应 nightly.yml 矩阵中的一个任务；`claude-sdk-debug.yml` 用于使用 `-k` 进行聚焦的 claude-sdk 迭代。

本地示例（对于 claude-sdk / codex，必须安装 harness CLI；缺少 CLI 时会以明确原因跳过）：

```bash
pytest tests/integration/ --integration --profile <name> --llm-api-key $KEY \
    --harness claude-sdk --model databricks-claude-sonnet-4-6 -v

pytest tests/integration/ --integration --profile <name> --llm-api-key $KEY \
    --harness openai-agents --model databricks-gpt-5-4-mini -v

pytest tests/integration/ --integration --profile <name> --llm-api-key $KEY \
    --harness codex --model databricks-gpt-5-5 -v
```

## 完整流程测试

| 文件 | 不变量 |
|---|---|
| `test_smoke.py` | 单轮标记回显（基本 harness 存活检测） |
| `test_multi_turn.py` | 跨多次调度的三轮上下文保持 |
| `test_client_tools.py` | 隧道化的客户端工具结果线程进入下一轮的上下文 |
| `test_sharing.py` | EDIT 协作者的一轮能看到所有者的上下文并完成 |

每个文件刻意只包含一个完整流程测试：`--dist=loadscope` 按模块分组，因此不同的文件可以在 xdist 工作进程之间并行（每个工作进程获得自己的会话级实时服务器，与 `tests/e2e/` 相同）。

## 编写规则

- 保持每个测试在 CI 的每个测试 `--timeout=180` 上限之内（因此轮询上限设置为 50 秒）。不要添加 `llm_flaky` 或 `flaky` 标记。
- 提示词必须是命令式的，断言必须检查字面标记（`uuid` 十六进制），绝不能只检查“返回了一些文本”。
- 新增 harness？添加 nightly.yml 矩阵任务，并扩展 `conftest.py` 中的 `_SUPPORTED_HARNESSES`。

## Mock-LLM 模式

所有测试都针对始终开启的 mock LLM 服务器运行（无需真实网关凭据）。当未传递 `--llm-api-key` 时，`--integration` 门控被解除（`conftest.py::pytest_collection_modifyitems`）。

保持队列干净的一条规则：

- **中央队列重置** — `conftest.py` 中有一个自动使用、函数作用域的 `_reset_mock_llm_between_tests` fixture，它在每个测试前后清空共享的（会话作用域）mock 服务器队列。当队列耗尽或键控给另一个代理时，mock 服务器会回退到默认响应，因此如果没有此重置，脚本化测试会将响应泄漏到其兄弟测试中。不要添加每个文件的重置 fixture — 中央重置已覆盖整个目录。