# Chapter 8: Agent Registry

## 8.1 Overview

Agent Registry is CAIPE's Agent discovery and management center, responsible for:

1. Maintaining the list of available Agents
2. Storing Agent metadata (Agent Card)
3. Checking Agent connectivity
4. Providing Agent examples query

## 8.2 Agent Card

### 8.2.1 Structure

Each Agent provides an Agent Card (following the A2A protocol specification):

```json
{
  "name": "github",
  "description": "GitHub Agent - handles repository management, PRs, issues",
  "version": "1.0.0",
  "capabilities": {
    "streaming": true,
    "pushNotifications": false
  },
  "skills": [
    {
      "id": "github-create-issue",
      "name": "Create GitHub Issue",
      "description": "Create a new GitHub issue",
      "examples": ["Create an issue titled 'Bug fix'"]
    }
  ],
  "endpoint": "http://agent-github:8000"
}
```

### 8.2.2 Location

```
<agent-container>/.well-known/agent-card.json
```

## 8.3 Registry Implementation

### 8.3.1 Registry Structure

```python
# ai_platform_engineering/multi_agents/agent_registry.py

class AgentRegistry:
    """Central registry for managing and discovering agents."""

    def __init__(self):
        self._agents: Dict[str, Optional[Dict]] = {}
        self._lock = threading.Lock()

    def register(self, name: str, agent_card: Optional[Dict]) -> None:
        """Register an agent with its card."""
        with self._lock:
            self._agents[name] = agent_card

    def get_agent(self, name: str) -> Optional[Dict]:
        """Get an agent's card."""
        return self._agents.get(name)

    def list_agents(self) -> List[str]:
        """List all registered agent names."""
        return list(self._agents.keys())

    @property
    def agents(self) -> Dict[str, Optional[Dict]]:
        """Get all agents."""
        return self._agents.copy()
```

### 8.3.2 Global Registry

```python
# Global singleton
platform_registry = AgentRegistry()
```

## 8.4 Agent Discovery

### 8.4.1 Static Discovery

Load from environment variables or configuration files:

```bash
# .env
ENABLED_AGENTS=github,argocd,jira,pagerduty,slack
```

### 8.4.2 Dynamic Discovery

Discover remote Agents through A2A Agent Cards:

```python
async def discover_remote_agents(
    agent_names: List[str]
) -> Dict[str, Optional[Dict]]:
    """Discover agents by fetching their Agent Cards."""

    discovered = {}
    async with httpx.AsyncClient() as client:
        for name in agent_names:
            url = f"http://{name}:8000/.well-known/agent-card.json"
            try:
                response = await client.get(url, timeout=5.0)
                if response.status_code == 200:
                    discovered[name] = response.json()
                else:
                    discovered[name] = None
            except Exception:
                discovered[name] = None

    return discovered
```

## 8.5 Connectivity Check

### 8.5.1 Health Check

```python
async def check_agent_health(
    agent_name: str,
    agent_card: Optional[Dict]
) -> bool:
    """Check if an agent is reachable and healthy."""

    if agent_card is None:
        return False

    endpoint = agent_card.get("endpoint", f"http://{agent_name}:8000")

    try:
        async with httpx.AsyncClient() as client:
            response = await client.get(
                f"{endpoint}/health",
                timeout=5.0
            )
            return response.status_code == 200
    except Exception:
        return False
```

### 8.5.2 Batch Check

```python
async def verify_agents(
    agents: Dict[str, Optional[Dict]]
) -> Dict[str, bool]:
    """Verify connectivity to all agents."""

    results = {}
    tasks = [
        check_agent_health(name, card)
        for name, card in agents.items()
    ]

    outcomes = await asyncio.gather(*tasks, return_exceptions=True)

    for name, result in zip(agents.keys(), outcomes):
        results[name] = result if isinstance(result, bool) else False

    return results
```

## 8.6 Agent Examples

### 8.6.1 Get Examples from Agent Card

```python
def get_agent_examples(self, agent_name: str) -> List[str]:
    """Get example prompts for an agent."""

    agent_card = self.get_agent(agent_name)
    if agent_card is None:
        return []

    examples = []
    for skill in agent_card.get("skills", []):
        examples.extend(skill.get("examples", []))

    return examples
```

### 8.6.2 Example Storage

```python
# Cached in registry
agent_examples_cache: Dict[str, List[str]] = {}
```

## 8.7 Integration with Deep Agent

### 8.7.1 Populated During Initialization

```python
# deep_agent.py
await self.ensure_initialized()

# Get all Agent Cards
self._agent_cards = platform_registry.agents

# Used for generating Prompt
system_prompt = generate_platform_system_prompt(
    agents=self._agent_cards,
    ...
)
```

### 8.7.2 Runtime Query

```python
# Check if specific Agent is available
if platform_registry.get_agent("github"):
    # Use GitHub Agent
    ...
```

## 8.8 Source Code Anchors

| File | Line Numbers | Purpose |
|------|--------------|---------|
| `agent_registry.py` | 1-1000+ | Agent Registry implementation |
| `deep_agent.py` | 200-300 | Agent discovery logic |

## 8.9 Chapter Summary

- Agent Registry provides unified Agent discovery and management
- Agent Card follows A2A protocol specification
- Supports both static configuration and dynamic discovery modes
- Provides connectivity checks to ensure Agent availability
- Example queries help LLM select the appropriate Agent