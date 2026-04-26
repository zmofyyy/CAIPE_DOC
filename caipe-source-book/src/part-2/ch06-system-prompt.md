# 第 6 章：System Prompt 装配

## 6.1 Prompt 配置架构

CAIPE 的 System Prompt 通过 YAML 配置和 Python 代码生成两部分组成：

```
prompt_config.yaml ──┐
                      ├──→ generate_system_prompt() ──→ LangGraph System Prompt
rag_prompts.py    ────┘
```

## 6.2 Prompt 配置文件

### 6.2.1 配置结构

```yaml
# prompt_config.yaml (挂载到容器的配置文件)
agent_name: "AI Platform Engineer"
agent_description: |
  This platform engineering system integrates with multiple tools...

agent_prompts:
  github:
    system_prompt: "You are a GitHub expert..."
  argocd:
    system_prompt: "You are an ArgoCD expert..."

agent_skill_examples:
  general:
    - "How do I create a GitHub issue?"
  github:
    - "Create a PR for the main branch"
```

### 6.2.2 配置加载

```python
# prompts.py
def load_prompt_config(path="prompt_config.yaml"):
    if os.path.exists(path):
        with open(path, "r") as f:
            return yaml.safe_load(f)
    return {}
```

## 6.3 Prompt 生成

### 6.3.1 `generate_system_prompt()`

```python
def generate_system_prompt(
    agents: Dict[str, Any],
    rag_config: Optional[Dict[str, Any]] = None,
    use_structured_response: bool = False
) -> str:
    """Generate system prompt with tools and RAG configuration."""

    # 1. RAG 指令（有或无 RAG）
    if rag_connected:
        rag_instructions = get_rag_instructions(rag_config)
    else:
        rag_instructions = "RAG tools are NOT available..."

    # 2. 工具指令
    tool_instructions = []
    for agent_key, agent_card in agents.items():
        if agent_card is None:
            continue
        description = agent_card['description']
        tool_instructions.append(f"{agent_key}: {description}")

    tool_instructions_str = "\n\n".join(tool_instructions)

    # 3. 最终答案格式（Marker vs Structured）
    if use_structured_response:
        final_answer_instructions = "**Before invoking any tool, write one brief sentence...**"
    else:
        final_answer_instructions = FINAL_ANSWER_MARKER_SECTION

    # 4. 模板替换
    return yaml_template.format(
        rag_instructions=rag_instructions,
        tool_instructions=tool_instructions_str,
        final_answer_instructions=final_answer_instructions
    )
```

## 6.4 最终答案格式

### 6.4.1 Marker Mode (`USE_STRUCTURED_RESPONSE=false`)

```python
FINAL_ANSWER_MARKER_SECTION = """
**OUTPUT FORMAT - MANDATORY [FINAL ANSWER] Marker:**
- EVERY response to the user MUST start with `[FINAL ANSWER]` on its own line
- Content BEFORE `[FINAL ANSWER]` = hidden from user
- Content AFTER `[FINAL ANSWER]` = shown to user
- Example format:
  ```
  I'll search the knowledge base...
  🔍 search...
  [FINAL ANSWER]
  ## Comprehensive Answer Here
  ```
"""
```

### 6.4.2 Structured Mode (`USE_STRUCTURED_RESPONSE=true`)

```python
# 使用 ResponseFormat tool，不再需要 marker
final_answer_instructions = """
**Before invoking any tool, write one brief sentence describing what you are about to do.**
For example: "I'll search the knowledge base for information about X."
"""
```

## 6.5 RAG 指令

### 6.5.1 RAG 可用时

```python
# rag_prompts.py
def get_rag_instructions(rag_config: Dict[str, Any]) -> str:
    return """
RAG Knowledge Base:
- Use the `search` tool to query the knowledge base for relevant information
- Use the `fetch_document` tool to retrieve full documents
- When answering user questions, first search the knowledge base
- If RAG results are useful, cite them in your answer
- If RAG results are not helpful, use your own knowledge
"""
```

### 6.5.2 RAG 不可用时

```python
rag_instructions = """
RAG tools are NOT available in this deployment. Do NOT mention a RAG knowledge base.
If information is missing (org/owner/repo/etc.), ask the user directly.
"""
```

## 6.6 工具指令

### 6.6.1 动态生成

```python
# 从 Agent Registry 获取工具描述
for agent_key, agent_card in agents.items():
    if agent_card is None:
        continue
    description = agent_card['description']
    tool_instructions.append(f"{agent_key}: {description}")

# 输出示例
"""
github:
  This agent handles GitHub operations including repository management,
  pull requests, issues, and workflows. Use it for any GitHub-related tasks.

argocd:
  This agent manages ArgoCD applications including sync, status checks,
  and health monitoring. Use it for GitOps and deployment tasks.

jira:
  This agent handles Jira operations including ticket creation,
  updates, and project management. Use it for issue tracking.
"""
```

## 6.7 提示配置覆盖

### 6.7.1 Agent 级覆盖

```yaml
# prompt_config.yaml
agent_prompts:
  github:
    system_prompt: |
      You are a GitHub expert specializing in:
      - Pull request reviews
      - Issue triaging
      - Repository organization
```

### 6.7.2 动态覆盖

```python
# 检查 Agent 是否有自定义 prompt
system_prompt_override = agent_prompts.get(agent_key, {}).get("system_prompt", None)
if system_prompt_override:
    agent_system_prompt = system_prompt_override
else:
    agent_system_prompt = description
```

## 6.8 上下文注入

### 6.8.1 用户上下文

```python
# deep_agent.py - _inject_context()
def _inject_context(self, prompt: str, user_email: Optional[str]) -> str:
    context = []
    if user_email:
        context.append(f"User email: {user_email}")
    context.append(f"Current date: {get_current_date()}")
    return f"{prompt}\n\nContext:\n" + "\n".join(context)
```

### 6.8.2 工具上下文

```
Current date: 2025-01-15

Context:
User email: user@example.com

User question: Sync the production ArgoCD application
```

## 6.9 源码锚点

| 文件 | 行号 | 用途 |
|------|------|------|
| `prompts.py` | 1-217 | Prompt 生成逻辑 |
| `prompts.py` | 14-33 | FINAL_ANSWER_MARKER_SECTION |
| `prompts.py` | 100-200 | generate_system_prompt() |
| `rag_prompts.py` | - | RAG 指令 |

## 6.10 本章小结

- System Prompt 通过 YAML + Python 动态生成
- 支持两种响应格式：Marker Mode 和 Structured Mode
- RAG 指令根据 `ENABLE_RAG` 开关动态调整
- 工具指令从 Agent Registry 动态获取
- 用户上下文在请求时注入
