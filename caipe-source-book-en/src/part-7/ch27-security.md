# Chapter 27: Security

## 27.1 Overview

CAIPE implements multi-layered security mechanisms including authentication, authorization, audit, and network security.

## 27.2 Security Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Security Layers                       │
├─────────────────────────────────────────────────────────────┤
│  1. Authentication        — User identity verification       │
│  2. Authorization        — Permission control (RBAC)        │
│  3. Agent Approval       — Agent operation approval         │
│  4. Input Validation     — Input validation                 │
│  5. Output Sanitization — Output sanitization             │
│  6. Audit Logging       — Operation audit                  │
└─────────────────────────────────────────────────────────────┘
```

## 27.3 Authentication

### 27.3.1 UI Authentication

```typescript
// UI authentication flow
1. User → /login → OAuth Provider
2. OAuth Provider → Callback with token
3. Token stored in HttpOnly cookie
4. Subsequent requests include cookie
```

### 27.3.2 Agent Authentication

```bash
# A2A Agent authentication
A2A_AUTH_TOKEN=bearer:xxxxx

# MCP authentication
MCP_AUTH_HEADER=Authorization:Bearer xxx
```

## 27.4 Authorization (RBAC)

### 27.4.1 Role Definition

```yaml
# Predefined roles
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
      - "*"  # All permissions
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

        # Check operation permissions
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

## 27.5 Agent Operation Approval

### 27.5.1 Human-in-the-Loop

```python
# SelfServiceMiddleware implements approval flow

class SelfServiceWorkflowMiddleware:
    """Handle self-service workflows with approval."""

    async def process(self, state, event) -> Optional[Command]:
        task = event.task

        if task.requires_approval:
            # Send approval request
            await self.send_approval_request(task)

            # Pause execution, wait for approval
            return Command(
                goto="approval_wait",
                update={"task_id": task.id}
            )

        return None

    async def handle_approval_callback(self, approval: Approval):
        """Handle approval callback."""

        if approval.approved:
            # Continue execution
            task = self.get_task(approval.task_id)
            return Command(goto="execute_task", update=task)
        else:
            # Reject execution
            return Command(
                goto="end",
                update={"error": f"Task rejected: {approval.reason}"}
            )
```

### 27.5.2 Sensitive Operations

```yaml
# task_config.yaml defines sensitive operations
tasks:
  - name: delete-repo
    requires_approval: true
    approval_roles: [admin]

  - name: deploy-production
    requires_approval: true
    approval_roles: [admin, senior-engineer]
```

## 27.6 Input Validation

### 27.6.1 Prompt Injection Defense

```python
# Input sanitization
def sanitize_input(text: str) -> str:
    """Remove potentially malicious content."""

    # Remove injection patterns
    patterns = [
        r'\[INST\]',  # Llama injection
        r'<\s*script',  # XSS
        r'\n---\n',  # Markdown separator
    ]

    for pattern in patterns:
        text = re.sub(pattern, '', text, flags=re.IGNORECASE)

    return text.strip()

# Tool parameter validation
def validate_tool_input(tool_name: str, params: dict) -> bool:
    """Validate tool input parameters."""

    # Check path traversal
    if 'path' in params:
        if '../' in params['path']:
            return False

    # Check command injection
    if 'command' in params:
        if any(char in params['command'] for char in [';', '|', '&', '$']):
            return False

    return True
```

## 27.7 Output Sanitization

### 27.7.1 Token Sanitization

```python
# Remove sensitive information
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

## 27.8 Audit Logging

### 27.8.1 Log Structure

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

### 27.8.2 Log Storage

```python
# Audit log configuration
audit_config = {
    "backend": "mongodb",
    "collection": "audit_logs",
    "retention_days": 90,
    "indexed_fields": ["timestamp", "user", "event_type"]
}
```

## 27.9 Network Security

### 27.9.1 TLS Configuration

```yaml
# Ingress configuration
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

### 27.9.2 Network Policies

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

## 27.10 Source Code Anchors

| File | Purpose |
|------|---------|
| `utils/deepagents_custom/policy_middleware.py` | Policy middleware |
| `utils/deepagents_custom/self_service_middleware.py` | Approval flow |
| `policy.lp` | Logic programming policy |

## 27.11 Chapter Summary

- Multi-layer security: authentication, authorization, approval, audit
- RBAC controls user and Agent permissions
- Sensitive operations require Human-in-the-Loop approval
- Input/output validation prevents injection attacks
- Audit logs record all operations
