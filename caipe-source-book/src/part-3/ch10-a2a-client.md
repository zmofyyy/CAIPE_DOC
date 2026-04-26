# 第 10 章：A2A Client 客户端

## 10.1 概述

A2A Client 用于 Supervisor 调用远程 Sub-Agent。CAIPE 中通过 `A2ARemoteAgentConnectTool` 实现。

## 10.2 A2ARemoteAgentConnectTool

### 10.2.1 定义

```python
# ai_platform_engineering/utils/a2a_common/a2a_remote_agent_connect.py

from langchain_core.tools import tool

class A2ARemoteAgentConnectTool:
    """Tool for calling remote A2A agents."""

    def __init__(
        self,
        agent_name: str,
        agent_card_url: str,
        timeout: int = 120,
        max_retries: int = 3
    ):
        self.agent_name = agent_name
        self.agent_card_url = agent_card_url
        self.timeout = timeout
        self.max_retries = max_retries
        self._httpx_client = httpx.AsyncClient(timeout=timeout)

    async def invoke(self, prompt: str, session_id: str = None) -> AsyncIterator[str]:
        """Invoke remote agent and yield streaming responses."""
        ...
```

### 10.2.2 LangChain Tool 包装

```python
@tool
def invoke_agent(
    agent_name: str,
    prompt: str,
    session_id: Annotated[str, InjectedToolCallId] = None
) -> str:
    """Invoke a remote A2A agent.

    Args:
        agent_name: Name of the agent to invoke
        prompt: The prompt to send to the agent

    Returns:
        The agent's response
    """
    tool = A2ARemoteAgentConnectTool(...)
    return await tool.invoke(prompt)
```

## 10.3 调用流程

### 10.3.1 请求发送

```python
async def invoke(self, prompt: str, session_id: str = None) -> AsyncIterator[str]:
    """Send request to remote A2A agent."""

    url = f"{self.base_url}/tasks/send-streaming"

    payload = {
        "sessionId": session_id,
        "input": {
            "text": prompt
        }
    }

    headers = {
        "Content-Type": "application/json",
        "Accept": "text/event-stream"
    }

    async with self._httpx_client.stream(
        "POST",
        url,
        json=payload,
        headers=headers
    ) as response:
        async for line in response.aiter_lines():
            if line.startswith("data: "):
                data = json.loads(line[6:])
                yield self._parse_event(data)
```

### 10.3.2 Agent Card 获取

```python
async def get_agent_card(self) -> Optional[Dict]:
    """Fetch and cache agent card."""

    if self._agent_card_cache:
        return self._agent_card_cache

    try:
        response = await self._httpx_client.get(
            f"{self.base_url}/.well-known/agent-card.json"
        )
        self._agent_card_cache = response.json()
        return self._agent_card_cache
    except Exception:
        return None
```

## 10.4 重试机制

### 10.4.1 自动重试

```python
async def invoke_with_retry(self, prompt: str) -> AsyncIterator[str]:
    """Invoke with automatic retry on failure."""

    last_error = None

    for attempt in range(self.max_retries):
        try:
            async for chunk in self.invoke(prompt):
                yield chunk
            return  # Success
        except httpx.HTTPStatusError as e:
            last_error = e
            if e.response.status_code >= 500:
                await asyncio.sleep(2 ** attempt)  # Exponential backoff
                continue
            raise
        except Exception as e:
            last_error = e
            await asyncio.sleep(2 ** attempt)
            continue

    raise A2AClientError(f"Failed after {self.max_retries} retries: {last_error}")
```

## 10.5 错误处理

### 10.5.1 错误类型

| 错误类型 | 原因 | 处理 |
|----------|------|------|
| `AgentNotFoundError` | Agent Card 获取失败 | 检查 Agent URL |
| `AgentTimeoutError` | 响应超时 | 重试或调整超时 |
| `AgentServerError` | Agent 内部错误 | 查看 Agent 日志 |
| `HTTPStatusError` | HTTP 错误状态 | 根据状态码处理 |

### 10.5.2 错误转换

```python
def _handle_error(self, error: Exception) -> str:
    """Convert error to user-friendly message."""

    if isinstance(error, httpx.TimeoutException):
        return f"Agent {self.agent_name} timed out after {self.timeout}s"
    elif isinstance(error, httpx.HTTPStatusError):
        return f"Agent {self.agent_name} returned {error.response.status_code}"
    else:
        return f"Agent {self.agent_name} error: {str(error)}"
```

## 10.6 集成到 LangGraph

### 10.6.1 工具定义

```python
# deep_agent.py
from ai_platform_engineering.utils.a2a_common.a2a_remote_agent_connect import (
    A2ARemoteAgentConnectTool
)

def _create_remote_agent_tools() -> List[StructuredTool]:
    """Create tools for calling remote A2A agents."""

    tools = []

    for agent_name, agent_config in remote_agents.items():
        tool = A2ARemoteAgentConnectTool(
            agent_name=agent_name,
            agent_card_url=agent_config["agent_card_url"],
        )
        tools.append(tool.as_langchain_tool())

    return tools
```

## 10.7 性能考虑

### 10.7.1 连接池

```python
# 复用 HTTP 客户端
self._httpx_client = httpx.AsyncClient(
    timeout=self.timeout,
    limits=httpx.Limits(
        max_keepalive_connections=10,
        max_connections=20
    )
)
```

### 10.7.2 心跳检测

```python
# 定期发送心跳保持连接
async def _heartbeat(self):
    while True:
        await asyncio.sleep(30)
        try:
            await self._httpx_client.get(f"{self.base_url}/health")
        except Exception:
            logger.warning(f"Heartbeat failed for {self.agent_name}")
```

## 10.8 源码锚点

| 文件 | 用途 |
|------|------|
| `utils/a2a_common/a2a_remote_agent_connect.py` | A2A 客户端实现 |
| `utils/a2a_common/base_langgraph_agent.py` | 基础 Agent 类 |

## 10.9 本章小结

- `A2ARemoteAgentConnectTool` 是调用远程 Agent 的核心工具
- 支持流式响应和自动重试
- 通过 LangChain 的 `@tool` 装饰器集成到 LangGraph
- 错误处理转换为用户友好的消息
- 连接池和心跳检测确保可靠性
