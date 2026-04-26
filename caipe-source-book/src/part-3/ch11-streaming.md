# 第 11 章：Streaming 架构

## 11.1 概述

CAIPE 支持两种流式响应模式，通过 `USE_STRUCTURED_RESPONSE` 环境变量控制。

## 11.2 两种响应模式

| 模式 | `USE_STRUCTURED_RESPONSE` | 机制 | 延迟 |
|------|---------------------------|------|------|
| **Marker Mode** | `false` | LLM 输出 `[FINAL ANSWER]` marker | 低 |
| **Structured Mode** | `true` | LLM 调用 `ResponseFormat` tool | ~15s |

## 11.3 Marker Mode

### 11.3.1 流程

```
User Request
    │
    ▼
┌────────────────────────────────────────┐
│  LLM 生成响应                          │
│  ├── 思考过程 (隐藏)                   │
│  ├── 工具调用                          │
│  └── [FINAL ANSWER] + 最终答案         │
└────────────────────────────────────────┘
    │
    ▼
┌────────────────────────────────────────┐
│  Parser 解析                           │
│  ├── 提取 [FINAL ANSWER] 后的内容      │
│  └── 设置 is_final_answer=True         │
└────────────────────────────────────────┘
    │
    ▼
SSE: {"type": "text", "is_final_answer": true}
```

### 11.3.2 LLM 输出示例

```
I'll search for information about ArgoCD sync.

[SEARCH] searching knowledge base...

[FINAL ANSWER]
## ArgoCD Application Sync

To sync an ArgoCD application, use the following command:

argocd app sync <app-name>

For more details, see the official documentation.
```

## 11.4 Structured Mode

### 11.4.1 流程

```
User Request
    │
    ▼
┌────────────────────────────────────────┐
│  LLM (Planning)                        │
│  └── 生成结构化 JSON 响应              │
└────────────────────────────────────────┘
    │
    ▼
┌────────────────────────────────────────┐
│  ResponseFormat Tool                   │
│  ├── content: "markdown content"       │
│  └── metadata: {...}                   │
└────────────────────────────────────────┘
    │
    ▼
┌────────────────────────────────────────┐
│  Parser 解析                           │
│  └── 提取 content 字段                │
└────────────────────────────────────────┘
    │
    ▼
SSE: {"type": "text", "is_final_answer": true}
```

### 11.4.2 响应格式

```python
class PlatformEngineerResponse(BaseModel):
    """Structured response format for Platform Engineer."""

    content: str = Field(
        description="The final answer in markdown format"
    )
    metadata: Optional[Dict[str, Any]] = Field(
        description="Additional metadata about the response",
        default=None
    )
```

## 11.5 SSE 事件结构

### 11.5.1 TaskStatusUpdateEvent

```json
{
  "type": "task_status_update",
  "task_id": "abc-123",
  "status": "working",
  "timestamp": "2025-01-15T10:30:00Z"
}
```

状态值：
- `submitted` — 任务已提交
- `working` — 处理中
- `input_required` — 需要用户输入
- `completed` — 已完成
- `failed` — 失败
- `canceled` — 已取消

### 11.5.2 TaskArtifactUpdateEvent

```json
{
  "type": "task_artifact_update",
  "task_id": "abc-123",
  "artifact": {
    "name": "response",
    "parts": [
      {
        "type": "text",
        "text": "Here is the response..."
      }
    ]
  }
}
```

### 11.5.3 元数据标志

```json
{
  "type": "text",
  "text": "Processing...",
  "is_narration": true,
  "is_final_answer": false
}
```

| 标志 | 含义 |
|------|------|
| `is_narration` | 叙述性文本（工具调用说明等） |
| `is_final_answer` | 最终答案片段 |

## 11.6 SSE 实现

### 11.6.1 Server-Sent Events

```python
# 使用 Starlette SSE
from starlette.responses import StreamingResponse

async def tasks_send_streaming(request: Request):
    """Handle streaming task request."""

    async def event_generator():
        async for event in agent.execute(task):
            yield f"data: {json.dumps(event)}\n\n"

    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream"
    )
```

### 11.6.2 事件格式化

```python
def format_event(event: Dict) -> str:
    """Format event as SSE data."""

    # 添加元数据
    event["is_narration"] = not event.get("is_final_answer", False)
    event["timestamp"] = datetime.utcnow().isoformat()

    return f"data: {json.dumps(event)}\n\n"
```

## 11.7 前端处理

### 11.7.1 EventSource

```javascript
const eventSource = new EventSource('/tasks/send-streaming', {
  method: 'POST',
  body: JSON.stringify({ prompt: userInput })
});

eventSource.onmessage = (event) => {
  const data = JSON.parse(event.data);

  if (data.type === 'task_artifact_update') {
    appendToChat(data.artifact.parts[0].text, {
      isNarration: data.is_narration,
      isFinal: data.is_final_answer
    });
  }
};
```

## 11.8 配置选项

```bash
# 启用结构化响应（默认）
USE_STRUCTURED_RESPONSE=true

# 禁用结构化响应，使用 Marker 模式
USE_STRUCTURED_RESPONSE=false

# 两种模式的切换影响
# - USE_STRUCTURED_RESPONSE=true: 更干净的输出，但有 ~15s 延迟
# - USE_STRUCTURED_RESPONSE=false: 即时响应，但输出包含 [FINAL ANSWER] marker
```

## 11.9 源码锚点

| 文件 | 用途 |
|------|------|
| `deep_agent.py` | 流式响应入口 |
| `prompts.py` | Marker 定义 |
| `response_format.py` | Structured Response 格式 |
| `protocol_bindings/a2a/agent.py` | SSE 实现 |

## 11.10 本章小结

- CAIPE 支持 Marker Mode 和 Structured Mode 两种响应格式
- Marker Mode 通过 `[FINAL ANSWER]` 分割内容
- Structured Mode 使用 `ResponseFormat` tool 生成干净输出
- SSE 事件包含 `is_narration` 和 `is_final_answer` 标志
- 前端根据标志决定如何渲染内容
