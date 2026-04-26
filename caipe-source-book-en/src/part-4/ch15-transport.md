# Chapter 15: Transport

## 15.1 Overview

MCP supports two transport modes: `stdio` and `http`. CAIPE controls which mode to use via environment variables.

## 15.2 Mode Comparison

| Mode | STDIO | HTTP |
|------|-------|------|
| **Use Case** | Local process | Remote service |
| **Latency** | Low | Medium |
| **Scalability** | Single machine | Distributed |
| **Config** | `MCP_MODE=stdio` | `MCP_MODE=http` |

## 15.3 STDIO Mode

### 15.3.1 How It Works

```
Python Host                    MCP Server (Go)
    │                               │
    │──── JSON-RPC Request ───────►│
    │                               │
    │◄─── JSON-RPC Response ───────│
    │                               │
```

### 15.3.2 Configuration

```bash
# Environment variables
MCP_GITHUB_MODE=stdio
MCP_ARGOCD_MODE=stdio

# Server path (optional)
GITHUB_MCP_SERVER_PATH=/path/to/mcp_github
```

### 15.3.3 Python Configuration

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

### 15.3.4 Go Server STDIO

```go
// mcp/github/main.go
package main

import (
    "github.com/modelcontextprotocol/go-server/mcp"
)

func main() {
    server := mcp.NewServer("github-mcp", "1.0.0")
    server.RunStdio()  # Use STDIO transport
}
```

## 15.4 HTTP Mode

### 15.4.1 How It Works

```
Python Host                    MCP Server (Go)
    │                               │
    │──── HTTP POST (JSON-RPC) ────►│
    │                               │
    │◄─── HTTP Response ───────────│
    │                               │
```

### 15.4.2 Configuration

```bash
# Environment variables
MCP_GITHUB_MODE=http
MCP_GITHUB_URL=http://mcp-github:8080/mcp
```

### 15.4.3 Python Configuration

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

### 15.4.4 Go Server HTTP

```go
// mcp/github/main.go
package main

import (
    "github.com/modelcontextprotocol/go-server/mcp"
)

func main() {
    server := mcp.NewServer("github-mcp", "1.0.0")
    server.RunHTTP(":8080")  # Use HTTP transport
}
```

## 15.5 Mode Selection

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

### 15.5.2 Deployment Recommendations

| Deployment | Recommended Mode | Reason |
|------------|------------------|--------|
| Dev/Single-node | STDIO | Low latency, simple |
| Production/Multi-node | HTTP | Scalable, isolated |

## 15.6 SSL/TLS Configuration

### 15.6.1 Custom CA Certificate

```bash
# Use custom CA certificate
CUSTOM_CA_BUNDLE=/path/to/ca-bundle.crt

# Or disable SSL verification (dev only)
SSL_VERIFY=false
```

### 15.6.2 Implementation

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

## 15.7 Source Code Anchors

| File | Purpose |
|------|---------|
| `utils/mcp_config.py` | MCP configuration parsing |
| `base_langgraph_agent.py` | HTTP client factory |
| `agents/*/mcp/*/main.go` | Each MCP server entry |

## 15.8 Chapter Summary

- MCP supports STDIO and HTTP two transport modes
- STDIO is suitable for local/development environments
- HTTP is suitable for distributed/production environments
- Selected via `MCP_<AGENT>_MODE` environment variable
- Supports custom CA certificates and SSL configuration
