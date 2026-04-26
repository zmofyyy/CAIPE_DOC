# Chapter 14: Tool Wrappers

## 14.1 Overview

The `langchain-mcp-adapters` library on the Python side is responsible for loading MCP tools, with error handling and output truncation.

## 14.2 Tool Loading

### 14.2.1 MultiServerMCPClient

```python
# ai_platform_engineering/utils/a2a_common/base_langgraph_agent.py

from langchain_mcp_adapters.client import MultiServerMCPClient

async def _load_mcp_tools(self, args: dict) -> list:
    """Load MCP tools for this agent."""

    agent_name = self.get_agent_name()
    mcp_mode = resolve_mcp_mode(agent_name)

    if mcp_mode == "stdio":
        # STDIO mode
        config = self.get_mcp_config(server_path)
        async with MultiServerMCPClient(config) as client:
            tools = client.get_tools()
    else:
        # HTTP mode
        config = self.get_mcp_http_config()
        async with MultiServerMCPClient({"localhost": config}) as client:
            tools = client.get_tools()

    # Apply tool wrappers
    return self._wrap_mcp_tools(tools)
```

### 14.2.2 Configuration Format

```python
# STDIO configuration
config = {
    "github": {
        "command": "go",
        "args": ["run", "./mcp/github", "stdio"],
        "transport": "stdio"
    }
}

# HTTP configuration
config = {
    "github": {
        "url": "http://mcp-github:8080/mcp",
        "headers": {"Authorization": "Bearer token"}
    }
}
```

## 14.3 Tool Wrapping

### 14.3.1 Error Handling Wrapper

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
            # Convert to user-friendly error message
            return f"Error: {str(e)}"

    return tool.as_tool(
        func=_run_with_error_handling,
        name=tool.name,
        description=tool.description
    )
```

### 14.3.2 Output Truncation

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

### 14.3.3 Token Sanitization

```python
def _sanitize_output(self, text: str) -> str:
    """Remove sensitive data from output."""

    # Remove API keys
    text = re.sub(r'ghp_[a-zA-Z0-9]{36}', '[GITHUB_TOKEN]', text)
    text = re.sub(r'xoxb-[a-zA-Z0-9-]{25,}', '[SLACK_TOKEN]', text)

    # Remove Bearer tokens
    text = re.sub(r'Bearer [a-zA-Z0-9._-]+', 'Bearer [TOKEN]', text)

    return text
```

## 14.4 Tool Metadata

### 14.4.1 Storing Tool Information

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

## 14.5 Tool Invocation

### 14.5.1 Async Invocation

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

LangGraph's `ToolNode` automatically handles tool invocation:

```python
from langgraph.prebuilt import ToolNode

tool_node = ToolNode(tools)
```

## 14.6 Context Management

### 14.6.1 Context Limits

```python
# context_config.py
llm_provider = os.getenv("LLM_PROVIDER", "azure-openai").lower()
max_context_tokens = get_context_limit_for_provider(llm_provider)
```

### 14.6.2 Auto Compression

```python
# langmem_utils.py

async def summarize_messages(messages: List[BaseMessage]) -> List[BaseMessage]:
    """Summarize old messages to save context."""

    if len(messages) > MAX_MESSAGES:
        # Call LLM to summarize old messages
        summary = await summarize(messages[:-MAX_MESSAGES])
        return [SystemMessage(content=summary)] + messages[-MAX_MESSAGES:]

    return messages
```

## 14.7 Source Code Anchors

| File | Purpose |
|------|---------|
| `base_langgraph_agent.py` | Tool loading and wrapping |
| `tool_error_handling.py` | Error handling |
| `context_config.py` | Context limits |
| `langmem_utils.py` | Message summarization |

## 14.8 Chapter Summary

- `MultiServerMCPClient` loads tools from all MCP servers
- Tool wrappers add error handling, output truncation, token sanitization
- LangGraph's `ToolNode` handles the tool invocation loop
- Context management prevents token overflow
- Supports both STDIO and HTTP MCP modes
