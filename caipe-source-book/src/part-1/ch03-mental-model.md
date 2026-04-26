# 第 3 章：十分钟心智模型

> "一张总图建立全局认知"

## 3.1 系统全景图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              USER LAYER                                      │
│         ┌──────────────────┐          ┌──────────────────┐                 │
│         │   Next.js UI    │          │  Backstage UI    │                 │
│         │  (Port 3001)    │          │   (Plugin)       │                 │
│         └────────┬─────────┘          └────────┬─────────┘                 │
└──────────────────┼─────────────────────────────┼───────────────────────────┘
                   │                             │
                   │ A2A                         │ A2A
                   ▼                             ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         A2A GATEWAY LAYER                                   │
│              ┌────────────────────────────────────────┐                    │
│              │     Supervisor / Platform Engineer     │                    │
│              │         (Port 8000, Starlette)         │                    │
│              │  ┌─────────────────────────────────┐  │                    │
│              │  │     PlatformEngineerDeepAgent   │  │                    │
│              │  │         (LangGraph)              │  │                    │
│              │  └─────────────────────────────────┘  │                    │
│              └──────────────┬─────────────────────────┘                    │
└─────────────────────────────┼───────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
              │ MCP (stdio)   │ A2A (HTTP)    │ RAG (HTTP)
              ▼               ▼               ▼
┌──────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│   RAG Server     │ │  Remote Agents  │ │  MCP Servers   │
│   (Port 9446)    │ │                 │ │  (Go, stdio)   │
│                  │ │  ┌───────────┐  │ │                 │
│  ┌────────────┐  │ │  │  GitHub   │  │ │  ┌───────────┐  │
│  │ Vector DB │  │ │  │  Agent    │  │ │  │  mcp_     │  │
│  │ (Milvus)  │  │ │  └───────────┘  │ │  │  github   │  │
│  └────────────┘  │ │  ┌───────────┐  │ │  └───────────┘  │
│  ┌────────────┐  │ │  │  ArgoCD  │  │ │  ┌───────────┐  │
│  │  Neo4j     │  │ │  │  Agent    │  │ │  │  mcp_     │  │
│  │ (Graph)    │  │ │  └───────────┘  │ │  │  argocd   │  │
│  └────────────┘  │ │  ┌───────────┐  │ │  └───────────┘  │
│  ┌────────────┐  │ │  │  Jira    │  │ │                 │
│  │  Redis     │  │ │  │  Agent   │  │ │  (More agents)  │
│  │  (Queue)   │  │ │  └───────────┘  │ │                 │
│  └────────────┘  │ └─────────────────┘ └─────────────────┘
└──────────────────┘
```

## 3.2 核心组件职责

### 3.2.1 Supervisor (Platform Engineer)

| 职责 | 实现 |
|------|------|
| 理解用户意图 | LangGraph + LLM (GPT-4o, Claude, etc.) |
| 路由到子 Agent | A2A Client / MCP 工具调用 |
| 组装最终响应 | Streaming SSE 响应 |
| 管理会话状态 | MongoDB + LangGraph Checkpointing |

### 3.2.2 Sub-Agents

每个子 Agent 是独立的 A2A 服务器或 MCP 客户端：

| Agent | 协议 | 主要工具 |
|-------|------|----------|
| GitHub | A2A + MCP | gh CLI, GitHub API |
| ArgoCD | A2A + MCP | argocd CLI, ArgoCD API |
| Jira | A2A + MCP | jira CLI, Jira REST API |
| Slack | A2A + MCP | Slack Web API |
| PagerDuty | A2A + MCP | PagerDuty API |

### 3.2.3 MCP Servers

Go 实现的 MCP 服务器，提供标准化工具接口：

```
MCP Server (Go)
├── cmd/server/main.go      # 入口
├── tools/                  # 工具定义
│   ├── github/
│   │   ├── create_issue.go
│   │   ├── list_repos.go
│   │   └── ...
│   ├── argocd/
│   │   ├── sync_app.go
│   │   ├── get_status.go
│   │   └── ...
│   └── ...
└── transport/              # 传输层
    ├── stdio.go
    └── http.go
```

## 3.3 数据流

### 3.3.1 用户请求处理流程

```
1. User Input
   "Sync the production ArgoCD application"

2. UI → A2A Server
   POST /tasks/send-streaming
   { "prompt": "Sync the production ArgoCD application" }

3. Supervisor (Deep Agent)
   ├── 解析意图 → 需要调用 ArgoCD Agent
   ├── 调用 A2ARemoteAgentConnectTool
   │   └── POST http://agent-argocd:8000/tasks/send-streaming
   │
   └── ArgoCD Agent 处理
       ├── 调用 MCP tools/argocd/sync_app
       ├── 执行 argocd CLI
       └── 返回结果

4. Streaming Response
   SSE: TaskStatusUpdateEvent(working)
   SSE: TaskArtifactUpdateEvent(result)
   SSE: TaskStatusUpdateEvent(completed)

5. UI 渲染
   显示同步结果
```

### 3.3.2 工具调用流程

```
┌─────────────┐     MCP Tool Call      ┌─────────────┐     JSON-RPC      ┌─────────────┐
│   LangGraph │ ─────────────────────► │ MCP Client  │ ───────────────► │ MCP Server │
│   (Python)  │                        │  (Python)   │                  │   (Go)     │
└─────────────┘                        └─────────────┘                  └─────────────┘
      │                                      │                                  │
      │                                      │                                  ▼
      │                                      │                           ┌─────────────┐
      │                                      │                           │ External    │
      │                                      │                           │ API         │
      │                                      │                           │ (GitHub,    │
      │                                      │                           │  ArgoCD...) │
      │                                      │                           └─────────────┘
      ▼                                      ▼
┌─────────────┐                        ┌─────────────┐
│   LLM       │                        │   Result    │
│   Processing│                        │   Parsing   │
└─────────────┘                        └─────────────┘
```

## 3.4 A2A 协议概述

Google 的 Agent-to-Agent 协议定义了 Agent 之间的标准通信方式：

### 3.4.1 核心概念

| 概念 | 说明 |
|------|------|
| **Agent Card** | 描述 Agent 能力的元数据 JSON |
| **Task** | 用户请求的原子单元 |
| **Message** | 任务相关的内容消息 |
| **Artifact** | 任务产生的输出 |
| **Event** | 状态变化通知 |

### 3.4.2 端点

| 端点 | 方法 | 用途 |
|------|------|------|
| `/.well-known/agent-card.json` | GET | 获取 Agent 元数据 |
| `/tasks/send` | POST | 发送同步请求 |
| `/tasks/send-streaming` | POST | 发送流式请求 |

### 3.4.3 事件类型

```json
// TaskStatusUpdateEvent
{
  "type": "task_status_update",
  "task_id": "xxx",
  "status": "working" | "input_required" | "completed" | "failed"
}

// TaskArtifactUpdateEvent
{
  "type": "task_artifact_update",
  "task_id": "xxx",
  "artifact": {
    "name": "result",
    "parts": [{ "type": "text", "text": "..." }]
  }
}
```

## 3.5 MCP 协议概述

Model Context Protocol 提供标准化的工具调用接口：

### 3.5.1 架构

```
┌─────────────┐                    ┌─────────────┐
│   Host      │ ◄── JSON-RPC ────► │   Server    │
│  (Python)   │                    │    (Go)     │
└─────────────┘                    └─────────────┘
      │                                  │
      │                                  ▼
      │                           ┌─────────────┐
      │                           │  External   │
      │                           │   API      │
      │                           └─────────────┘
```

### 3.5.2 工具定义

```json
{
  "name": "github_create_issue",
  "description": "Create a new GitHub issue",
  "inputSchema": {
    "type": "object",
    "properties": {
      "owner": { "type": "string" },
      "repo": { "type": "string" },
      "title": { "type": "string" },
      "body": { "type": "string" }
    }
  }
}
```

## 3.6 十分钟速记

> 记住这 7 个关键点：

1. **CAIPE = Supervisor + Subagents** — Supervisor 理解意图，Subagents 执行操作
2. **两种部署模式** — 单节点 (MCP stdio) vs 多节点 (A2A HTTP)
3. **A2A 是胶水协议** — 连接 Supervisor 和 Subagents，支持流式 SSE
4. **MCP 是工具协议** — 连接 Subagents 和外部 API (GitHub, ArgoCD 等)
5. **RAG 增强智能** — 知识库提供上下文，减少幻觉
6. **LangGraph 是引擎** — 构建复杂的多步骤工作流
7. **Middleware 控制行为** — Skills、Policy、Deterministic 等中间件

## 3.7 源码锚点

| 文件 | 用途 |
|------|------|
| `utils/a2a_common/base_langgraph_agent.py` | A2A Agent 基类 |
| `multi_agents/platform_engineer/deep_agent.py` | Supervisor 主类 |
| `multi_agents/platform_engineer/graph.py` | LangGraph 定义 |
| `mcp/*/server.go` | MCP 服务器实现 |

## 3.8 扩展阅读

- [A2A 协议规范](https://google.github.io/A2A/)
- [MCP 协议规范](https://modelcontextprotocol.io/)
- [LangGraph 文档](https://langchain-ai.github.io/langgraph/)
