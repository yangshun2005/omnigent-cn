# LLM 客户端设计

## 概述

`llms/` 模块是一个客户端多提供商 LLM SDK，用于替代 litellm。它以 **OpenAI Responses API** 作为其公共接口，并将请求路由到任何受支持的 LLM 提供商。在内部，它使用 **Chat Completions 作为通用语言** —— 每个提供商适配器在 Chat Completions 格式与该提供商的原生 API 之间进行转换。

转换逻辑移植自 MLflow AI Gateway 适配器（master 分支 + TomeHirata 的提供商 PR #21990–#21999）。

## 公共 API

```python
from llms import Client

client = Client()

# 非流式
resp = client.responses.create(
    input=[{"role": "user", "content": "Hello"}],
    instructions="You are a helpful assistant.",
    model="anthropic/claude-sonnet-4-20250514",
    tools=[{"type": "function", "function": {...}}],
    reasoning={"effort": "high", "summary": "concise"},
)
# resp.output -> MessageOutput / FunctionCallOutput 项列表
# resp.model -> str
# resp.usage -> Usage

# 流式
for event in client.responses.create(..., stream=True):
    if event.type == "response.output_text.delta":
        print(event.delta, end="")
    elif event.type == "response.completed":
        final = event.response
```

模型字符串使用 `"provider/model-name"` 格式。如果未提供提供商前缀，则默认为 `"openai"`。

---

## 架构

```
llms/
  __init__.py              # 导出 Client
  client.py                # 包含 .responses.create() 的 Client 类
  types.py                 # Response/流式数据类
  routing.py               # "anthropic/claude-..." -> 提供商 + 模型
  _responses_to_chat.py    # Responses API <-> Chat Completions 转换
  adapters/
    __init__.py            # get_adapter() 注册表
    base.py                # BaseAdapter 抽象基类
    openai.py              # OpenAI + OpenAI 兼容（Groq、DeepSeek、xAI、OpenRouter、Ollama）
    anthropic.py           # Anthropic Messages API
    gemini.py              # Gemini generateContent API
    bedrock.py             # AWS Bedrock Converse API
    vertex.py              # Vertex AI（Gemini 格式 + GCP 认证）
    databricks.py          # Databricks（OpenAI 兼容 + OAuth）
```

### 请求流程

```
client.responses.create(input, instructions, model, tools, stream)
  │
  ├─ routing.parse_model_string(model) -> (provider, model_name)
  │
  ├─ _responses_to_chat.responses_input_to_chat_messages(input, instructions)
  │     Responses API 项 -> Chat Completions 消息
  │
  ├─ adapter = get_adapter(provider)
  │
  ├─ adapter.chat_completions(messages, model_name, tools, stream, extra)
  │     Chat Completions -> 提供商原生 -> HTTP -> 提供商响应 -> Chat Completions
  │
  └─ _responses_to_chat.chat_response_to_response(chat_dict)
        Chat Completions 响应 -> Response 数据类
        （流式时为 chat_stream_to_response_events）
```

---

## 类型 — `types.py`

与 `workflow.py` 中 `_response_to_dict()` 和 `_accumulate_stream()` 的属性访问模式匹配的数据类。

### 响应类型

```python
@dataclass
class OutputText:
    type: str = "output_text"  # 始终为 "output_text"
    text: str

@dataclass
class MessageOutput:
    type: str = "message"  # 始终为 "message"
    content: list[OutputText]

@dataclass
class FunctionCallOutput:
    type: str = "function_call"  # 始终为 "function_call"
    call_id: str
    name: str
    arguments: str

@dataclass
class Usage:
    input_tokens: int | None
    output_tokens: int | None
    total_tokens: int | None

@dataclass
class Response:
    output: list[MessageOutput | FunctionCallOutput]
    model: str
    usage: Usage | None
```

### 流式事件类型

```python
@dataclass
class ResponseTextDeltaEvent:
    type: str = "response.output_text.delta"
    delta: str

@dataclass
class ResponseCompletedEvent:
    type: str = "response.completed"
    response: Response
```

推理事件（`response.reasoning_text.delta`、`response.reasoning_summary_text.delta`）仅由 OpenAI 发出。非 OpenAI 提供商不会发出这些事件 —— `_accumulate_stream()` 可以优雅地处理这种情况。

---

## 路由 — `routing.py`

```python
@dataclass
class RoutedModel:
    provider: str   # 例如 "anthropic"
    model: str      # 例如 "claude-sonnet-4-20250514"

def parse_model_string(model: str) -> RoutedModel:
    """
    解析 "provider/model-name" -> RoutedModel。
    无 "/" 时提供商默认为 "openai"。
    """
```

---

## 转换层 — `_responses_to_chat.py`

### 输入：Responses API -> Chat Completions

| Responses API 输入 | Chat Completions 消息 |
|---|---|
| `instructions` 字符串 | `{"role": "system", "content": instructions}` |
| `{"role": "user", "content": "..."}` | `{"role": "user", "content": "..."}` |
| `{"role": "assistant", "content": "..."}` | `{"role": "assistant", "content": "..."}` |
| `{"type": "function_call", "call_id": "...", "name": "...", "arguments": "..."}` | 合并到带有 `tool_calls` 数组的助手消息中 |
| `{"type": "function_call_output", "call_id": "...", "output": "..."}` | `{"role": "tool", "tool_call_id": "...", "content": "..."}` |

### 输出：Chat Completions -> Responses API

| Chat Completions 响应 | Responses API 输出 |
|---|---|
| `choices[0].message.content` | 包含 `OutputText` 的 `MessageOutput` |
| `choices[0].message.tool_calls` | `FunctionCallOutput` 项列表 |
| `usage.prompt_tokens / completion_tokens` | `Usage(input_tokens, output_tokens, total_tokens)` |

### 流式：Chat Completions 块 -> Responses API 事件

- 文本内容增量 -> `ResponseTextDeltaEvent`
- 工具调用增量跨块累积
- 设置 `finish_reason` -> 带有组装好的 `Response` 的 `ResponseCompletedEvent`

---

## 适配器

### 基础适配器 — `adapters/base.py`

```python
class BaseAdapter(ABC):
    @abstractmethod
    def chat_completions(
        self,
        messages: list[dict[str, Any]],
        model: str,
        tools: list[dict[str, Any]] | None,
        stream: bool,
        extra: dict[str, Any],
    ) -> dict[str, Any] | Iterator[dict[str, Any]]:
        """
        发送 Chat Completions 请求。
        stream=False：返回 Chat Completions 响应字典。
        stream=True：返回 Chat Completions 块字典的迭代器。
        """
        ...
```

### OpenAI + 兼容 — `adapters/openai.py`

Chat Completions 本身就是原生格式。转换极少（将模型添加到载荷中）。流式解析 SSE 行。

`OpenAICompatibleAdapter` 子类接受可配置的 `base_url` 和 `api_key_env`，适用于所有 OpenAI 兼容提供商：

| 提供商 | `base_url` | `api_key_env` |
|----------|-----------|---------------|
| `openai` | `https://api.openai.com/v1` | `OPENAI_API_KEY` |
| `groq` | `https://api.groq.com/openai/v1` | `GROQ_API_KEY` |
| `deepseek` | `https://api.deepseek.com/v1` | `DEEPSEEK_API_KEY` |
| `xai` | `https://api.x.ai/v1` | `XAI_API_KEY` |
| `openrouter` | `https://openrouter.ai/api/v1` | `OPENROUTER_API_KEY` |
| `ollama` | `http://localhost:11434/v1` | （无） |

通过同步 `httpx` 进行 HTTP 通信（已是项目依赖）。

### Anthropic — `adapters/anthropic.py`

移植自 `mlflow/gateway/providers/anthropic.py`。关键转换：

**请求（Chat Completions -> Anthropic Messages API）：**
- 系统消息提取 -> 顶层 `system` 字段
- 助手的 `tool_calls` -> `tool_use` 内容块
- 工具消息 -> 用户角色中的 `tool_result` 块
- OpenAI 工具 -> `name/description/input_schema` 格式
- `tool_choice` 映射：`"none"/"auto"/"required"` -> Anthropic 对应值
- 温度减半（OpenAI 0-2 范围 -> Anthropic 0-1 范围）

**响应（Anthropic -> Chat Completions）：**
- `type` 为 `text` 的 `content` 块 -> 助手消息内容
- `type` 为 `tool_use` 的 `content` 块 -> `tool_calls` 数组
- `stop_reason` 映射：`max_tokens` -> `length`，否则为 `stop`
- `usage.input_tokens/output_tokens` -> `prompt_tokens/completion_tokens`

**流式：** 解析 SSE 事件（`message_start`、`content_block_start`、`content_block_delta`、`message_delta`）。组装为 Chat Completions 流式块。

认证：`ANTHROPIC_API_KEY` 环境变量。请求头：`x-api-key`、`anthropic-version: 2023-06-01`。
端点：`https://api.anthropic.com/v1/messages`

### Gemini — `adapters/gemini.py`

移植自 `mlflow/gateway/providers/gemini.py`。关键转换：

**请求（Chat Completions -> Gemini）：**
- 消息 -> `contents`，带角色映射（`assistant` -> `model`）
- 系统消息 -> `system_instruction`
- 工具调用 -> `functionCall` 部分
- 工具结果 -> 用户角色中的 `functionResponse` 部分
- 工具 -> 带 `parametersJsonSchema` 的 `functionDeclarations`
- 生成配置键映射（`stop` -> `stopSequences`、`max_tokens` -> `maxOutputTokens` 等）

**响应（Gemini -> Chat Completions）：**
- `candidates[0].content.parts[0].text` -> 助手内容
- `functionCall` 部分 -> `tool_calls`（Gemini 缺少 ID 时使用 MD5 `call_id` 回退）
- `usageMetadata` -> 用量

认证：通过 `x-goog-api-key` 请求头传递 `GOOGLE_API_KEY`。
端点：`https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`
流式：`:streamGenerateContent?alt=sse`

### Bedrock — `adapters/bedrock.py`

移植自 `mlflow/gateway/providers/bedrock.py`（Converse API）。

**请求（Chat Completions -> Bedrock Converse）：**
- 系统消息 -> `system` 提示
- 用户/助手消息 -> 带 `text` 的内容块
- 工具结果 -> 用户角色中的 `toolResult` 块
- 工具 -> 带 `toolSpec` 条目的 `toolConfig`
- 生成参数 -> `inferenceConfig`（temperature、topP、maxTokens、stopSequences）

**响应（Bedrock Converse -> Chat Completions）：**
- `output.message.content` 块 -> 文本内容和/或 `tool_calls`
- `stopReason` 映射：`tool_use` -> `tool_calls`，否则为 `stop`
- `usage.inputTokens/outputTokens/totalTokens` -> Chat Completions 用量

使用 `boto3`（惰性导入，同步）。从环境变量认证：`AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`AWS_DEFAULT_REGION`。

### Vertex AI — `adapters/vertex.py`

继承 Gemini 转换逻辑。不同的认证和端点：
- 认证：`google.auth` 应用默认凭据或服务账号（惰性导入）
- 端点：`https://{location}-aiplatform.googleapis.com/v1/projects/{project}/locations/{location}/publishers/google/models/{model}:generateContent`
- 从环境变量配置：`VERTEX_PROJECT`、`VERTEX_LOCATION`

### Databricks — `adapters/databricks.py`

扩展 OpenAI 兼容适配器，添加 Databricks 认证：
- 认证：环境变量中的 `DATABRICKS_HOST` + `DATABRICKS_TOKEN`。Bearer 令牌。
- 基础 URL：`{DATABRICKS_HOST}/serving-endpoints`

---

## 与 workflow.py 的集成

替换非常简洁：

```python
# 之前
import openai
_openai_client = openai.OpenAI()
resp = _openai_client.responses.create(
    input=input_items, instructions=instructions,
    model="gpt-5.4", tools=tools, stream=True,
)

# 之后
from llms import Client
_llm_client = Client()
resp = _llm_client.responses.create(
    input=input_items, instructions=instructions,
    model="openai/gpt-5.4", tools=tools, stream=True,
)
```

`_response_to_dict()` 和 `_accumulate_stream()` 无需修改即可工作 —— 它们访问 `.type`、`.output`、`.delta`、`.response`、`.content`、`.text`、`.call_id`、`.name`、`.arguments` 属性，这些属性由 `llms.types` 数据类提供。

不带提供商前缀的模型字符串默认为 `"openai"`，以保持向后兼容。

---

## 依赖

- `httpx`（已在 pyproject.toml 中）—— 所有提供商的 HTTP 客户端
- `boto3` —— 惰性导入，仅用于 Bedrock
- `google-auth` —— 惰性导入，仅用于 Vertex AI
- 无 litellm、无 aiohttp、无 fastapi
- `openai` SDK 不被 llms 模块本身使用（它直接进行原始 HTTP 调用）

## 实施阶段

1. **阶段 1 — 核心管道**：types、routing、_responses_to_chat、基础适配器、client、__init__
2. **阶段 2 — OpenAI 适配器 + workflow 替换**：adapters/openai.py、更新 workflow.py
3. **阶段 3 — Anthropic 适配器**：adapters/anthropic.py
4. **阶段 4 — Gemini 适配器**：adapters/gemini.py
5. **阶段 5 — 其余部分**：adapters/bedrock.py、adapters/vertex.py、adapters/databricks.py