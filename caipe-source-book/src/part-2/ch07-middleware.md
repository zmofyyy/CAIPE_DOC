# 第 7 章：Middleware 中间件栈

## 7.1 Middleware 概述

Middleware（中间件）在 LangGraph 执行过程中拦截和处理事件，提供：

- 技能路由 (Skills)
- 确定性任务执行 (Deterministic Tasks)
- 策略控制 (Policy)
- 自助工作流 (Self-Service Workflows)
- 错误重试 (Model Retry)

## 7.2 Middleware 架构

```
┌─────────────────────────────────────────────────────────────┐
│                     LangGraph Execution                       │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │ Middleware Chain                                        │ │
│  │  1. SkillsMiddleware         → 渐进式技能披露           │ │
│  │  2. DeterministicTaskMiddleware → 工作流任务编排        │ │
│  │  3. PolicyMiddleware         → 访问控制                 │ │
│  │  4. SelfServiceMiddleware    → 自助服务                  │ │
│  │  5. ModelRetryMiddleware     → 错误重试                  │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 7.3 SkillsMiddleware

### 7.3.1 功能

SkillsMiddleware 提供渐进式技能披露：当用户请求不明确时，系统展示可用的 Skills 供用户选择。

### 7.3.2 配置

```python
from deepagents.middleware.skills import SkillsMiddleware

SkillsMiddleware(
    skills=get_merged_skills(),       # 合并的 Skills 列表
    skills_files=build_skills_files()  # Skills 文件路径
)
```

### 7.3.3 Skills 结构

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

### 7.4.1 功能

DeterministicTaskMiddleware 执行预定义的多步骤工作流，允许多个 Agent 协同完成复杂任务。

### 7.4.2 任务配置

```python
# 从 task_config.yaml 加载
task_config = yaml.safe_load(open("task_config.yaml"))

# DeterministicTaskMiddleware 配置
DeterministicTaskMiddleware(
    task_config=task_config
)
```

### 7.4.3 任务定义示例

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

### 7.5.1 功能

PolicyMiddleware 在 Agent 执行前检查操作是否被允许。

### 7.5.2 配置

```python
PolicyMiddleware(
    policy_path="policy.lp"  # 逻辑编程策略文件
)
```

### 7.5.3 策略示例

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

### 7.6.1 功能

SelfServiceMiddleware 处理自助服务请求，通过 HITL（Human-in-the-Loop）收集用户输入。

### 7.6.2 工作流

```
1. Agent 识别需要用户输入的操作
2. 发送 Form 给用户
3. 用户填写并提交
4. Agent 继续执行
```

### 7.6.3 配置

```python
SelfServiceWorkflowMiddleware()
```

## 7.7 ModelRetryMiddleware

### 7.7.1 功能

当 LLM 调用失败时自动重试。

### 7.7.2 配置

```python
from langchain.agents.middleware.model_retry import ModelRetryMiddleware

ModelRetryMiddleware(max_retries=3)
```

## 7.8 Middleware 开关

```python
# 环境变量控制
ENABLE_MIDDLEWARE = os.getenv("ENABLE_MIDDLEWARE", "true").lower() == "true"
ENABLE_DETERMINISTIC_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_DETERMINISTIC_MIDDLEWARE", "true").lower() == "true"
ENABLE_SELF_SERVICE_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_SELF_SERVICE_MIDDLEWARE", "true").lower() == "true"
ENABLE_POLICY_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_POLICY_MIDDLEWARE", "true").lower() == "true"
ENABLE_SKILLS_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_SKILLS_MIDDLEWARE", "true").lower() == "true"
ENABLE_FILE_ARG_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_FILE_ARG_MIDDLEWARE", "true").lower() == "true"
```

## 7.9 Middleware 构建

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

## 7.10 源码锚点

| 文件 | 用途 |
|------|------|
| `utils/deepagents_custom/middleware.py` | 自定义 Middleware |
| `utils/deepagents_custom/policy_middleware.py` | Policy Middleware |
| `utils/deepagents_custom/self_service_middleware.py` | Self-Service Middleware |
| `skills_middleware/` | Skills 中间件目录 |

## 7.11 本章小结

- Middleware 提供可插拔的功能扩展
- SkillsMiddleware 实现渐进式技能披露
- DeterministicTaskMiddleware 支持多步骤工作流
- PolicyMiddleware 提供访问控制
- 所有 Middleware 通过环境变量精确控制开关
