# Chapter 10: A2A Client

## 10.1 Overview

The A2A Client is used by the Supervisor to invoke remote Sub-Agents. In CAIPE, this is implemented through `A2ARemoteAgentConnectTool`.

## 10.2 A2ARemoteAgentConnectTool

### 10.2.1 Definition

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

### 10.2.2 LangChain Tool Wrapper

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

## 10.3 Invocation Flow

### 10.3.1 Request Sending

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

### 10.3.2 Agent Card Fetching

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

## 10.4 Retry Mechanism

### 10.4.1 Automatic Retry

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

## 10.5 Error Handling

### 10.5.1 Error Types

| Error Type | Cause | Handling |
|------------|-------|----------|
| `AgentNotFoundError` | Agent Card fetch failed | Check Agent URL |
| `AgentTimeoutError` | Response timeout | Retry or adjust timeout |
| `AgentServerError` | Agent internal error | Check Agent logs |
| `HTTPStatusError` | HTTP error status | Handle based on status code |

### 10.5.2 Error Conversion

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

## 10.6 Integration with LangGraph

### 10.6.1 Tool Definition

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

## 10.7 Performance Considerations

### 10.7.1 Connection Pool

```python
# Reuse HTTP client
self._httpx_client = httpx.AsyncClient(
    timeout=self.timeout,
    limits=httpx.Limits(
        max_keepalive_connections=10,
        max_connections=20
    )
)
```

### 10.7.2 Heartbeat

```python
# Send heartbeat periodically to keep connection alive
async def _heartbeat(self):
    while True:
        await asyncio.sleep(30)
        try:
            await self._httpx_client.get(f"{self.base_url}/health")
        except Exception:
            logger.warning(f"Heartbeat failed for {self.agent_name}")
```

## 10.8 Source Code Anchors

| File | Purpose |
|------|---------|
| `utils/a2a_common/a2a_remote_agent_connect.py` | A2A client implementation |
| `utils/a2a_common/base_langgraph_agent.py` | Base agent class |

## 10.9 Chapter Summary

- `A2ARemoteAgentConnectTool` is the core tool for invoking remote agents
- Supports streaming responses and automatic retry
- Integrated into LangGraph via LangChain's `@tool` decorator
- Error handling converts to user-friendly messages
- Connection pool and heartbeat ensure reliability
