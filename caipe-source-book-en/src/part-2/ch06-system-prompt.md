# Chapter 6: System Prompt Assembly

## 6.1 Prompt Configuration Architecture

CAIPE's System Prompt consists of two parts: YAML configuration and Python code generation:

```
prompt_config.yaml ──┐
                      ├──→ generate_system_prompt() ──→ LangGraph System Prompt
rag_prompts.py    ────┘
```

## 6.2 Prompt Configuration File

### 6.2.1 Configuration Structure

```yaml
# prompt_config.yaml (mounted to container configuration file)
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

### 6.2.2 Configuration Loading

```python
# prompts.py
def load_prompt_config(path="prompt_config.yaml"):
    if os.path.exists(path):
        with open(path, "r") as f:
            return yaml.safe_load(f)
    return {}
```

## 6.3 Prompt Generation

### 6.3.1 `generate_system_prompt()`

```python
def generate_system_prompt(
    agents: Dict[str, Any],
    rag_config: Optional[Dict[str, Any]] = None,
    use_structured_response: bool = False
) -> str:
    """Generate system prompt with tools and RAG configuration."""

    # 1. RAG instructions (with or without RAG)
    if rag_connected:
        rag_instructions = get_rag_instructions(rag_config)
    else:
        rag_instructions = "RAG tools are NOT available..."

    # 2. Tool instructions
    tool_instructions = []
    for agent_key, agent_card in agents.items():
        if agent_card is None:
            continue
        description = agent_card['description']
        tool_instructions.append(f"{agent_key}: {description}")

    tool_instructions_str = "\n\n".join(tool_instructions)

    # 3. Final answer format (Marker vs Structured)
    if use_structured_response:
        final_answer_instructions = "**Before invoking any tool, write one brief sentence...**"
    else:
        final_answer_instructions = FINAL_ANSWER_MARKER_SECTION

    # 4. Template substitution
    return yaml_template.format(
        rag_instructions=rag_instructions,
        tool_instructions=tool_instructions_str,
        final_answer_instructions=final_answer_instructions
    )
```

## 6.4 Final Answer Format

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
# Use ResponseFormat tool, no marker needed
final_answer_instructions = """
**Before invoking any tool, write one brief sentence describing what you are about to do.**
For example: "I'll search the knowledge base for information about X."
"""
```

## 6.5 RAG Instructions

### 6.5.1 When RAG is Available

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

### 6.5.2 When RAG is Not Available

```python
rag_instructions = """
RAG tools are NOT available in this deployment. Do NOT mention a RAG knowledge base.
If information is missing (org/owner/repo/etc.), ask the user directly.
"""
```

## 6.6 Tool Instructions

### 6.6.1 Dynamic Generation

```python
# Get tool descriptions from Agent Registry
for agent_key, agent_card in agents.items():
    if agent_card is None:
        continue
    description = agent_card['description']
    tool_instructions.append(f"{agent_key}: {description}")

# Example output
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

## 6.7 Prompt Configuration Override

### 6.7.1 Agent-level Override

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

### 6.7.2 Dynamic Override

```python
# Check if Agent has custom prompt
system_prompt_override = agent_prompts.get(agent_key, {}).get("system_prompt", None)
if system_prompt_override:
    agent_system_prompt = system_prompt_override
else:
    agent_system_prompt = description
```

## 6.8 Context Injection

### 6.8.1 User Context

```python
# deep_agent.py - _inject_context()
def _inject_context(self, prompt: str, user_email: Optional[str]) -> str:
    context = []
    if user_email:
        context.append(f"User email: {user_email}")
    context.append(f"Current date: {get_current_date()}")
    return f"{prompt}\n\nContext:\n" + "\n".join(context)
```

### 6.8.2 Tool Context

```
Current date: 2025-01-15

Context:
User email: user@example.com

User question: Sync the production ArgoCD application
```

## 6.9 Source Code Anchors

| File | Line Numbers | Purpose |
|------|--------------|---------|
| `prompts.py` | 1-217 | Prompt generation logic |
| `prompts.py` | 14-33 | FINAL_ANSWER_MARKER_SECTION |
| `prompts.py` | 100-200 | generate_system_prompt() |
| `rag_prompts.py` | - | RAG instructions |

## 6.10 Chapter Summary

- System Prompt dynamically generated via YAML + Python
- Supports two response formats: Marker Mode and Structured Mode
- RAG instructions dynamically adjusted based on `ENABLE_RAG` toggle
- Tool instructions dynamically fetched from Agent Registry
- User context injected at request time