# 第 12 章：Task Events 事件系统

## 12.1 事件概述

A2A 协议使用事件驱动模型进行 Agent 间通信。事件通过 SSE (Server-Sent Events) 传输。

## 12.2 事件类型

| 事件类型 | 用途 | 产生时机 |
|----------|------|----------|
| `TaskStatusUpdateEvent` | 任务状态变化 | 状态转换时 |
| `TaskArtifactUpdateEvent` | 任务产物更新 | 内容产生时 |
| `TaskMessageEvent` | 任务消息 | 发送消息时 |

## 12.3 TaskStatusUpdateEvent

### 12.3.1 结构

```python
class TaskStatusUpdateEvent(BaseModel):
    type: Literal["task_status_update"] = "task_status_update"
    task_id: str
    status: TaskStatus
    timestamp: Optional[datetime] = None
    message: Optional[str] = None  # 状态说明
```

### 12.3.2 状态流转

```
SUBMITTED ──► WORKING ──┬─► COMPLETED
                       │
                       ├─► INPUT_REQUIRED ──► WORKING
                       │
                       ├─► FAILED
                       │
                       └─► CANCELED
```

### 12.3.3 事件示例

```json
{
  "type": "task_status_update",
  "task_id": "task-123",
  "status": "working",
  "message": "Processing your request"
}
```

## 12.4 TaskArtifactUpdateEvent

### 12.4.1 结构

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

### 12.4.2 事件示例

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

## 12.5 事件生成

### 12.5.1 在 Agent Executor 中

```python
async def execute(self, task: Task, context: Context) -> AsyncIterator[Event]:
    """Execute task and generate events."""

    task_id = task.task_id

    # 状态：处理中
    yield TaskStatusUpdateEvent(
        task_id=task_id,
        status=TaskStatus.WORKING
    )

    # 产物：初步响应
    yield TaskArtifactUpdateEvent(
        task_id=task_id,
        artifact=Artifact(
            name="response",
            parts=[Part(text="Processing...")]
        )
    )

    # 调用 LLM 或工具...

    # 状态：完成
    yield TaskStatusUpdateEvent(
        task_id=task_id,
        status=TaskStatus.COMPLETED
    )
```

### 12.5.2 在 Deep Agent 中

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

## 12.6 事件消费

### 12.6.1 前端 SSE 处理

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
# 默认实现，存储在内存中
task_store = InMemoryTaskStore()

# 任务生命周期
# 1. create_task() - 创建任务
# 2. get_task() - 获取任务
# 3. update_task_status() - 更新状态
# 4. append_task_artifact() - 添加产物
```

### 12.7.2 任务查询

```python
# 获取任务
task = await task_store.get_task(task_id)

# 列出所有任务
tasks = await task_store.list_tasks()

# 任务历史
history = await task_store.get_task_history(task_id)
```

## 12.8 推送通知

### 12.8.1 PushNotificationConfig

当 Agent 不在线时，可以配置推送通知：

```python
class PushNotificationConfig(BaseModel):
    url: str  # 回调 URL
    token: Optional[str] = None  # 认证 token
```

### 12.8.2 配置存储

```python
# 使用内存存储
push_config_store = InMemoryPushNotificationConfigStore()
```

## 12.9 源码锚点

| 文件 | 用途 |
|------|------|
| `a2a/types.py` | 事件类型定义 |
| `protocol_bindings/a2a/agent_executor.py` | 事件生成 |
| `protocol_bindings/a2a/main.py` | TaskStore 配置 |

## 12.10 本章小结

- Task 事件是 A2A 协议的核心通信机制
- `TaskStatusUpdateEvent` 通知状态变化
- `TaskArtifactUpdateEvent` 传输内容产物
- TaskStore 管理任务生命周期
- 事件通过 SSE 实时推送到客户端
