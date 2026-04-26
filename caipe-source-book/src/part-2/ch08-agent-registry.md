# 第 8 章：Agent Registry 注册中心

## 8.1 概述

Agent Registry 是 CAIPE 的 Agent 发现和管理中心，负责：

1. 维护可用 Agent 列表
2. 存储 Agent 元数据（Agent Card）
3. 检查 Agent 连通性
4. 提供 Agent 示例查询

## 8.2 Agent Card

### 8.2.1 结构

每个 Agent 提供一个 Agent Card（遵循 A2A 协议规范）：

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

### 8.2.2 位置

```
<agent-container>/.well-known/agent-card.json
```

## 8.3 Registry 实现

### 8.3.1 注册表结构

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

### 8.3.2 全局注册表

```python
# 全局单例
platform_registry = AgentRegistry()
```

## 8.4 Agent 发现

### 8.4.1 静态发现

从环境变量或配置文件加载：

```bash
# .env
ENABLED_AGENTS=github,argocd,jira,pagerduty,slack
```

### 8.4.2 动态发现

通过 A2A Agent Card 发现远程 Agent：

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

## 8.5 连通性检查

### 8.5.1 健康检查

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

### 8.5.2 批量检查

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

## 8.6 Agent 示例

### 8.6.1 从 Agent Card 获取示例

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

### 8.6.2 示例存储

```python
# 缓存在注册表中
agent_examples_cache: Dict[str, List[str]] = {}
```

## 8.7 集成到 Deep Agent

### 8.7.1 初始化时填充

```python
# deep_agent.py
await self.ensure_initialized()

# 获取所有 Agent Cards
self._agent_cards = platform_registry.agents

# 用于生成 Prompt
system_prompt = generate_platform_system_prompt(
    agents=self._agent_cards,
    ...
)
```

### 8.7.2 运行时查询

```python
# 检查特定 Agent 是否可用
if platform_registry.get_agent("github"):
    # 使用 GitHub Agent
    ...
```

## 8.8 源码锚点

| 文件 | 行号 | 用途 |
|------|------|------|
| `agent_registry.py` | 1-1000+ | Agent Registry 实现 |
| `deep_agent.py` | 200-300 | Agent 发现逻辑 |

## 8.9 本章小结

- Agent Registry 提供统一的 Agent 发现和管理
- Agent Card 遵循 A2A 协议规范
- 支持静态配置和动态发现两种模式
- 提供连通性检查确保 Agent 可用
- 示例查询帮助 LLM 选择合适的 Agent
