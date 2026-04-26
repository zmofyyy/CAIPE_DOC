# Chapter 3: Ten-Minute Mental Model

> "One diagram to build global understanding"

## 3.1 System Panorama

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

## 3.2 Core Component Responsibilities

### 3.2.1 Supervisor (Platform Engineer)

| Responsibility | Implementation |
|----------------|----------------|
| Understand user intent | LangGraph + LLM (GPT-4o, Claude, etc.) |
| Route to sub-agents | A2A Client / MCP tool calls |
| Assemble final response | Streaming SSE response |
| Manage session state | MongoDB + LangGraph Checkpointing |

### 3.2.2 Sub-Agents

Each sub-agent is an independent A2A server or MCP client:

| Agent | Protocol | Main Tools |
|-------|----------|------------|
| GitHub | A2A + MCP | gh CLI, GitHub API |
| ArgoCD | A2A + MCP | argocd CLI, ArgoCD API |
| Jira | A2A + MCP | jira CLI, Jira REST API |
| Slack | A2A + MCP | Slack Web API |
| PagerDuty | A2A + MCP | PagerDuty API |

### 3.2.3 MCP Servers

Go-implemented MCP servers providing standardized tool interfaces:

```
MCP Server (Go)
├── cmd/server/main.go      # Entry
├── tools/                  # Tool definitions
│   ├── github/
│   │   ├── create_issue.go
│   │   ├── list_repos.go
│   │   └── ...
│   ├── argocd/
│   │   ├── sync_app.go
│   │   ├── get_status.go
│   │   └── ...
│   └── ...
└── transport/              # Transport layer
    ├── stdio.go
    └── http.go
```

## 3.3 Data Flow

### 3.3.1 User Request Processing Flow

```
1. User Input
   "Sync the production ArgoCD application"

2. UI → A2A Server
   POST /tasks/send-streaming
   { "prompt": "Sync the production ArgoCD application" }

3. Supervisor (Deep Agent)
   ├── Parse intent → Need to call ArgoCD Agent
   ├── Call A2ARemoteAgentConnectTool
   │   └── POST http://agent-argocd:8000/tasks/send-streaming
   │
   └── ArgoCD Agent processing
       ├── Call MCP tools/argocd/sync_app
       ├── Execute argocd CLI
       └── Return result

4. Streaming Response
   SSE: TaskStatusUpdateEvent(working)
   SSE: TaskArtifactUpdateEvent(result)
   SSE: TaskStatusUpdateEvent(completed)

5. UI Rendering
   Display sync result
```

### 3.3.2 Tool Call Flow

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

## 3.4 A2A Protocol Overview

Google's Agent-to-Agent protocol defines standard communication between agents:

### 3.4.1 Core Concepts

| Concept | Description |
|---------|-------------|
| **Agent Card** | JSON metadata describing agent capabilities |
| **Task** | Atomic unit of user request |
| **Message** | Content message related to task |
| **Artifact** | Output produced by task |
| **Event** | Notification of state change |

### 3.4.2 Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/.well-known/agent-card.json` | GET | Get agent metadata |
| `/tasks/send` | POST | Send synchronous request |
| `/tasks/send-streaming` | POST | Send streaming request |

### 3.4.3 Event Types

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

## 3.5 MCP Protocol Overview

Model Context Protocol provides standardized tool calling interfaces:

### 3.5.1 Architecture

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

### 3.5.2 Tool Definition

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

## 3.6 Ten-Minute Memory Aid

> Remember these 7 key points:

1. **CAIPE = Supervisor + Subagents** — Supervisor understands intent, Subagents execute operations
2. **Two deployment modes** — Single-node (MCP stdio) vs multi-node (A2A HTTP)
3. **A2A is the glue protocol** — Connects Supervisor and Subagents, supports streaming SSE
4. **MCP is the tool protocol** — Connects Subagents and external APIs (GitHub, ArgoCD, etc.)
5. **RAG augments intelligence** — Knowledge base provides context, reduces hallucinations
6. **LangGraph is the engine** — Builds complex multi-step workflows
7. **Middleware controls behavior** — Skills, Policy, Deterministic middleware

## 3.7 Source Code Anchors

| File | Purpose |
|------|---------|
| `utils/a2a_common/base_langgraph_agent.py` | A2A Agent base class |
| `multi_agents/platform_engineer/deep_agent.py` | Supervisor main class |
| `multi_agents/platform_engineer/graph.py` | LangGraph definition |
| `mcp/*/server.go` | MCP server implementations |

## 3.8 Further Reading

- [A2A Protocol Specification](https://google.github.io/A2A/)
- [MCP Protocol Specification](https://modelcontextprotocol.io/)
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
