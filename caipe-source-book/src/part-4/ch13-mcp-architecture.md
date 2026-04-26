# 第 13 章：MCP 架构解析

## 13.1 MCP 概述

MCP (Model Context Protocol) 是 Anthropic 提出的标准化协议，用于连接 AI 模型与外部工具。CAIPE 使用 Go 实现 MCP 服务器。

## 13.2 架构概览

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

## 13.3 MCP 服务器实现

### 13.3.1 Go 模块结构

```
mcp_github/
├── cmd/server/main.go      # 入口
├── tools/
│   ├── create_issue.go
│   ├── list_repos.go
│   ├── create_pull_request.go
│   └── ...
├── go.mod
└── go.sum
```

### 13.3.2 主入口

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

### 13.3.3 服务器定义

```go
// server/server.go
package server

import (
    "github.com/cnoe-io/mcp-github/tools"
    "github.com/modelcontextprotocol/go-server/mcp"
)

func Run() {
    s := mcp.NewServer("github-mcp", "1.0.0")

    // 注册工具
    s.RegisterHandler("github/create_issue", tools.CreateIssueHandler)
    s.RegisterHandler("github/list_repos", tools.ListReposHandler)

    // 启动
    s.Serve()
}
```

## 13.4 工具定义

### 13.4.1 工具结构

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

    // 调用 GitHub API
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

## 13.5 可用的 MCP 服务器

CAIPE 提供了以下 MCP 服务器：

| 服务器 | 路径 | 外部依赖 |
|--------|------|----------|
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

## 13.6 MCP 工具列表

每个 MCP 服务器提供一组工具：

### 13.6.1 GitHub 工具

| 工具 | 描述 |
|------|------|
| `create_issue` | 创建 Issue |
| `list_repos` | 列出仓库 |
| `create_pull_request` | 创建 PR |
| `get_pull_request` | 获取 PR 详情 |
| `merge_pull_request` | 合并 PR |
| `add_collaborator` | 添加协作者 |

### 13.6.2 ArgoCD 工具

| 工具 | 描述 |
|------|------|
| `sync_app` | 同步应用 |
| `get_app_status` | 获取应用状态 |
| `get_app_history` | 获取部署历史 |
| `create_app` | 创建应用 |
| `delete_app` | 删除应用 |

## 13.7 符号链接结构

```bash
# mcp/ 目录使用符号链接指向各 Agent 的 MCP 实现
ai_platform_engineering/mcp/
├── mcp_github      -> ../agents/github/mcp/mcp_github
├── mcp_argocd      -> ../agents/argocd/mcp/mcp_argocd
├── mcp_jira        -> ../agents/jira/mcp/mcp_jira
└── ...
```

## 13.8 源码锚点

| 文件 | 用途 |
|------|------|
| `mcp/*/` | Go MCP 服务器实现 |
| `agents/*/mcp/` | 各 Agent 的 MCP 实现 |

## 13.9 本章小结

- MCP 服务器使用 Go 实现，提供高性能的工具调用
- 每个工具对应一个 Handler 函数
- 工具通过 STDIO 或 HTTP 与 Python 主机通信
- CAIPE 为多个平台提供了预实现的 MCP 服务器
- 符号链接结构保持代码组织清晰
