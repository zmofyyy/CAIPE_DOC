# 第 9 章：A2A Server 实现

## 9.1 A2A 协议概述

A2A (Agent-to-Agent) 是 Google 提出的协议标准，用于 Agent 之间的通信。CAIPE 使用 `python-a2a` 库实现。

### 9.1.1 核心组件

| 组件 | 用途 |
|------|------|
| `AgentCard` | 描述 Agent 能力元数据 |
| `TaskStore` | 存储 Task 状态 |
| `RequestHandler` | 处理传入请求 |
| `EventQueue` | 管理 SSE 事件流 |

### 9.1.2 端点

| 端点 | 方法 | 用途 |
|------|------|------|
| `/.well-known/agent-card.json` | GET | 获取 Agent 元数据 |
| `/tasks/send` | POST | 同步请求 |
| `/tasks/send-streaming` | POST | 流式请求 |

## 9.2 Server 入口

### 9.2.1 Starlette 应用

```python
# ai_platform_engineering/multi_agents/platform_engineer/protocol_bindings/a2a/main.py

from a2a.server.apps import A2AStarletteApplication
from a2a.server.request_handlers import DefaultRequestHandler
from a2a.server.tasks import (
    InMemoryTaskStore,
    InMemoryPushNotificationConfigStore,
)

# 创建请求处理器
request_handler = DefaultRequestHandler(
    agent_executor=AIPlatformEngineerA2AExecutor(),
    task_store=InMemoryTaskStore(),
)

# 构建 A2A 应用
a2a_server = A2AStarletteApplication(
    agent_card=get_agent_card(host, port, external_url),
    http_handler=request_handler
)

app = a2a_server.build()
```

### 9.2.2 启动配置

```python
# 环境变量
host = os.getenv('A2A_HOST', 'localhost')
port = int(os.getenv('A2A_PORT', '8000'))
external_url = os.getenv('EXTERNAL_URL')  # 外部可访问的 URL
```

## 9.3 Agent Card

### 9.3.1 定义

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

### 9.3.2 JSON 输出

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

### 9.4.1 Executor 实现

```python
# protocol_bindings/a2a/agent_executor.py

class AIPlatformEngineerA2AExecutor(BaseAgentExecutor):
    """A2A executor for Platform Engineer Supervisor."""

    async def execute(self, task: Task, context: Context) -> AsyncIterator[Event]:
        """Execute a task and yield events."""

        # 1. 解析输入
        prompt = task.input.text

        # 2. 调用 Deep Agent
        async for chunk in deep_agent.serve_stream(prompt):
            # 3. 生成 TaskArtifactUpdateEvent
            yield TaskArtifactUpdateEvent(
                task_id=task.task_id,
                artifact=Artifact(
                    name="response",
                    parts=[Part(text=chunk)]
                )
            )

        # 4. 生成 TaskCompletedEvent
        yield TaskStatusUpdateEvent(
            task_id=task.task_id,
            status=TaskStatus.COMPLETED
        )
```

## 9.5 Task 管理

### 9.5.1 InMemoryTaskStore

```python
# 默认使用内存存储（开发/测试）
task_store = InMemoryTaskStore()

# 生产环境可替换为持久化存储
# task_store = RedisTaskStore(...)
```

### 9.5.2 Task 状态

```python
class TaskStatus(Enum):
    SUBMITTED = "submitted"
    WORKING = "working"
    INPUT_REQUIRED = "input_required"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELED = "canceled"
```

## 9.6 CORS 配置

```python
# CORS 中间件
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # 生产环境应限制
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## 9.7 指标收集

```python
# Prometheus 指标中间件
from ai_platform_engineering.utils.metrics import PrometheusMetricsMiddleware

app.add_middleware(PrometheusMetricsMiddleware)
```

## 9.8 源码锚点

| 文件 | 行号 | 用途 |
|------|------|------|
| `protocol_bindings/a2a/main.py` | 1-250 | A2A Server 入口 |
| `protocol_bindings/a2a/main.py` | 74-102 | Agent Card 生成 |
| `protocol_bindings/a2a/agent_executor.py` | - | Executor 实现 |
| `a2a/server/apps.py` | - | A2A Starlette 应用 |

## 9.9 本章小结

- A2A Server 基于 Starlette 构建
- Agent Card 描述 Agent 能力和端点
- DefaultRequestHandler 处理所有 A2A 请求
- InMemoryTaskStore 管理 Task 状态
- 支持 CORS 和 Prometheus 指标
