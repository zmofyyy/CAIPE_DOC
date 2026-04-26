# 第 17 章：GitHub Agent

## 17.1 概述

GitHub Agent 负责处理所有 GitHub 相关的操作，包括仓库管理、PR 操作、Issue 处理等。

## 17.2 能力列表

| 能力 | 描述 | 工具 |
|------|------|------|
| 仓库管理 | 创建、删除、克隆仓库 | `create_repo`, `delete_repo` |
| PR 操作 | 创建、审查、合并 PR | `create_pr`, `get_pr`, `merge_pr` |
| Issue 管理 | 创建、更新、关闭 Issue | `create_issue`, `update_issue` |
| 协作者管理 | 添加、移除协作者 | `add_collaborator`, `remove_collaborator` |
| 组织管理 | 管理组织设置 | `get_org_info`, `list_teams` |

## 17.3 MCP 工具

### 17.3.1 工具列表

```go
// mcp_github/tools/
tools/
├── create_issue.go
├── list_repos.go
├── create_pull_request.go
├── get_pull_request.go
├── merge_pull_request.go
├── add_collaborator.go
├── create_repo.go
├── get_repo.go
└── ...
```

### 17.3.2 create_issue

```go
// tools/create_issue.go
package tools

type CreateIssueInput struct {
    Owner     string   `json:"owner"`
    Repo      string   `json:"repo"`
    Title     string   `json:"title"`
    Body      string   `json:"body,omitempty"`
    Assignees []string `json:"assignees,omitempty"`
    Labels    []string `json:"labels,omitempty"`
}

func CreateIssueHandler(req *types.CallToolRequest) (*types.CallToolResult, error) {
    var input CreateIssueInput
    json.Unmarshal(req.Params.Input, &input)

    issue, err := githubClient.Issues.Create(input.Owner, input.Repo, &github.IssueRequest{
        Title: input.Title,
        Body:  input.Body,
    })

    if err != nil {
        return errorResult(err)
    }

    return successResult(fmt.Sprintf(
        "Created issue #%d: %s\n%s",
        issue.Number, issue.Title, *issue.HTMLURL
    ))
}
```

## 17.4 Agent 实现

### 17.4.1 系统提示

```python
# agents/github/agent_github/system_instruction.py

SYSTEM_INSTRUCTION = """You are a GitHub expert specializing in repository management, pull requests, and issues.

## Your Capabilities
- Create and manage repositories on GitHub
- Work with pull requests: create, review, merge, close
- Manage issues: create, update, close, add labels/assignees
- Manage repository collaborators and teams
- Handle branch operations

## Guidelines
1. Always verify the owner/repository format (owner/repo)
2. Confirm destructive actions (delete, merge) before proceeding
3. Provide clear, actionable feedback
4. Include relevant URLs in responses

## Examples
- "Create an issue in the CNOE repository about documentation updates"
- "Show me all open pull requests in the main branch"
- "Add 'bug' label to issue #123"
"""
```

## 17.5 集成到 Supervisor

### 17.5.1 Agent Card

```json
{
  "name": "github",
  "description": "GitHub Agent for repository management, PRs, and issues",
  "version": "1.0.0",
  "capabilities": {
    "streaming": true
  },
  "skills": [
    {
      "id": "github-create-issue",
      "name": "Create GitHub Issue",
      "description": "Create a new GitHub issue",
      "examples": [
        "Create an issue titled 'Bug: Login fails'",
        "Create an issue in the cncf repo"
      ]
    }
  ]
}
```

### 17.5.2 调用示例

```
User: Create an issue in cnoe-io/ai-platform-engineering about the login bug

Supervisor LLM: This requires GitHub Agent

→ invoke tool: github
  prompt: "Create an issue in cnoe-io/ai-platform-engineering with title 'Bug: Login fails' and body 'User cannot login with SSO'"

→ GitHub Agent
  → MCP tool: github_create_issue
  → GitHub API
  → Created issue #456

→ Response: "Created issue #456: Bug: Login fails\nhttps://github.com/cnoe-io/ai-platform-engineering/issues/456"
```

## 17.6 配置

### 17.6.1 环境变量

```bash
# GitHub Token
GITHUB_TOKEN=ghp_xxxxxxxxxxxx

# MCP 模式
MCP_GITHUB_MODE=stdio  # 或 http

# MCP 服务器路径
GITHUB_MCP_SERVER_PATH=/app/mcp/github
```

## 17.7 源码锚点

| 文件 | 用途 |
|------|------|
| `agents/github/agent_github/` | Agent 实现 |
| `agents/github/mcp/mcp_github/` | MCP 服务器 |
| `mcp/mcp_github/tools/` | Go 工具实现 |

## 17.8 本章小结

- GitHub Agent 提供完整的 GitHub 操作能力
- MCP 服务器使用 Go + gh CLI 实现
- 工具覆盖仓库、PR、Issue、协作者管理
- 通过 A2A 协议与 Supervisor 集成
- 环境变量配置 GitHub Token 和 MCP 模式
