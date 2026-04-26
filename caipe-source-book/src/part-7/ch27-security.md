# 第 27 章：Security 安全

## 27.1 概述

CAIPE 实现多层次的安全机制，包括认证、授权、审计和网络安全。

## 27.2 安全架构

```
┌─────────────────────────────────────────────────────────────┐
│                        Security Layers                       │
├─────────────────────────────────────────────────────────────┤
│  1. Authentication        — 用户身份验证                     │
│  2. Authorization        — 权限控制 (RBAC)                  │
│  3. Agent Approval       — Agent 操作审批                   │
│  4. Input Validation     — 输入验证                         │
│  5. Output Sanitization  — 输出清理                         │
│  6. Audit Logging       — 操作审计                          │
└─────────────────────────────────────────────────────────────┘
```

## 27.3 认证

### 27.3.1 UI 认证

```typescript
// UI 认证流程
1. User → /login → OAuth Provider
2. OAuth Provider → Callback with token
3. Token stored in HttpOnly cookie
4. Subsequent requests include cookie
```

### 27.3.2 Agent 认证

```bash
# A2A Agent 认证
A2A_AUTH_TOKEN=bearer:xxxxx

# MCP 认证
MCP_AUTH_HEADER=Authorization:Bearer xxx
```

## 27.4 授权 (RBAC)

### 27.4.1 角色定义

```yaml
# 预定义角色
roles:
  - name: viewer
    permissions:
      - read:knowledge_base
      - read:agent_status

  - name: operator
    permissions:
      - read:knowledge_base
      - invoke:github
      - invoke:argocd
      - invoke:slack

  - name: admin
    permissions:
      - "*"  # 所有权限
```

### 27.4.2 Policy Middleware

```python
# utils/deepagents_custom/policy_middleware.py

class PolicyMiddleware:
    """Middleware for policy-based authorization."""

    async def check_permission(
        self,
        user: str,
        action: str,
        resource: str
    ) -> bool:
        """Check if user has permission for action."""

        user_role = await self.get_user_role(user)

        for permission in self.role_permissions[user_role]:
            if permission == "*":
                return True
            if permission == f"{action}:{resource}":
                return True

        return False

    async def process(
        self,
        state: AgentState,
        event: Event
    ) -> Optional[Command]:

        # 检查操作权限
        user = state.context.get("user")
        action = event.action
        resource = event.resource

        if not await self.check_permission(user, action, resource):
            return Command(
                goto="access_denied",
                update={"error": "Permission denied"}
            )

        return None
```

## 27.5 Agent 操作审批

### 27.5.1 Human-in-the-Loop

```python
# SelfServiceMiddleware 实现审批流程

class SelfServiceWorkflowMiddleware:
    """Handle self-service workflows with approval."""

    async def process(self, state, event) -> Optional[Command]:
        task = event.task

        if task.requires_approval:
            # 发送审批请求
            await self.send_approval_request(task)

            # 暂停执行，等待审批
            return Command(
                goto="approval_wait",
                update={"task_id": task.id}
            )

        return None

    async def handle_approval_callback(self, approval: Approval):
        """Handle approval callback."""

        if approval.approved:
            # 继续执行
            task = self.get_task(approval.task_id)
            return Command(goto="execute_task", update=task)
        else:
            # 拒绝执行
            return Command(
                goto="end",
                update={"error": f"Task rejected: {approval.reason}"}
            )
```

### 27.5.2 敏感操作

```yaml
# task_config.yaml 定义敏感操作
tasks:
  - name: delete-repo
    requires_approval: true
    approval_roles: [admin]

  - name: deploy-production
    requires_approval: true
    approval_roles: [admin, senior-engineer]
```

## 27.6 输入验证

### 27.6.1 Prompt 注入防御

```python
# 输入清理
def sanitize_input(text: str) -> str:
    """Remove potentially malicious content."""

    # 移除注入模式
    patterns = [
        r'\[INST\]',  # Llama 注入
        r'<\s*script',  # XSS
        r'\n---\n',  # Markdown 分隔符
    ]

    for pattern in patterns:
        text = re.sub(pattern, '', text, flags=re.IGNORECASE)

    return text.strip()

# Tool 参数验证
def validate_tool_input(tool_name: str, params: dict) -> bool:
    """Validate tool input parameters."""

    # 检查路径遍历
    if 'path' in params:
        if '../' in params['path']:
            return False

    # 检查命令注入
    if 'command' in params:
        if any(char in params['command'] for char in [';', '|', '&', '$']):
            return False

    return True
```

## 27.7 输出清理

### 27.7.1 Token 清理

```python
# 移除敏感信息
def sanitize_output(text: str) -> str:
    """Remove sensitive data from output."""

    patterns = [
        (r'ghp_[a-zA-Z0-9]{36}', '[GITHUB_TOKEN]'),
        (r'xoxb-[a-zA-Z0-9-]{20,}', '[SLACK_TOKEN]'),
        (r'Bearer [a-zA-Z0-9._-]+', 'Bearer [REDACTED]'),
        (r'password["\s:=]+[^\s]+', 'password=[REDACTED]'),
    ]

    for pattern, replacement in patterns:
        text = re.sub(pattern, replacement, text)

    return text
```

## 27.8 审计日志

### 27.8.1 日志结构

```json
{
  "timestamp": "2025-01-15T10:30:00Z",
  "event_type": "agent_invocation",
  "user": "user@example.com",
  "agent": "github",
  "action": "create_issue",
  "parameters": {
    "owner": "cnoe-io",
    "repo": "ai-platform-engineering",
    "title": "Bug report"
  },
  "result": "success",
  "duration_ms": 1234
}
```

### 27.8.2 日志存储

```python
# 审计日志配置
audit_config = {
    "backend": "mongodb",
    "collection": "audit_logs",
    "retention_days": 90,
    "indexed_fields": ["timestamp", "user", "event_type"]
}
```

## 27.9 网络安全

### 27.9.1 TLS 配置

```yaml
# Ingress 配置
ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  hosts:
    - host: caipe.example.com
      paths:
        - path: /
  tls:
    - secretName: caipe-tls
      hosts:
        - caipe.example.com
```

### 27.9.2 网络策略

```yaml
# NetworkPolicy
networkPolicy:
  enabled: true
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: caipe-supervisor
      ports:
        - port: 8000
```

## 27.10 源码锚点

| 文件 | 用途 |
|------|------|
| `utils/deepagents_custom/policy_middleware.py` | 策略中间件 |
| `utils/deepagents_custom/self_service_middleware.py` | 审批流程 |
| `policy.lp` | 逻辑编程策略 |

## 27.11 本章小结

- 多层安全：认证、授权、审批、审计
- RBAC 控制用户和 Agent 权限
- 敏感操作需要 Human-in-the-Loop 审批
- 输入/输出验证防止注入攻击
- 审计日志记录所有操作
