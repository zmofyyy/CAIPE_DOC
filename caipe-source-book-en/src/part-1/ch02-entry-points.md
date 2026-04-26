# Chapter 2: Runtime Modes and Entry Points

## 2.1 Two Deployment Modes

CAIPE supports two completely different deployment architectures, controlled by the `DISTRIBUTED_AGENTS` environment variable:

### 2.1.1 Single-Node Mode

All agents run in a single process, communicating via MCP stdio:

```bash
# Run single-node mode
docker compose -f docker-compose.single-node.yaml --profile caipe-ui up

# Development mode
docker compose -f docker-compose.dev.yaml \
  --profile caipe-supervisor \
  --profile caipe-mongodb \
  --profile caipe-ui up --build
```

**Characteristics**:
- Simple, easy for development and testing
- All tools via local MCP calls
- No network overhead, lowest latency
- Difficult to independently scale specific agents

### 2.1.2 Multi-Node Mode

Supervisor orchestrates multiple remote agents via A2A protocol:

```bash
# Run multi-node mode (default)
docker compose --profile caipe-ui up

# Development mode (all agents distributed)
DISTRIBUTED_AGENTS=all docker compose -f docker-compose.dev.yaml \
  --profile caipe-supervisor \
  --profile caipe-mongodb \
  --profile caipe-ui up --build

# Hybrid mode (only specific agents distributed)
DISTRIBUTED_AGENTS=argocd,github docker compose -f docker-compose.dev.yaml \
  --profile caipe-supervisor \
  --profile caipe-mongodb \
  --profile caipe-ui up --build
```

**Characteristics**:
- Each agent can be independently deployed and scaled
- Support for different agent versions coexisting
- Network communication overhead
- Suitable for production environments

## 2.2 Entry Point Analysis

### 2.2.1 Main Entry: `__main__.py`

```python
# ai_platform_engineering/multi_agents/__main__.py
```

Startup flow:

```
$ python -m ai_platform_engineering.multi_agents platform_engineer
         │
         ▼
┌────────────────────────────────────────┐
│  __main__.py                           │
│  └── platform_engineer()               │
│      ├── Load environment variables    │
│      ├── Initialize logging            │
│      └── Start A2A server             │
└────────────────────────────────────────┘
```

### 2.2.2 Single-Node Entry Point

In single-node mode, Supervisor and all sub-agents initialize in the same process:

```python
# deep_agent.py - ensure_initialized()
async def ensure_initialized(self) -> None:
    if self._initialized:
        return

    # 1. Load MCP tools (all sub-agent tools)
    self._mcp_tools = await self._load_mcp_tools()

    # 2. Connect to RAG server (if enabled)
    if self._rag_enabled:
        await self._connect_rag_server()

    # 3. Build LangGraph
    await self._build_graph_async()

    self._initialized = True
```

### 2.2.3 Multi-Node Entry Point

In multi-node mode, Supervisor discovers and connects to remote agents via A2A:

```python
# deep_agent.py - _create_subagent_definitions()
def _create_subagent_definitions(self) -> List[dict]:
    definitions = []

    for agent_name in self._enabled_agents:
        if self._is_remote_agent(agent_name):
            # Remote A2A Agent
            definitions.append({
                "agent_name": agent_name,
                "mode": "remote",
                "agent_card_url": f"http://{agent_name}:8000/.well-known/agent-card.json"
            })
        else:
            # Local MCP Agent
            definitions.append({
                "agent_name": agent_name,
                "mode": "local"
            })

    return definitions
```

## 2.3 A2A Server Startup

### 2.3.1 Starlette Application Entry

```python
# multi_agents/platform_engineer/protocol_bindings/a2a/main.py

from starlette.applications import Starlette
from starlette.routing import Route, Mount
from starlette.middleware import Middleware
from starlette.middleware.cors import CORSMiddleware

app = Starlette(
    routes=[
        Route("/.well-known/agent-card.json", agent_card),
        Route("/tasks/send", tasks_send),
        Route("/tasks/send-streaming", tasks_send_streaming),
        Mount("/mcp", routes=...),  # MCP proxy
    ],
    middleware=[
        Middleware(CORSMiddleware, allow_origins=["*"]),
    ],
)
```

### 2.3.2 Uvicorn Startup

```bash
# Start via __main__.py
uvicorn ai_platform_engineering.multi_agents.platform_engineer.protocol_bindings.a2a.main:app \
    --host 0.0.0.0 \
    --port 8000 \
    --workers 1
```

## 2.4 Docker Compose Configuration

### 2.4.1 Development Environment

```yaml
# docker-compose.dev.yaml
services:
  caipe-supervisor:
    build: .
    profiles: ["caipe-supervisor"]
    environment:
      - DISTRIBUTED_AGENTS=${DISTRIBUTED_AGENTS:-}
      - MCP_GITHUB_MODE=${MCP_GITHUB_MODE:-stdio}
      - RAG_SERVER_URL=http://rag-server:9446
    depends_on:
      - caipe-mongodb

  agent-github:
    build: .
    profiles: ["agent-github"]
    environment:
      - A2A_MODE=server
      - MCP_MODE=stdio

  caipe-ui:
    build: ./ui
    profiles: ["caipe-ui"]
    ports:
      - "3001:3000"
```

## 2.5 Environment Variables Reference

| Variable | Default | Description |
|----------|---------|-------------|
| `DISTRIBUTED_AGENTS` | empty | empty=single-node, `all`=fully distributed, `argocd,github`=hybrid |
| `MCP_<AGENT>_MODE` | `stdio` | `stdio` or `http` |
| `MCP_<AGENT>_URL` | local | MCP server address in HTTP mode |
| `RAG_SERVER_URL` | - | RAG server address |
| `ENABLE_RAG` | `false` | Enable RAG knowledge base |
| `A2A_MODE` | `server` | A2A server mode |

## 2.6 Request Flow

### 2.6.1 Single-Node Request Flow

```
User → UI → Supervisor (in-process)
             │
             ├─► MCP Tools (GitHub, ArgoCD, etc.)
             │       │
             │       ▼
             │   External APIs
             │
             └─► RAG Server (local)
                     │
                     ▼
                 Vector DB / Neo4j
```

### 2.6.2 Multi-Node Request Flow

```
User → UI → A2A Server (Supervisor)
              │
              ├─► RAG Server (HTTP)
              │       │
              │       ▼
              │   Vector DB / Neo4j
              │
              └─► A2A Client → Remote Agent (GitHub)
                      │           │
                      │           ▼
                      │       MCP Server (Go)
                      │           │
                      │           ▼
                      │       GitHub API
                      │
                      └─► A2A Client → Remote Agent (ArgoCD)
                              │           │
                              ▼           ▼
                          ...         MCP Server → ArgoCD API
```

## 2.7 Source Code Anchors

| File | Line | Purpose |
|------|------|---------|
| `multi_agents/__main__.py` | - | CLI entry point |
| `multi_agents/platform_engineer/deep_agent.py` | 1773 | Deep Agent main class |
| `multi_agents/platform_engineer/protocol_bindings/a2a/main.py` | ~800 | A2A Starlette server |

## 2.8 Summary

- CAIPE supports **single-node** and **multi-node** deployment modes
- Single-node uses MCP stdio for all tool calls, suitable for development
- Multi-node uses A2A protocol to orchestrate remote agents, suitable for production
- Main entry point: `python -m ai_platform_engineering.multi_agents platform_engineer`
- A2A server listens on `/tasks/send-streaming` endpoint for streaming requests
