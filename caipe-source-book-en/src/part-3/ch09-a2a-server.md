# Chapter 9: A2A Server Implementation

## 9.1 A2A Protocol Overview

A2A (Agent-to-Agent) is a protocol standard proposed by Google for communication between agents. CAIPE implements this using the `python-a2a` library.

### 9.1.1 Core Components

| Component | Purpose |
|-----------|---------|
| `AgentCard` | Describes agent capability metadata |
| `TaskStore` | Stores task state |
| `RequestHandler` | Handles incoming requests |
| `EventQueue` | Manages SSE event streaming |

### 9.1.2 Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/.well-known/agent-card.json` | GET | Get agent metadata |
| `/tasks/send` | POST | Synchronous request |
| `/tasks/send-streaming` | POST | Streaming request |

## 9.2 Server Entry Point

### 9.2.1 Starlette Application

```python
# ai_platform_engineering/multi_agents/platform_engineer/protocol_bindings/a2a/main.py

from a2a.server.apps import A2AStarletteApplication
from a2a.server.request_handlers import DefaultRequestHandler
from a2a.server.tasks import (
    InMemoryTaskStore,
    InMemoryPushNotificationConfigStore,
)

# Create request handler
request_handler = DefaultRequestHandler(
    agent_executor=AIPlatformEngineerA2AExecutor(),
    task_store=InMemoryTaskStore(),
)

# Build A2A application
a2a_server = A2AStarletteApplication(
    agent_card=get_agent_card(host, port, external_url),
    http_handler=request_handler
)

app = a2a_server.build()
```

### 9.2.2 Startup Configuration

```python
# Environment variables
host = os.getenv('A2A_HOST', 'localhost')
port = int(os.getenv('A2A_PORT', '8000'))
external_url = os.getenv('EXTERNAL_URL')  # Externally accessible URL
```

## 9.3 Agent Card

### 9.3.1 Definition

```python
def get_agent_card(host: str, port: int, external_url: str = None):
    """Build agent card for A2A protocol."""

    capabilities = AgentCapabilities(
        streaming=True,
        pushNotifications=True
    )

    skill = AgentSkill(
        id='ai_platform_engineer',
        name=agent_name,
        description=agent_description,
        tags=platform_registry.AGENT_NAMES,
        examples=agent_skill_examples,
    )

    if external_url:
        agent_url = external_url
    else:
        agent_url = f'http://{host}:{port}/'

    return AgentCard(
        name=agent_name,
        description=agent_description,
        url=agent_url,
        version=get_version(),
        defaultInputModes=['text', 'text/plain'],
        defaultOutputModes=['text', 'text/plain'],
        capabilities=capabilities,
        skills=[skill],
    )
```

### 9.3.2 JSON Output

```json
{
  "name": "AI Platform Engineer",
  "description": "Multi-agent system for platform engineering",
  "url": "http://localhost:8000/",
  "version": "0.3.0",
  "capabilities": {
    "streaming": true,
    "pushNotifications": true
  },
  "skills": [
    {
      "id": "ai_platform_engineer",
      "name": "AI Platform Engineer",
      "description": "...",
      "examples": ["Sync ArgoCD app", "Create GitHub issue"]
    }
  ]
}
```

## 9.4 Agent Executor

### 9.4.1 Executor Implementation

```python
# protocol_bindings/a2a/agent_executor.py

class AIPlatformEngineerA2AExecutor(BaseAgentExecutor):
    """A2A executor for Platform Engineer Supervisor."""

    async def execute(self, task: Task, context: Context) -> AsyncIterator[Event]:
        """Execute a task and yield events."""

        # 1. Parse input
        prompt = task.input.text

        # 2. Invoke Deep Agent
        async for chunk in deep_agent.serve_stream(prompt):
            # 3. Generate TaskArtifactUpdateEvent
            yield TaskArtifactUpdateEvent(
                task_id=task.task_id,
                artifact=Artifact(
                    name="response",
                    parts=[Part(text=chunk)]
                )
            )

        # 4. Generate TaskCompletedEvent
        yield TaskStatusUpdateEvent(
            task_id=task.task_id,
            status=TaskStatus.COMPLETED
        )
```

## 9.5 Task Management

### 9.5.1 InMemoryTaskStore

```python
# Default in-memory storage (dev/test)
task_store = InMemoryTaskStore()

# Production can replace with persistent storage
# task_store = RedisTaskStore(...)
```

### 9.5.2 Task Status

```python
class TaskStatus(Enum):
    SUBMITTED = "submitted"
    WORKING = "working"
    INPUT_REQUIRED = "input_required"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELED = "canceled"
```

## 9.6 CORS Configuration

```python
# CORS middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Should be restricted in production
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## 9.7 Metrics Collection

```python
# Prometheus metrics middleware
from ai_platform_engineering.utils.metrics import PrometheusMetricsMiddleware

app.add_middleware(PrometheusMetricsMiddleware)
```

## 9.8 Source Code Anchors

| File | Line | Purpose |
|------|------|---------|
| `protocol_bindings/a2a/main.py` | 1-250 | A2A Server entry |
| `protocol_bindings/a2a/main.py` | 74-102 | Agent Card generation |
| `protocol_bindings/a2a/agent_executor.py` | - | Executor implementation |
| `a2a/server/apps.py` | - | A2A Starlette application |

## 9.9 Chapter Summary

- A2A Server is built on Starlette
- Agent Card describes agent capabilities and endpoints
- DefaultRequestHandler processes all A2A requests
- InMemoryTaskStore manages task state
- Supports CORS and Prometheus metrics
