# Chapter 12: Task Events System

## 12.1 Events Overview

The A2A protocol uses an event-driven model for inter-agent communication. Events are transmitted via SSE (Server-Sent Events).

## 12.2 Event Types

| Event Type | Purpose | When Generated |
|------------|---------|----------------|
| `TaskStatusUpdateEvent` | Task status change | On status transition |
| `TaskArtifactUpdateEvent` | Task artifact update | When content is generated |
| `TaskMessageEvent` | Task message | When sending message |

## 12.3 TaskStatusUpdateEvent

### 12.3.1 Structure

```python
class TaskStatusUpdateEvent(BaseModel):
    type: Literal["task_status_update"] = "task_status_update"
    task_id: str
    status: TaskStatus
    timestamp: Optional[datetime] = None
    message: Optional[str] = None  # Status description
```

### 12.3.2 Status Flow

```
SUBMITTED ──► WORKING ──┬─► COMPLETED
                       │
                       ├─► INPUT_REQUIRED ──► WORKING
                       │
                       ├─► FAILED
                       │
                       └─► CANCELED
```

### 12.3.3 Event Example

```json
{
  "type": "task_status_update",
  "task_id": "task-123",
  "status": "working",
  "message": "Processing your request"
}
```

## 12.4 TaskArtifactUpdateEvent

### 12.4.1 Structure

```python
class TaskArtifactUpdateEvent(BaseModel):
    type: Literal["task_artifact_update"] = "task_artifact_update"
    task_id: str
    artifact: Artifact
    timestamp: Optional[datetime] = None

class Artifact(BaseModel):
    name: str
    parts: List[Part]
    metadata: Optional[Dict[str, Any]] = None

class Part(BaseModel):
    type: Literal["text", "data"] = "text"
    text: Optional[str] = None
    data: Optional[Any] = None
```

### 12.4.2 Event Example

```json
{
  "type": "task_artifact_update",
  "task_id": "task-123",
  "artifact": {
    "name": "response",
    "parts": [
      {
        "type": "text",
        "text": "I'll help you sync the ArgoCD application."
      }
    ]
  }
}
```

## 12.5 Event Generation

### 12.5.1 In Agent Executor

```python
async def execute(self, task: Task, context: Context) -> AsyncIterator[Event]:
    """Execute task and generate events."""

    task_id = task.task_id

    # Status: Working
    yield TaskStatusUpdateEvent(
        task_id=task_id,
        status=TaskStatus.WORKING
    )

    # Artifact: Initial response
    yield TaskArtifactUpdateEvent(
        task_id=task_id,
        artifact=Artifact(
            name="response",
            parts=[Part(text="Processing...")]
        )
    )

    # Call LLM or tools...

    # Status: Completed
    yield TaskStatusUpdateEvent(
        task_id=task_id,
        status=TaskStatus.COMPLETED
    )
```

### 12.5.2 In Deep Agent

```python
async def serve_stream(self, prompt: str) -> AsyncIterator[str]:
    """Stream response as SSE events."""

    async for event in self._graph.astream_events({"messages": [...]}, ...):
        if event["event"] == "on_chat_model_stream":
            text = event["data"]["chunk"].content

            yield json.dumps({
                "type": "task_artifact_update",
                "text": text,
                "is_final_answer": False
            })
```

## 12.6 Event Consumption

### 12.6.1 Frontend SSE Processing

```javascript
const eventSource = new EventSource('/tasks/send-streaming');

eventSource.addEventListener('task_status_update', (e) => {
  const data = JSON.parse(e.data);
  updateTaskStatus(data.task_id, data.status);
});

eventSource.addEventListener('task_artifact_update', (e) => {
  const data = JSON.parse(e.data);
  appendArtifact(data.artifact);
});
```

## 12.7 TaskStore

### 12.7.1 InMemoryTaskStore

```python
# Default implementation, stored in memory
task_store = InMemoryTaskStore()

# Task lifecycle
# 1. create_task() - Create task
# 2. get_task() - Get task
# 3. update_task_status() - Update status
# 4. append_task_artifact() - Add artifact
```

### 12.7.2 Task Query

```python
# Get task
task = await task_store.get_task(task_id)

# List all tasks
tasks = await task_store.list_tasks()

# Task history
history = await task_store.get_task_history(task_id)
```

## 12.8 Push Notifications

### 12.8.1 PushNotificationConfig

When an agent is not online, push notifications can be configured:

```python
class PushNotificationConfig(BaseModel):
    url: str  # Callback URL
    token: Optional[str] = None  # Auth token
```

### 12.8.2 Config Storage

```python
# Using in-memory storage
push_config_store = InMemoryPushNotificationConfigStore()
```

## 12.9 Source Code Anchors

| File | Purpose |
|------|---------|
| `a2a/types.py` | Event type definitions |
| `protocol_bindings/a2a/agent_executor.py` | Event generation |
| `protocol_bindings/a2a/main.py` | TaskStore configuration |

## 12.10 Chapter Summary

- Task events are the core communication mechanism of the A2A protocol
- `TaskStatusUpdateEvent` notifies status changes
- `TaskArtifactUpdateEvent` transmits content artifacts
- TaskStore manages task lifecycle
- Events are pushed to clients in real-time via SSE
