# 第 19 章：Slack Agent

## 19.1 概述

Slack Agent 负责 Slack 消息和频道管理，实现团队沟通自动化。

## 19.2 能力列表

| 能力 | 描述 | 工具 |
|------|------|------|
| 消息发送 | 向频道或用户发送消息 | `send_message` |
| 频道管理 | 创建、归档频道 | `create_channel`, `archive_channel` |
| 用户管理 | 获取用户信息 | `get_user`, `list_users` |
| 文件分享 | 分享文件到频道 | `share_file` |
| 消息搜索 | 搜索历史消息 | `search_messages` |

## 19.3 MCP 工具

### 19.3.1 工具列表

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
    Channel   string `json:"channel"`    // 频道 ID 或名称
    Text      string `json:"text"`       // 消息文本
    ThreadTS  string `json:"thread_ts,omitempty"`  // 回复线程
    Unfurl    bool   `json:"unfurl,omitempty"`    // 是否展开链接预览
}

func SendMessageHandler(req *types.CallToolRequest) (*types.CallToolResult, error) {
    var input SendMessageInput
    json.Unmarshal(req.Params.Input, &input)

    // 解析频道名称到 ID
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

## 19.4 Agent 实现

### 19.4.1 系统提示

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

## 19.5 通知场景

### 19.5.1 部署通知

```python
# Supervisor 调用 Slack Agent 发送部署通知
message = """
:rocket: *Deployment Started*

*Application:* {app_name}
*Environment:* {env}
*Triggered by:* {user}

:hourglass: Syncing...
"""

# ArgoCD Agent 完成同步后
update = """
:white_check_mark: *Deployment Complete*

*Application:* {app_name}
*Revision:* {revision}
*Status:* Synced

:eyes: Monitor: {argocd_url}
"""
```

### 19.5.2 告警通知

```python
# PagerDuty Agent 处理告警后，调用 Slack Agent 通知
message = """
:rotating_light: *Alert: {alert_title}*

*Severity:* {severity}
*Service:* {service}
*Status:* {status}

{alert_details}

<{alert_url}|View in PagerDuty>
"""
```

## 19.6 配置

### 19.6.1 环境变量

```bash
# Slack API Token
SLACK_BOT_TOKEN=xoxb-xxxxxxxxxxxx
SLACK_TEAM_ID=T0123456789

# MCP 模式
MCP_SLACK_MODE=stdio
```

## 19.7 消息格式化

### 19.7.1 Block Kit

```python
# 使用 Slack Block Kit 格式化消息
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

## 19.8 源码锚点

| 文件 | 用途 |
|------|------|
| `agents/slack/agent_slack/` | Agent 实现 |
| `agents/slack/mcp/mcp_slack/` | MCP 服务器 |

## 19.9 本章小结

- Slack Agent 提供消息和频道管理能力
- MCP 服务器使用 Slack Web API
- 支持 Block Kit 格式化丰富消息
- 常用于部署通知和告警场景
- 配置通过 `SLACK_BOT_TOKEN` 环境变量
