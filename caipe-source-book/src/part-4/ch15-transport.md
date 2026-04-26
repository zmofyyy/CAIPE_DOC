# 第 15 章：Transport 传输模式

## 15.1 概述

MCP 支持两种传输模式：`stdio` 和 `http`。CAIPE 通过环境变量控制使用哪种模式。

## 15.2 模式对比

| 模式 | STDIO | HTTP |
|------|-------|------|
| **用途** | 本地进程 | 远程服务 |
| **延迟** | 低 | 中等 |
| **扩展性** | 单机 | 分布式 |
| **配置** | `MCP_MODE=stdio` | `MCP_MODE=http` |

## 15.3 STDIO 模式

### 15.3.1 工作原理

```
Python Host                    MCP Server (Go)
    │                               │
    │──── JSON-RPC Request ───────►│
    │                               │
    │◄─── JSON-RPC Response ───────│
    │                               │
```

### 15.3.2 配置

```bash
# 环境变量
MCP_GITHUB_MODE=stdio
MCP_ARGOCD_MODE=stdio

# 服务器路径（可选）
GITHUB_MCP_SERVER_PATH=/path/to/mcp_github
```

### 15.3.3 Python 配置

```python
# base_langgraph_agent.py

config = {
    "github": {
        "command": "go",
        "args": ["run", "./mcp/github", "stdio"],
        "transport": "stdio"
    }
}
```

### 15.3.4 Go 服务器 STDIO

```go
// mcp/github/main.go
package main

import (
    "github.com/modelcontextprotocol/go-server/mcp"
)

func main() {
    server := mcp.NewServer("github-mcp", "1.0.0")
    server.RunStdio()  // 使用 STDIO 传输
}
```

## 15.4 HTTP 模式

### 15.4.1 工作原理

```
Python Host                    MCP Server (Go)
    │                               │
    │──── HTTP POST (JSON-RPC) ────►│
    │                               │
    │◄─── HTTP Response ───────────│
    │                               │
```

### 15.4.2 配置

```bash
# 环境变量
MCP_GITHUB_MODE=http
MCP_GITHUB_URL=http://mcp-github:8080/mcp
```

### 15.4.3 Python 配置

```python
config = {
    "github": {
        "url": "http://mcp-github:8080/mcp",
        "headers": {
            "Authorization": "Bearer token"
        }
    }
}
```

### 15.4.4 Go 服务器 HTTP

```go
// mcp/github/main.go
package main

import (
    "github.com/modelcontextprotocol/go-server/mcp"
)

func main() {
    server := mcp.NewServer("github-mcp", "1.0.0")
    server.RunHTTP(":8080")  // 使用 HTTP 传输
}
```

## 15.5 模式选择

### 15.5.1 resolve_mcp_mode

```python
# ai_platform_engineering/utils/mcp_config.py

def resolve_mcp_mode(agent_name: str) -> str:
    """Resolve MCP mode from environment variable."""

    env_key = f"{agent_name.upper()}_MCP_MODE"
    mode = os.getenv(env_key, "stdio")

    if mode not in ("stdio", "http"):
        logger.warning(f"Invalid MCP_MODE {mode} for {agent_name}, defaulting to stdio")
        return "stdio"

    return mode
```

### 15.5.2 部署建议

| 部署 | 推荐模式 | 原因 |
|------|----------|------|
| 开发/单节点 | STDIO | 低延迟，简单 |
| 生产/多节点 | HTTP | 可扩展，隔离 |

## 15.6 SSL/TLS 配置

### 15.6.1 自定义 CA 证书

```bash
# 使用自定义 CA 证书
CUSTOM_CA_BUNDLE=/path/to/ca-bundle.crt

# 或禁用 SSL 验证（仅开发）
SSL_VERIFY=false
```

### 15.6.2 实现

```python
# base_langgraph_agent.py

def _build_httpx_client_factory(self) -> Optional[Callable]:
    ca_bundle = os.getenv("CUSTOM_CA_BUNDLE")

    if ca_bundle:
        ctx = ssl.create_default_context(cafile=ca_bundle)
        return lambda: httpx.AsyncClient(verify=ctx)

    if os.getenv("SSL_VERIFY") == "false":
        return lambda: httpx.AsyncClient(verify=False)

    return None
```

## 15.7 源码锚点

| 文件 | 用途 |
|------|------|
| `utils/mcp_config.py` | MCP 配置解析 |
| `base_langgraph_agent.py` | HTTP 客户端工厂 |
| `agents/*/mcp/*/main.go` | 各 MCP 服务器入口 |

## 15.8 本章小结

- MCP 支持 STDIO 和 HTTP 两种传输模式
- STDIO 适合本地/开发环境
- HTTP 适合分布式/生产环境
- 通过 `MCP_<AGENT>_MODE` 环境变量选择
- 支持自定义 CA 证书和 SSL 配置
