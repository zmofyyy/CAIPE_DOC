# 第 2 章：运行形态与入口点

## 2.1 两种部署模式

CAIPE 支持两种完全不同的部署架构，通过 `DISTRIBUTED_AGENTS` 环境变量控制：

### 2.1.1 Single-Node 模式（单节点）

所有 Agent 运行在单一进程内，通过 MCP stdio 传输通信：

```bash
# 运行单节点模式
docker compose -f docker-compose.single-node.yaml --profile caipe-ui up

# 开发模式
docker compose -f docker-compose.dev.yaml \
  --profile caipe-supervisor \
  --profile caipe-mongodb \
  --profile caipe-ui up --build
```

**特点**：
- 简单，易于开发和测试
- 所有工具通过本地 MCP 调用
- 无网络开销，延迟最低
- 难以独立扩展特定 Agent

### 2.1.2 Multi-Node 模式（多节点）

Supervisor 通过 A2A 协议编排多个远程 Agent：

```bash
# 运行多节点模式（默认）
docker compose --profile caipe-ui up

# 开发模式（所有 Agent 分布式）
DISTRIBUTED_AGENTS=all docker compose -f docker-compose.dev.yaml \
  --profile caipe-supervisor \
  --profile caipe-mongodb \
  --profile caipe-ui up --build

# 混合模式（仅特定 Agent 分布式）
DISTRIBUTED_AGENTS=argocd,github docker compose -f docker-compose.dev.yaml \
  --profile caipe-supervisor \
  --profile caipe-mongodb \
  --profile caipe-ui up --build
```

**特点**：
- 每个 Agent 可独立部署和扩展
- 支持不同版本的 Agent共存
- 网络通信开销
- 适合生产环境

## 2.2 入口点分析

### 2.2.1 主入口：`__main__.py`

```python
# ai_platform_engineering/multi_agents/__main__.py
```

启动流程：

```
$ python -m ai_platform_engineering.multi_agents platform_engineer
         │
         ▼
┌────────────────────────────────────────┐
│  __main__.py                           │
│  └── platform_engineer()               │
│      ├── 加载环境变量                   │
│      ├── 初始化日志                    │
│      └── 启动 A2A 服务器               │
└────────────────────────────────────────┘
```

### 2.2.2 单节点模式入口

单节点模式下，Supervisor 和所有子 Agent 在同一进程内初始化：

```python
# deep_agent.py - ensure_initialized()
async def ensure_initialized(self) -> None:
    if self._initialized:
        return

    # 1. 加载 MCP 工具（所有子 Agent 的工具）
    self._mcp_tools = await self._load_mcp_tools()

    # 2. 连接 RAG 服务器（如果启用）
    if self._rag_enabled:
        await self._connect_rag_server()

    # 3. 构建 LangGraph
    await self._build_graph_async()

    self._initialized = True
```

### 2.2.3 多节点模式入口

多节点模式下，Supervisor 通过 A2A 发现和连接远程 Agent：

```python
# deep_agent.py - _create_subagent_definitions()
def _create_subagent_definitions(self) -> List[dict]:
    definitions = []

    for agent_name in self._enabled_agents:
        if self._is_remote_agent(agent_name):
            # 远程 A2A Agent
            definitions.append({
                "agent_name": agent_name,
                "mode": "remote",
                "agent_card_url": f"http://{agent_name}:8000/.well-known/agent-card.json"
            })
        else:
            # 本地 MCP Agent
            definitions.append({
                "agent_name": agent_name,
                "mode": "local"
            })

    return definitions
```

## 2.3 A2A Server 启动

### 2.3.1 Starlette 应用入口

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
        Mount("/mcp", routes=...),  # MCP 代理
    ],
    middleware=[
        Middleware(CORSMiddleware, allow_origins=["*"]),
    ],
)
```

### 2.3.2 Uvicorn 启动

```bash
# 通过 __main__.py 启动
uvicorn ai_platform_engineering.multi_agents.platform_engineer.protocol_bindings.a2a.main:app \
    --host 0.0.0.0 \
    --port 8000 \
    --workers 1
```

## 2.4 Docker Compose 配置

### 2.4.1 开发环境配置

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

### 2.4.2 单节点配置

```yaml
# docker-compose.single-node.yaml
services:
  caipe-single-node:
    build: .
    profiles: ["caipe-single-node"]
    environment:
      - DISTRIBUTED_AGENTS=
      - ENABLE_RAG=true
      - MCP_GITHUB_MODE=stdio
```

## 2.5 环境变量参考

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `DISTRIBUTED_AGENTS` | 空 | 空=单节点, `all`=全分布式, `argocd,github`=混合 |
| `MCP_<AGENT>_MODE` | `stdio` | `stdio` 或 `http` |
| `MCP_<AGENT>_URL` | 本地 | HTTP 模式下的 MCP 服务器地址 |
| `RAG_SERVER_URL` | - | RAG 服务器地址 |
| `ENABLE_RAG` | `false` | 启用 RAG 知识库 |
| `A2A_MODE` | `server` | A2A 服务器模式 |

## 2.6 请求流程

### 2.6.1 单节点请求流程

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

### 2.6.2 多节点请求流程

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

## 2.7 源码锚点

| 文件 | 行号 | 用途 |
|------|------|------|
| `multi_agents/__main__.py` | - | CLI 入口点 |
| `multi_agents/platform_engineer/deep_agent.py` | 1773 | Deep Agent 主类 |
| `multi_agents/platform_engineer/protocol_bindings/a2a/main.py` | ~800 | A2A Starlette 服务器 |

## 2.8 本章小结

- CAIPE 支持 **单节点** 和 **多节点** 两种部署模式
- 单节点通过 MCP stdio 调用所有工具，适合开发
- 多节点通过 A2A 协议编排远程 Agent，适合生产
- 主入口通过 `python -m ai_platform_engineering.multi_agents platform_engineer` 启动
- A2A 服务器监听 `/tasks/send-streaming` 端点处理流式请求
