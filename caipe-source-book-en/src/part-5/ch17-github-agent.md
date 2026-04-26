# Chapter 17: GitHub Agent

## 17.1 Overview

The GitHub Agent is responsible for handling all GitHub-related operations, including repository management, PR operations, Issue handling, etc.

## 17.2 Capabilities

| Capability | Description | Tools |
|------------|-------------|-------|
| Repository Management | Create, delete, clone repositories | `create_repo`, `delete_repo` |
| PR Operations | Create, review, merge PRs | `create_pr`, `get_pr`, `merge_pr` |
| Issue Management | Create, update, close Issues | `create_issue`, `update_issue` |
| Collaborator Management | Add, remove collaborators | `add_collaborator`, `remove_collaborator` |
| Organization Management | Manage organization settings | `get_org_info`, `list_teams` |

## 17.3 MCP Tools

### 17.3.1 Tools List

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

## 17.4 Agent Implementation

### 17.4.1 System Prompt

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

## 17.5 Integration with Supervisor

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

### 17.5.2 Invocation Example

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

## 17.6 Configuration

### 17.6.1 Environment Variables

```bash
# GitHub Token
GITHUB_TOKEN=ghp_xxxxxxxxxxxx

# MCP mode
MCP_GITHUB_MODE=stdio  # or http

# MCP server path
GITHUB_MCP_SERVER_PATH=/app/mcp/github
```

## 17.7 Source Code Anchors

| File | Purpose |
|------|---------|
| `agents/github/agent_github/` | Agent implementation |
| `agents/github/mcp/mcp_github/` | MCP server |
| `mcp/mcp_github/tools/` | Go tools implementation |

## 17.8 Chapter Summary

- GitHub Agent provides complete GitHub operation capabilities
- MCP server is implemented in Go + gh CLI
- Tools cover repository, PR, Issue, collaborator management
- Integrated with Supervisor via A2A protocol
- Configuration via environment variables for GitHub Token and MCP mode
