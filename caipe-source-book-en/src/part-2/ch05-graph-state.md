# Chapter 5: Graph and State Management

## 5.1 LangGraph Overview

LangGraph is a graph computing library in the LangChain ecosystem, specifically designed for building stateful multi-agent workflows. CAIPE uses LangGraph to define the core logic of Supervisor.

## 5.2 State Definition

### 5.2.1 State Model

```python
# ai_platform_engineering/multi_agents/platform_engineer/state.py

class MsgType(Enum):
    human = "human"
    assistant = "assistant"

class Message(BaseModel):
    type: MsgType = Field(
        ...,
        description="indicates the originator of the message, a human or an assistant"
    )
    content: str = Field(..., description="the content of the message")

class InputState(BaseModel):
    messages: Optional[list[Message]] = None

class OutputState(BaseModel):
    messages: Optional[list[Message]] = None

class AgentState(BaseModel):
    input: InputState
    output: Optional[OutputState] = None
```

### 5.2.2 Graph Entry

```python
# ai_platform_engineering/multi_agents/platform_engineer/graph.py

from ai_platform_engineering.multi_agents.platform_engineer.supervisor_agent import (
    AIPlatformEngineerMAS,
)

graph = AIPlatformEngineerMAS().get_graph()
```

`graph.py` is just a simple re-export; the actual implementation is in `supervisor_agent.py` (`AIPlatformEngineerMAS` class).

## 5.3 Checkpointing

### 5.3.1 Checkpoint Storage

CAIPE supports two checkpoint storage options:

| Storage | Class | Use Case |
|---------|-------|----------|
| **Memory** | `InMemorySaver` | Development/Testing |
| **MongoDB** | `MongoDBSaver` | Production |

```python
# Checkpoint configuration in deep_agent.py
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.checkpoint.mongodb import MongoDBSaver

# Development environment
checkpoint_saver = InMemorySaver()

# Production environment
checkpoint_saver = MongoDBSaver(
    uri=os.getenv("MONGODB_URI", "mongodb://localhost:27017"),
    db_name="caipe_checkpoints"
)
```

### 5.3.2 Session Recovery

Checkpoints allow Agents to recover state between sessions:

```python
# Use thread_id to recover session
config = {
    "configurable": {
        "thread_id": "user-123-session-456"
    }
}

# Requests with the same thread_id share state
async for event in graph.astream_events(input, config=config):
    ...
```

## 5.4 Graph Structure

### 5.4.1 Deep Agent Graph

The Graph created by `create_deep_agent()` contains the following nodes:

```
┌─────────────────────────────────────────────────────────────┐
│                     Supervisor Graph                          │
├─────────────────────────────────────────────────────────────┤
│  Nodes:                                                     │
│  ├── supervisor (LLM decision node)                         │
│  ├── tools (tool call node)                                 │
│  ├── skills (Skills routing node)                           │
│  ├── deterministic (deterministic task node)               │
│  └── ... (other middleware nodes)                           │
│                                                              │
│  Edges:                                                     │
│  ├── START → supervisor                                     │
│  ├── supervisor → tools (when tool call needed)            │
│  ├── supervisor → skills (when Skill matched)              │
│  ├── supervisor → END (when completed)                      │
│  └── tools → supervisor (after tool call completes)         │
└─────────────────────────────────────────────────────────────┘
```

### 5.4.2 Message Flow

```
User Input
    │
    ▼
┌──────────────┐
│ InputState   │ ← messages: [HumanMessage]
└──────────────┘
    │
    ▼
┌──────────────┐
│ Supervisor   │ ← LLM decision: call tools or return answer
│  (LLM Call)  │
└──────────────┘
    │
    ├─── Tool Call ───→ ┌──────────────┐ ───→ Supervisor
    │                   │ Tools Node   │
    │                   └──────────────┘
    │
    └─── Final Answer ──→ ┌──────────────┐
                          │ OutputState  │
                          └──────────────┘
                              │
                              ▼
                         User Response
```

## 5.5 Command Primitive

LangGraph uses the `Command` primitive for jumping between nodes:

```python
from langgraph.types import Command

# Return Command in a node to control graph execution
def supervisor_node(state: AgentState) -> Command:
    # LLM decision
    decision = llm_decide(state.messages[-1].content)

    if decision.needs_tool:
        return Command(
            goto="tools",
            update={"messages": state.messages + [decision.tool_call]}
        )
    elif decision.needs_skill:
        return Command(
            goto="skills",
            update={"messages": state.messages + [decision.skill_selection]}
        )
    else:
        return Command(
            goto=END,
            update={"messages": state.messages + [decision.final_answer]}
        )
```

## 5.6 State Persistence

### 5.6.1 MongoDB Persistence

```python
# Use MongoDB to store session state
from pymongo import MongoClient
from langgraph.checkpoint.mongodb import MongoDBSaver

client = MongoClient(os.getenv("MONGODB_URI"))
saver = MongoDBSaver(client["caipe"]["checkpoints"])

graph = graph.compile(checkpointer=saver)
```

### 5.6.2 State Serialization

```python
# Messages in state are serialized to JSON for storage
{
    "thread_id": "abc-123",
    "checkpoint_id": "1a2b3c",
    "state": {
        "input": {
            "messages": [
                {"type": "human", "content": "Sync ArgoCD app"},
                {"type": "assistant", "content": "I'll help you sync..."},
            ]
        }
    },
    "created_at": "2025-01-15T10:30:00Z"
}
```

## 5.7 Graph Visualization

LangGraph supports generating graphical graph definitions:

```python
# Get Mermaid representation of the graph
graph.get_graph().draw_mermaid()

# Or get ASCII representation
print(graph.get_graph().print_ascii())
```

## 5.8 Source Code Anchors

| File | Line Numbers | Purpose |
|------|--------------|---------|
| `state.py` | 1-38 | State model definition |
| `graph.py` | 1-3 | Graph entry |
| `deep_agent.py` | 500-700 | Graph construction logic |

## 5.9 Chapter Summary

- LangGraph uses Pydantic models to define state
- `InputState` / `OutputState` wrap messages
- Checkpoint enables state persistence and session recovery
- `Command` primitive controls node navigation
- Supports both memory and MongoDB checkpoint storage