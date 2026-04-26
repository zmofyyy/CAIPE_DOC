# Chapter 7: Middleware Stack

## 7.1 Middleware Overview

Middleware intercepts and processes events during LangGraph execution, providing:

- Skills routing
- Deterministic task execution
- Policy control
- Self-service workflows
- Error retry

## 7.2 Middleware Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     LangGraph Execution                       │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │ Middleware Chain                                        │ │
│  │  1. SkillsMiddleware         → Progressive skills disclosure │
│  │  2. DeterministicTaskMiddleware → Workflow task orchestration │
│  │  3. PolicyMiddleware         → Access control              │
│  │  4. SelfServiceMiddleware   → Self-service                │
│  │  5. ModelRetryMiddleware    → Error retry                 │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 7.3 SkillsMiddleware

### 7.3.1 Functionality

SkillsMiddleware provides progressive skills disclosure: when user requests are unclear, the system displays available Skills for users to choose from.

### 7.3.2 Configuration

```python
from deepagents.middleware.skills import SkillsMiddleware

SkillsMiddleware(
    skills=get_merged_skills(),       # Merged Skills list
    skills_files=build_skills_files()  # Skills file paths
)
```

### 7.3.3 Skills Structure

```yaml
# skills/incident-investigation/SKILL.md
name: "Incident Investigation"
description: "Investigate and diagnose production incidents"
trigger:
  - "investigate"
  - "incident"
  - "outage"
steps:
  - Collect metrics and logs
  - Identify affected services
  - Determine root cause
```

## 7.4 DeterministicTaskMiddleware

### 7.4.1 Functionality

DeterministicTaskMiddleware executes predefined multi-step workflows, allowing multiple Agents to collaborate on complex tasks.

### 7.4.2 Task Configuration

```python
# Load from task_config.yaml
task_config = yaml.safe_load(open("task_config.yaml"))

# DeterministicTaskMiddleware configuration
DeterministicTaskMiddleware(
    task_config=task_config
)
```

### 7.4.3 Task Definition Example

```yaml
# task_config.yaml
tasks:
  - name: "github-onboarding"
    description: "Complete GitHub onboarding workflow"
    steps:
      - agent: "github"
        action: "create-repo"
        input:
          name: "{user.repo_name}"
          description: "{user.repo_description}"
      - agent: "github"
        action: "add-collaborator"
        input:
          repo: "{user.repo_name}"
          username: "{user.username}"
```

## 7.5 PolicyMiddleware

### 7.5.1 Functionality

PolicyMiddleware checks if operations are allowed before Agent execution.

### 7.5.2 Configuration

```python
PolicyMiddleware(
    policy_path="policy.lp"  # Logic programming policy file
)
```

### 7.5.3 Policy Example

```prolog
% policy.lp
allowed(Agent, Action) :-
    user_role(User, Role),
    role_permission(Role, Action).

user_role(user@example.com, engineer).
role_permission(engineer, github_read).
role_permission(engineer, github_write).
role_permission(admin, delete_repo).
```

## 7.6 SelfServiceMiddleware

### 7.6.1 Functionality

SelfServiceMiddleware handles self-service requests, collecting user input through HITL (Human-in-the-Loop).

### 7.6.2 Workflow

```
1. Agent identifies operation requiring user input
2. Send Form to user
3. User fills out and submits
4. Agent continues execution
```

### 7.6.3 Configuration

```python
SelfServiceWorkflowMiddleware()
```

## 7.7 ModelRetryMiddleware

### 7.7.1 Functionality

Automatically retry when LLM call fails.

### 7.7.2 Configuration

```python
from langchain.agents.middleware.model_retry import ModelRetryMiddleware

ModelRetryMiddleware(max_retries=3)
```

## 7.8 Middleware Toggles

```python
# Environment variable controls
ENABLE_MIDDLEWARE = os.getenv("ENABLE_MIDDLEWARE", "true").lower() == "true"
ENABLE_DETERMINISTIC_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_DETERMINISTIC_MIDDLEWARE", "true").lower() == "true"
ENABLE_SELF_SERVICE_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_SELF_SERVICE_MIDDLEWARE", "true").lower() == "true"
ENABLE_POLICY_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_POLICY_MIDDLEWARE", "true").lower() == "true"
ENABLE_SKILLS_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_SKILLS_MIDDLEWARE", "true").lower() == "true"
ENABLE_FILE_ARG_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_FILE_ARG_MIDDLEWARE", "true").lower() == "true"
```

## 7.9 Middleware Building

```python
def _build_middlewares(self) -> List[Any]:
    middlewares = []

    if ENABLE_SKILLS_MIDDLEWARE:
        middlewares.append(SkillsMiddleware(...))

    if ENABLE_DETERMINISTIC_MIDDLEWARE:
        middlewares.append(DeterministicTaskMiddleware(...))

    if ENABLE_POLICY_MIDDLEWARE:
        middlewares.append(PolicyMiddleware(...))

    if ENABLE_SELF_SERVICE_MIDDLEWARE:
        middlewares.append(SelfServiceWorkflowMiddleware())

    middlewares.append(ModelRetryMiddleware(max_retries=3))

    return middlewares
```

## 7.10 Source Code Anchors

| File | Purpose |
|------|---------|
| `utils/deepagents_custom/middleware.py` | Custom Middleware |
| `utils/deepagents_custom/policy_middleware.py` | Policy Middleware |
| `utils/deepagents_custom/self_service_middleware.py` | Self-Service Middleware |
| `skills_middleware/` | Skills middleware directory |

## 7.11 Chapter Summary

- Middleware provides pluggable functional extensions
- SkillsMiddleware implements progressive skills disclosure
- DeterministicTaskMiddleware supports multi-step workflows
- PolicyMiddleware provides access control
- All Middleware precisely controlled via environment variables