# Chapter 19: Slack Agent

## 19.1 Overview

The Slack Agent is responsible for Slack message and channel management, implementing team communication automation.

## 19.2 Capabilities

| Capability | Description | Tools |
|------------|-------------|-------|
| Message Sending | Send messages to channels or users | `send_message` |
| Channel Management | Create, archive channels | `create_channel`, `archive_channel` |
| User Management | Get user information | `get_user`, `list_users` |
| File Sharing | Share files to channels | `share_file` |
| Message Search | Search historical messages | `search_messages` |

## 19.3 MCP Tools

### 19.3.1 Tools List

```go
// mcp_slack/tools/
tools/
├── send_message.go
├── create_channel.go
├── archive_channel.go
├── get_user.go
├── list_users.go
├── share_file.go
└── ...
```

### 19.3.2 send_message

```go
// tools/send_message.go

type SendMessageInput struct {
    Channel   string `json:"channel"`    # Channel ID or name
    Text      string `json:"text"`       # Message text
    ThreadTS  string `json:"thread_ts,omitempty"`  # Reply thread
    Unfurl    bool   `json:"unfurl,omitempty"`    # Whether to expand link previews
}

func SendMessageHandler(req *types.CallToolRequest) (*types.CallToolResult, error) {
    var input SendMessageInput
    json.Unmarshal(req.Params.Input, &input)

    # Resolve channel name to ID
    channelID, err := resolveChannelID(input.Channel)
    if err != nil {
        return errorResult(err)
    }

    msg, err := slackClient.Chat.PostMessage(&slack.ChatPostMessageArguments{
        Channel: channelID,
        Text:    input.Text,
        ThreadTs: input.ThreadTS,
    })

    if err != nil {
        return errorResult(err)
    }

    return successResult(fmt.Sprintf(
        "Message sent to #%s\nTimestamp: %s",
        input.Channel, msg.Timestamp
    ))
}
```

## 19.4 Agent Implementation

### 19.4.1 System Prompt

```python
SYSTEM_INSTRUCTION = """You are a Slack expert specializing in team communication and collaboration.

## Your Capabilities
- Send messages to channels and users
- Create and manage Slack channels
- Retrieve user information
- Search message history
- Share files and links

## Slack Concepts
- **Channels**: #general, #engineering, #alerts
- **Direct Messages**: 1:1 conversations
- **Threads**: Reply chains for focused discussions
- **TS (Timestamp)**: Unique message identifier

## Guidelines
1. Use appropriate channel for the topic
2. Format messages clearly with markdown
3. Use threads to keep conversations organized
4. Include relevant context in messages

## Examples
- "Send a message to #engineering about the deployment"
- "Create a new channel called 'project-updates'"
- "Get user info for @john.doe"
"""
```

## 19.5 Notification Scenarios

### 19.5.1 Deployment Notification

```python
# Supervisor calls Slack Agent to send deployment notification
message = """
:rocket: *Deployment Started*

*Application:* {app_name}
*Environment:* {env}
*Triggered by:* {user}

:hourglass: Syncing...
"""

# After ArgoCD Agent completes sync
update = """
:white_check_mark: *Deployment Complete*

*Application:* {app_name}
*Revision:* {revision}
*Status:* Synced

:eyes: Monitor: {argocd_url}
"""
```

### 19.5.2 Alert Notification

```python
# After PagerDuty Agent handles alert, calls Slack Agent to notify
message = """
:rotating_light: *Alert: {alert_title}*

*Severity:* {severity}
*Service:* {service}
*Status:* {status}

{alert_details}

<{alert_url}|View in PagerDuty>
"""
```

## 19.6 Configuration

### 19.6.1 Environment Variables

```bash
# Slack API Token
SLACK_BOT_TOKEN=xoxb-xxxxxxxxxxxx
SLACK_TEAM_ID=T0123456789

# MCP mode
MCP_SLACK_MODE=stdio
```

## 19.7 Message Formatting

### 19.7.1 Block Kit

```python
# Use Slack Block Kit to format messages
blocks = [
    {
        "type": "header",
        "text": {"type": "plain_text", "text": "Deployment Update"}
    },
    {
        "type": "section",
        "fields": [
            {"type": "mrkdwn", "text": "*App:*\n{app_name}"},
            {"type": "mrkdwn", "text": "*Status:*\n:green: Synced"}
        ]
    },
    {
        "type": "actions",
        "elements": [
            {"type": "button", "text": {"type": "plain_text"}, "url": "{argocd_url}"}
        ]
    }
]
```

## 19.8 Source Code Anchors

| File | Purpose |
|------|---------|
| `agents/slack/agent_slack/` | Agent implementation |
| `agents/slack/mcp/mcp_slack/` | MCP server |

## 19.9 Chapter Summary

- Slack Agent provides message and channel management capabilities
- MCP server uses Slack Web API
- Supports Block Kit for rich message formatting
- Commonly used for deployment notifications and alert scenarios
- Configuration via `SLACK_BOT_TOKEN` environment variable
