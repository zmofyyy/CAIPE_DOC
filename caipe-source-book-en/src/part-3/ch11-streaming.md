# Chapter 11: Streaming Architecture

## 11.1 Overview

CAIPE supports two streaming response modes, controlled by the `USE_STRUCTURED_RESPONSE` environment variable.

## 11.2 Two Response Modes

| Mode | `USE_STRUCTURED_RESPONSE` | Mechanism | Latency |
|------|---------------------------|-----------|---------|
| **Marker Mode** | `false` | LLM outputs `[FINAL ANSWER]` marker | Low |
| **Structured Mode** | `true` | LLM calls `ResponseFormat` tool | ~15s |

## 11.3 Marker Mode

### 11.3.1 Flow

```
User Request
    │
    ▼
┌────────────────────────────────────────┐
│  LLM generates response                │
│  ├── Thinking process (hidden)         │
│  ├── Tool calls                        │
│  └── [FINAL ANSWER] + final answer    │
└────────────────────────────────────────┘
    │
    ▼
┌────────────────────────────────────────┐
│  Parser extracts                      │
│  ├── Extract content after [FINAL ANSWER] │
│  └── Set is_final_answer=True          │
└────────────────────────────────────────┘
    │
    ▼
SSE: {"type": "text", "is_final_answer": true}
```

### 11.3.2 LLM Output Example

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

### 11.4.1 Flow

```
User Request
    │
    ▼
┌────────────────────────────────────────┐
│  LLM (Planning)                        │
│  └── Generate structured JSON response │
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
│  Parser extracts                      │
│  └── Extract content field            │
└────────────────────────────────────────┘
    │
    ▼
SSE: {"type": "text", "is_final_answer": true}
```

### 11.4.2 Response Format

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

## 11.5 SSE Event Structure

### 11.5.1 TaskStatusUpdateEvent

```json
{
  "type": "task_status_update",
  "task_id": "abc-123",
  "status": "working",
  "timestamp": "2025-01-15T10:30:00Z"
}
```

Status values:
- `submitted` — Task submitted
- `working` — Processing
- `input_required` — User input required
- `completed` — Completed
- `failed` — Failed
- `canceled` — Canceled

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

### 11.5.3 Metadata Flags

```json
{
  "type": "text",
  "text": "Processing...",
  "is_narration": true,
  "is_final_answer": false
}
```

| Flag | Meaning |
|------|---------|
| `is_narration` | Narrative text (tool call descriptions, etc.) |
| `is_final_answer` | Final answer fragment |

## 11.6 SSE Implementation

### 11.6.1 Server-Sent Events

```python
# Using Starlette SSE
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

### 11.6.2 Event Formatting

```python
def format_event(event: Dict) -> str:
    """Format event as SSE data."""

    # Add metadata
    event["is_narration"] = not event.get("is_final_answer", False)
    event["timestamp"] = datetime.utcnow().isoformat()

    return f"data: {json.dumps(event)}\n\n"
```

## 11.7 Frontend Processing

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

## 11.8 Configuration Options

```bash
# Enable structured response (default)
USE_STRUCTURED_RESPONSE=true

# Disable structured response, use Marker mode
USE_STRUCTURED_RESPONSE=false

# Impact of switching between modes
# - USE_STRUCTURED_RESPONSE=true: Cleaner output, but ~15s latency
# - USE_STRUCTURED_RESPONSE=false: Immediate response, but output contains [FINAL ANSWER] marker
```

## 11.9 Source Code Anchors

| File | Purpose |
|------|---------|
| `deep_agent.py` | Streaming response entry |
| `prompts.py` | Marker definition |
| `response_format.py` | Structured Response format |
| `protocol_bindings/a2a/agent.py` | SSE implementation |

## 11.10 Chapter Summary

- CAIPE supports Marker Mode and Structured Mode two response formats
- Marker Mode splits content via `[FINAL ANSWER]`
- Structured Mode uses `ResponseFormat` tool to generate clean output
- SSE events contain `is_narration` and `is_final_answer` flags
- Frontend decides how to render content based on flags
