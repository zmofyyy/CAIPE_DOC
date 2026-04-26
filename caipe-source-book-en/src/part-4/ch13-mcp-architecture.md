# Chapter 13: MCP Architecture

## 13.1 MCP Overview

MCP (Model Context Protocol) is a standardization protocol proposed by Anthropic for connecting AI models to external tools. CAIPE uses Go to implement MCP servers.

## 13.2 Architecture Overview

```
┌─────────────────────┐     STDIO/HTTP     ┌─────────────────────┐
│   Python Host       │ ◄────────────────► │   MCP Server (Go)    │
│  (BaseLangGraph     │                    │                     │
│   Agent)            │                    │   tools/            │
│                     │                    │   └── github/       │
│  langchain-mcp      │                    │       create_issue.go│
│  -adapters          │                    │   main.go           │
└─────────────────────┘                    └─────────────────────┘
                                                    │
                                                    ▼
                                            ┌─────────────────────┐
                                            │   External API       │
                                            │   (GitHub, ArgoCD)   │
                                            └─────────────────────┘
```

## 13.3 MCP Server Implementation

### 13.3.1 Go Module Structure

```
mcp_github/
├── cmd/server/main.go      # Entry point
├── tools/
│   ├── create_issue.go
│   ├── list_repos.go
│   ├── create_pull_request.go
│   └── ...
├── go.mod
└── go.sum
```

### 13.3.2 Main Entry

```go
// cmd/server/main.go
package main

import (
    "github.com/cnoe-io/mcp-github/server"
)

func main() {
    server.Run()
}
```

### 13.3.3 Server Definition

```go
// server/server.go
package server

import (
    "github.com/cnoe-io/mcp-github/tools"
    "github.com/modelcontextprotocol/go-server/mcp"
)

func Run() {
    s := mcp.NewServer("github-mcp", "1.0.0")

    // Register tools
    s.RegisterHandler("github/create_issue", tools.CreateIssueHandler)
    s.RegisterHandler("github/list_repos", tools.ListReposHandler)

    // Start
    s.Serve()
}
```

## 13.4 Tool Definition

### 13.4.1 Tool Structure

```go
// tools/create_issue.go
package tools

import (
    "github.com/modelcontextprotocol/go-server/sdk/mcp/types"
)

type CreateIssueInput struct {
    Owner       string `json:"owner"`
    Repo        string `json:"repo"`
    Title       string `json:"title"`
    Body        string `json:"body,omitempty"`
    Assignees   []string `json:"assignees,omitempty"`
    Labels      []string `json:"labels,omitempty"`
}

func CreateIssueHandler(req *types.CallToolRequest) (*types.CallToolResult, error) {
    var input CreateIssueInput
    if err := json.Unmarshal(req.Params.Input, &input); err != nil {
        return nil, err
    }

    // Call GitHub API
    issue, err := githubClient.CreateIssue(input)
    if err != nil {
        return &types.CallToolResult{
            IsError: true,
            Content: []types.Content{{
                Type: "text",
                Text: err.Error(),
            }},
        }, nil
    }

    return &types.CallToolResult{
        Content: []types.Content{{
            Type: "text",
            Text: fmt.Sprintf("Created issue #%d: %s", issue.Number, issue.Title),
        }},
    }, nil
}
```

## 13.5 Available MCP Servers

CAIPE provides the following MCP servers:

| Server | Path | External Dependency |
|--------|------|---------------------|
| `mcp_github` | Go + gh CLI | GitHub API |
| `mcp_argocd` | Go + argocd CLI | ArgoCD API |
| `mcp_jira` | Go + Jira API | Jira REST API |
| `mcp_slack` | Go + Slack API | Slack Web API |
| `mcp_pagerduty` | Go + PagerDuty API | PagerDuty REST API |
| `mcp_backstage` | Go + Backstage API | Backstage API |
| `mcp_confluence` | Go + Confluence API | Confluence REST API |
| `mcp_splunk` | Go + Splunk API | Splunk API |
| `mcp_webex` | Go + Webex API | Webex API |
| `mcp_komodor` | Go + Komodor API | Komodor API |

## 13.6 MCP Tool List

Each MCP server provides a set of tools:

### 13.6.1 GitHub Tools

| Tool | Description |
|------|-------------|
| `create_issue` | Create Issue |
| `list_repos` | List repositories |
| `create_pull_request` | Create PR |
| `get_pull_request` | Get PR details |
| `merge_pull_request` | Merge PR |
| `add_collaborator` | Add collaborator |

### 13.6.2 ArgoCD Tools

| Tool | Description |
|------|-------------|
| `sync_app` | Sync application |
| `get_app_status` | Get application status |
| `get_app_history` | Get deployment history |
| `create_app` | Create application |
| `delete_app` | Delete application |

## 13.7 Symlink Structure

```bash
# mcp/ directory uses symlinks to each agent's MCP implementation
ai_platform_engineering/mcp/
├── mcp_github      -> ../agents/github/mcp/mcp_github
├── mcp_argocd      -> ../agents/argocd/mcp/mcp_argocd
├── mcp_jira        -> ../agents/jira/mcp/mcp_jira
└── ...
```

## 13.8 Source Code Anchors

| File | Purpose |
|------|---------|
| `mcp/*/` | Go MCP server implementation |
| `agents/*/mcp/` | Each agent's MCP implementation |

## 13.9 Chapter Summary

- MCP servers are implemented in Go for high-performance tool invocation
- Each tool corresponds to a Handler function
- Tools communicate with Python host via STDIO or HTTP
- CAIPE provides pre-implemented MCP servers for multiple platforms
- Symlink structure keeps code organization clean
