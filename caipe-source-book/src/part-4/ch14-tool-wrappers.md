# 第 14 章：Tool Wrappers 工具包装器

## 14.1 概述

Python 端的 `langchain-mcp-adapters` 库负责加载 MCP 工具，并进行错误处理和输出截断。

## 14.2 工具加载

### 14.2.1 MultiServerMCPClient

```python
# ai_platform_engineering/utils/a2a_common/base_langgraph_agent.py

from langchain_mcp_adapters.client import MultiServerMCPClient

async def _load_mcp_tools(self, args: dict) -> list:
    """Load MCP tools for this agent."""

    agent_name = self.get_agent_name()
    mcp_mode = resolve_mcp_mode(agent_name)

    if mcp_mode == "stdio":
        # STDIO 模式
        config = self.get_mcp_config(server_path)
        async with MultiServerMCPClient(config) as client:
            tools = client.get_tools()
    else:
        # HTTP 模式
        config = self.get_mcp_http_config()
        async with MultiServerMCPClient({"localhost": config}) as client:
            tools = client.get_tools()

    # 应用工具包装器
    return self._wrap_mcp_tools(tools)
```

### 14.2.2 配置格式

```python
# STDIO 配置
config = {
    "github": {
        "command": "go",
        "args": ["run", "./mcp/github", "stdio"],
        "transport": "stdio"
    }
}

# HTTP 配置
config = {
    "github": {
        "url": "http://mcp-github:8080/mcp",
        "headers": {"Authorization": "Bearer token"}
    }
}
```

## 14.3 工具包装

### 14.3.1 错误处理包装

```python
# ai_platform_engineering/utils/deepagents_custom/tool_error_handling.py

def wrap_tools_with_error_handling(tools: List[BaseTool]) -> List[BaseTool]:
    """Wrap tools with error handling."""

    wrapped = []
    for tool in tools:
        wrapped_tool = _wrap_single_tool(tool)
        wrapped.append(wrapped_tool)

    return wrapped

def _wrap_single_tool(tool: BaseTool) -> BaseTool:
    """Wrap a single tool with error handling."""

    async def _run_with_error_handling(*args, **kwargs):
        try:
            result = await tool.ainvoke(*args, **kwargs)
            return result
        except Exception as e:
            # 转换为用户友好的错误消息
            return f"Error: {str(e)}"

    return tool.as_tool(
        func=_run_with_error_handling,
        name=tool.name,
        description=tool.description
    )
```

### 14.3.2 输出截断

```python
# base_langgraph_agent.py

CHUNK_SIZE_THRESHOLD = int(os.getenv("TOOL_OUTPUT_CHUNK_THRESHOLD", "50000"))
CHUNK_SIZE = int(os.getenv("TOOL_OUTPUT_CHUNK_SIZE", "10000"))

def _truncate_output(self, text: str) -> str:
    """Truncate tool output to prevent context overflow."""

    if len(text) <= CHUNK_SIZE_THRESHOLD:
        return text

    return text[:CHUNK_SIZE] + f"\n\n[Output truncated... Total {len(text)} chars]"
```

### 14.3.3 Token 清理

```python
def _sanitize_output(self, text: str) -> str:
    """Remove sensitive data from output."""

    # 移除 API keys
    text = re.sub(r'ghp_[a-zA-Z0-9]{36}', '[GITHUB_TOKEN]', text)
    text = re.sub(r'xoxb-[a-zA-Z0-9-]{25,}', '[SLACK_TOKEN]', text)

    # 移除 Bearer tokens
    text = re.sub(r'Bearer [a-zA-Z0-9._-]+', 'Bearer [TOKEN]', text)

    return text
```

## 14.4 工具元数据

### 14.4.1 存储工具信息

```python
# base_langgraph_agent.py

self.tools_info = {}

def _store_tools_info(self, tools: List[BaseTool]):
    """Store tool metadata for debugging."""

    for tool in tools:
        self.tools_info[tool.name] = {
            "description": tool.description,
            "args": tool.args if hasattr(tool, 'args') else None
        }
```

## 14.5 工具调用

### 14.5.1 异步调用

```python
async def _call_tool(self, tool_name: str, tool_input: Dict) -> str:
    """Call a tool and return result."""

    tool = self._get_tool(tool_name)

    try:
        result = await tool.ainvoke(tool_input)
        result = self._truncate_output(str(result))
        result = self._sanitize_output(result)
        return result
    except Exception as e:
        return f"Error calling {tool_name}: {str(e)}"
```

### 14.5.2 LangGraph Tool Node

LangGraph 的 `ToolNode` 自动处理工具调用：

```python
from langgraph.prebuilt import ToolNode

tool_node = ToolNode(tools)
```

## 14.6 上下文管理

### 14.6.1 上下文限制

```python
# context_config.py
llm_provider = os.getenv("LLM_PROVIDER", "azure-openai").lower()
max_context_tokens = get_context_limit_for_provider(llm_provider)
```

### 14.6.2 自动压缩

```python
# langmem_utils.py

async def summarize_messages(messages: List[BaseMessage]) -> List[BaseMessage]:
    """Summarize old messages to save context."""

    if len(messages) > MAX_MESSAGES:
        # 调用 LLM 总结旧消息
        summary = await summarize(messages[:-MAX_MESSAGES])
        return [SystemMessage(content=summary)] + messages[-MAX_MESSAGES:]

    return messages
```

## 14.7 源码锚点

| 文件 | 用途 |
|------|------|
| `base_langgraph_agent.py` | 工具加载和包装 |
| `tool_error_handling.py` | 错误处理 |
| `context_config.py` | 上下文限制 |
| `langmem_utils.py` | 消息总结 |

## 14.8 本章小结

- `MultiServerMCPClient` 加载所有 MCP 服务器的工具
- 工具包装器添加错误处理、输出截断、Token 清理
- LangGraph 的 `ToolNode` 处理工具调用循环
- 上下文管理防止 token 溢出
- 支持 STDIO 和 HTTP 两种 MCP 模式
