# Chapter 18: ArgoCD Agent

## 18.1 Overview

The ArgoCD Agent is responsible for ArgoCD application lifecycle management, including application sync, status queries, health checks, and other GitOps operations.

## 18.2 Capabilities

| Capability | Description | Tools |
|------------|-------------|-------|
| Application Sync | Sync application to specified version | `sync_app` |
| Status Query | Get current application status | `get_app_status` |
| Deployment History | View historical deployment records | `get_app_history` |
| Application Create | Create new ArgoCD application | `create_app` |
| Application Delete | Delete ArgoCD application | `delete_app` |
| Resource Management | Manage Kubernetes resources within application | `get_app_resources` |

## 18.3 MCP Tools

### 18.3.1 Tools List

```go
// mcp_argocd/tools/
tools/
├── sync_app.go
├── get_app_status.go
├── get_app_history.go
├── create_app.go
├── delete_app.go
├── get_app_resources.go
└── ...
```

### 18.3.2 sync_app

```go
// tools/sync_app.go
package tools

import (
    "github.com/argocd-client/go/pkg/apiclient"
)

type SyncAppInput struct {
    AppName    string `json:"app_name"`
    Revision   string `json:"revision,omitempty"`  # Optional: specify version
    Prune      bool   `json:"prune,omitempty"`      # Whether to delete expired resources
    DryRun     bool   `json:"dry_run,omitempty"`    # Dry run
    Background bool   `json:"background,omitempty"`  # Background sync
}

func SyncAppHandler(req *types.CallToolRequest) (*types.CallToolResult, error) {
    var input SyncAppInput
    json.Unmarshal(req.Params.Input, &input)

    client := apiclient.NewClient(argocdAddr)

    syncOpts := &apiclient.SyncOptions{
        Prune:  input.Prune,
        DryRun: input.DryRun,
    }

    result, err := client.Applications().Sync(
        input.AppName,
        input.Revision,
        syncOpts
    )

    if err != nil {
        return errorResult(err)
    }

    return successResult(fmt.Sprintf(
        "Synced app '%s'%s\nResult: %s",
        input.AppName,
        formatRevision(input.Revision),
        result.Status
    ))
}
```

### 18.3.3 get_app_status

```go
// tools/get_app_status.go

type AppStatus struct {
    Name       string `json:"name"`
    Status     string `json:"status"`      # Synced, OutOfSync, Healthy, Degraded
    Health     string `json:"health"`      # Healthy, Degraded, Missing
    Revision   string `json:"revision"`
    LastSync   string `json:"last_sync"`
    Environment string `json:"environment"`
}

func GetAppStatusHandler(req *types.CallToolRequest) (*types.CallToolResult, error) {
    var input struct {
        AppName string `json:"app_name"`
    }
    json.Unmarshal(req.Params.Input, &input)

    app, err := client.Applications().Get(input.AppName)
    if err != nil {
        return errorResult(err)
    }

    status := AppStatus{
        Name:       app.Name,
        Status:     string(app.Status.Sync.Status),
        Health:     string(app.Status.Health.Status),
        Revision:   app.Status.Sync.Revision,
        LastSync:   app.Status.Sync.LastSyncTime.String(),
    }

    return successJSONResult(status)
}
```

## 18.4 Agent Implementation

### 18.4.1 System Prompt

```python
SYSTEM_INSTRUCTION = """You are an ArgoCD expert specializing in GitOps and application deployment.

## Your Capabilities
- Sync ArgoCD applications to desired state
- Check application status and health
- View deployment history
- Manage application lifecycle (create, delete)
- Troubleshoot deployment issues

## ArgoCD Concepts
- **Synced**: Application is synced to Git state
- **OutOfSync**: Git state differs from cluster state
- **Healthy**: All resources are healthy
- **Degraded**: Some resources are unhealthy

## Guidelines
1. Always verify app name before operations
2. Explain what will happen before syncing
3. Provide clear status reports
4. Suggest remediation for unhealthy apps

## Examples
- "Sync the 'production' ArgoCD application"
- "Check the health status of 'api-service'"
- "Show deployment history for 'frontend'"
"""
```

## 18.5 Integration with Supervisor

### 18.5.1 Invocation Flow

```
User: Sync the production ArgoCD application

Supervisor LLM: This requires ArgoCD Agent

→ invoke tool: argocd
  prompt: "Sync the application named 'production' in the default namespace"

→ ArgoCD Agent
  → MCP tool: argocd_sync_app
  → argocd CLI / API
  → Sync initiated

→ Response: "Synced app 'production'\nRevision: abc123\nStatus: Synced"
```

## 18.6 Configuration

### 18.6.1 Environment Variables

```bash
# ArgoCD configuration
ARGOCD_SERVER=https://argocd.example.com
ARGOCD_AUTH_TOKEN=bearer:xxxxx
ARGOCD_NAMESPACE=argocd

# MCP mode
MCP_ARGOCD_MODE=stdio
```

## 18.7 Health Status Determination

### 18.7.1 Status Matrix

| Status | Health | Meaning |
|---------|--------|---------|
| Synced | Healthy | Ideal state |
| Synced | Degraded | Some resources unhealthy |
| OutOfSync | Healthy | Needs sync |
| OutOfSync | Degraded | Needs sync and resources unhealthy |
| - | Missing | Application not found |

## 18.8 Source Code Anchors

| File | Purpose |
|------|---------|
| `agents/argocd/agent_argocd/` | Agent implementation |
| `agents/argocd/mcp/mcp_argocd/` | MCP server |

## 18.9 Chapter Summary

- ArgoCD Agent provides GitOps automation capabilities
- Supports sync, status query, history viewing and other operations
- MCP server interacts with ArgoCD via argocd CLI/API
- Status and health checks help diagnose deployment issues
- Simple configuration via environment variables for ArgoCD connection
