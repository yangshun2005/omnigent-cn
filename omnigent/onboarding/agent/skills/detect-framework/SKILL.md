---
name: detect-framework
description: 从代码导入中检测 Python 智能体框架，并将其映射到 Omnigent 执行器类型。当用户有现有智能体代码需要集成时加载。
---

# 框架检测

当用户有想要集成到 Omnigent 中的现有 Python 代码时，从导入语句中检测框架，并推荐合适的执行器类型。

## 检测流程

1. 询问用户其智能体代码的路径（如果启用了文件系统访问，则查看当前目录中的 Python 文件）。

2. 扫描 Python 文件中的导入模式。按以下优先级顺序检查：

| 导入模式 | 框架 | 执行器类型 |
|---------------|-----------|---------------|
| `import anthropic` 或 `from anthropic` + 智能体模式（例如 `Agent`、`tool`、系统提示设置） | Claude SDK | `claude_sdk` |
| `import openai` 或 `from openai` + 智能体模式（例如 `Agent`、`Runner`、`function_tool`） | OpenAI Agents SDK | `agents_sdk` |
| `from langgraph` 或 `import langgraph` | LangGraph | 尚不支持 |
| `from deepagents` 或 `import deepagents` | DeepAgents | 尚不支持 |
| `from langchain` 或 `import langchain` | LangChain | 尚不支持 |
| `from crewai` 或 `import crewai` | CrewAI | 尚不支持 |
| `from autogen` 或 `import autogen` | AutoGen | 尚不支持 |
| 以上都不是 | 未知 | 尚不支持 |

3. 报告发现结果并推荐执行器类型。

## 为每种执行器类型生成的内容

### `llm`（默认 — 无现有代码）

生成标准智能体目录：
```yaml
executor:
  type: llm  # 或完全省略（llm 是默认值）
```

### `claude_sdk`

用户的 Claude SDK 代码直接运行。生成指向其入口模块的配置：
```yaml
executor:
  type: claude_sdk
```

### `agents_sdk`

用户的 OpenAI Agents SDK 代码直接运行：
```yaml
executor:
  type: agents_sdk
```

## 询问不支持的框架

如果用户的框架不受原生支持，请告知他们：
- 说明 Omnigent 目前没有针对该框架的支持执行器。
- 主动提供预填的 GitHub Issue URL，请求对该框架的一流支持。
- 如果他们想重新开始，建议生成一个标准的 `llm` 智能体。
- Issue URL 格式：`https://github.com/dbczumar/omnigent/issues/new?title=...&body=...`