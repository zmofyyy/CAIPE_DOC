# 第 5 章：Graph 与 State 管理

## 5.1 LangGraph 概述

LangGraph 是 LangChain 生态中的图计算库，专门用于构建有状态的多智能体工作流。CAIPE 使用 LangGraph 定义 Supervisor 的核心逻辑。

## 5.2 State 定义

### 5.2.1 状态模型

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

### 5.2.2 Graph 入口

```python
# ai_platform_engineering/multi_agents/platform_engineer/graph.py

from ai_platform_engineering.multi_agents.platform_engineer.supervisor_agent import (
    AIPlatformEngineerMAS,
)

graph = AIPlatformEngineerMAS().get_graph()
```

`graph.py` 只是一个简单的重导出，真正的实现在 `supervisor_agent.py`（`AIPlatformEngineerMAS` 类）。

## 5.3 检查点 (Checkpointing)

### 5.3.1 检查点存储

CAIPE 支持两种检查点存储：

| 存储 | 类 | 用途 |
|------|------|------|
| **内存** | `InMemorySaver` | 开发/测试 |
| **MongoDB** | `MongoDBSaver` | 生产环境 |

```python
# deep_agent.py 中的检查点配置
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.checkpoint.mongodb import MongoDBSaver

# 开发环境
checkpoint_saver = InMemorySaver()

# 生产环境
checkpoint_saver = MongoDBSaver(
    uri=os.getenv("MONGODB_URI", "mongodb://localhost:27017"),
    db_name="caipe_checkpoints"
)
```

### 5.3.2 会话恢复

检查点允许 Agent 在会话间恢复状态：

```python
# 使用 thread_id 恢复会话
config = {
    "configurable": {
        "thread_id": "user-123-session-456"
    }
}

# 同一 thread_id 的请求共享状态
async for event in graph.astream_events(input, config=config):
    ...
```

## 5.4 Graph 结构

### 5.4.1 Deep Agent Graph

`create_deep_agent()` 创建的 Graph 包含以下节点：

```
┌─────────────────────────────────────────────────────────────┐
│                     Supervisor Graph                          │
├─────────────────────────────────────────────────────────────┤
│  Nodes:                                                     │
│  ├── supervisor (LLM 决策节点)                              │
│  ├── tools (工具调用节点)                                   │
│  ├── skills (Skills 路由节点)                               │
│  ├── deterministic (确定性任务节点)                         │
│  └── ... (其他中间件节点)                                   │
│                                                              │
│  Edges:                                                     │
│  ├── START → supervisor                                     │
│  ├── supervisor → tools (当需要调用工具时)                 │
│  ├── supervisor → skills (当匹配到 Skill 时)               │
│  ├── supervisor → END (当完成时)                           │
│  └── tools → supervisor (工具调用完成后)                   │
└─────────────────────────────────────────────────────────────┘
```

### 5.4.2 消息流转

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
│ Supervisor   │ ← LLM 决策：调用工具还是返回答案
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

## 5.5 Command 原语

LangGraph 使用 `Command` 原语在节点间跳转：

```python
from langgraph.types import Command

# 在节点中返回 Command 来控制图执行
def supervisor_node(state: AgentState) -> Command:
    # LLM 决策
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

## 5.6 状态持久化

### 5.6.1 MongoDB 持久化

```python
# 使用 MongoDB 存储会话状态
from pymongo import MongoClient
from langgraph.checkpoint.mongodb import MongoDBSaver

client = MongoClient(os.getenv("MONGODB_URI"))
saver = MongoDBSaver(client["caipe"]["checkpoints"])

graph = graph.compile(checkpointer=saver)
```

### 5.6.2 状态序列化

```python
# 状态中的消息会被序列化为 JSON 存储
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

## 5.7 图可视化

LangGraph 支持生成图形化的图定义：

```python
# 获取图的 Mermaid 表示
graph.get_graph().draw_mermaid()

# 或获取 ASCII 表示
print(graph.get_graph().print_ascii())
```

## 5.8 源码锚点

| 文件 | 行号 | 用途 |
|------|------|------|
| `state.py` | 1-38 | 状态模型定义 |
| `graph.py` | 1-3 | Graph 入口 |
| `deep_agent.py` | 500-700 | Graph 构建逻辑 |

## 5.9 本章小结

- LangGraph 使用 Pydantic 模型定义状态
- `InputState` / `OutputState` 包装消息
- Checkpoint 实现状态持久化和会话恢复
- `Command` 原语控制节点跳转
- 支持内存和 MongoDB 两种检查点存储
