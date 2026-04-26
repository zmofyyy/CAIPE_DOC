# 第 18 章：ArgoCD Agent

## 18.1 概述

ArgoCD Agent 负责 ArgoCD 应用的生命周期管理，包括应用同步、状态查询、健康检查等 GitOps 操作。

## 18.2 能力列表

| 能力 | 描述 | 工具 |
|------|------|------|
| 应用同步 | 同步应用到指定版本 | `sync_app` |
| 状态查询 | 获取应用当前状态 | `get_app_status` |
| 部署历史 | 查看历史部署记录 | `get_app_history` |
| 应用创建 | 创建新的 ArgoCD 应用 | `create_app` |
| 应用删除 | 删除 ArgoCD 应用 | `delete_app` |
| 资源管理 | 管理应用内的 Kubernetes 资源 | `get_app_resources` |

## 18.3 MCP 工具

### 18.3.1 工具列表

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
    Revision   string `json:"revision,omitempty"`  // 可选：指定版本
    Prune      bool   `json:"prune,omitempty"`      // 是否删除过期资源
    DryRun     bool   `json:"dry_run,omitempty"`    // 试运行
    Background bool   `json:"background,omitempty"`  // 后台同步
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
    Status     string `json:"status"`      // Synced, OutOfSync, Healthy, Degraded
    Health     string `json:"health"`      // Healthy, Degraded, Missing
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

## 18.4 Agent 实现

### 18.4.1 系统提示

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

## 18.5 集成到 Supervisor

### 18.5.1 调用流程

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

## 18.6 配置

### 18.6.1 环境变量

```bash
# ArgoCD 配置
ARGOCD_SERVER=https://argocd.example.com
ARGOCD_AUTH_TOKEN=bearer:xxxxx
ARGOCD_NAMESPACE=argocd

# MCP 模式
MCP_ARGOCD_MODE=stdio
```

## 18.7 健康状态判断

### 18.7.1 状态矩阵

| Status | Health | 含义 |
|---------|--------|------|
| Synced | Healthy | 理想状态 |
| Synced | Degraded | 部分资源不健康 |
| OutOfSync | Healthy | 需要同步 |
| OutOfSync | Degraded | 需要同步且资源不健康 |
| - | Missing | 应用未找到 |

## 18.8 源码锚点

| 文件 | 用途 |
|------|------|
| `agents/argocd/agent_argocd/` | Agent 实现 |
| `agents/argocd/mcp/mcp_argocd/` | MCP 服务器 |

## 18.9 本章小结

- ArgoCD Agent 提供 GitOps 自动化能力
- 支持同步、状态查询、历史查看等操作
- MCP 服务器通过 argocd CLI/API 与 ArgoCD 交互
- 状态和健康检查帮助诊断部署问题
- 配置简单，通过环境变量设置 ArgoCD 连接
