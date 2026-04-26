# Chapter 4: Deep Agent Deep Dive

## 4.1 Overview

`deep_agent.py` (1773 lines) is the core implementation of CAIPE Supervisor, defining the `PlatformEngineerDeepAgent` class, responsible for:

1. Initialize LLM and tools
2. Build LangGraph state machine
3. Handle user requests and streaming responses
4. Manage middleware stack

```python
# ai_platform_engineering/multi_agents/platform_engineer/deep_agent.py

from deepagents import create_deep_agent

class PlatformEngineerDeepAgent:
    """Platform Engineer Deep Agent - Main orchestrator for CAIPE."""

    async def ensure_initialized(self) -> None:
        """Initialize the agent: load tools, connect RAG, build graph."""

    async def serve_stream(self, prompt: str, **kwargs) -> AsyncIterator[str]:
        """Main entry point for streaming requests."""

    def _build_graph_async(self) -> CompiledStateGraph:
        """Build the LangGraph state machine."""
```

## 4.2 Initialization Flow

### 4.2.1 `ensure_initialized()`

```python
async def ensure_initialized(self) -> None:
    if self._initialized:
        return

    # 1. Create Supervisor LLM
    self._supervisor_llm = LLMFactory(provider).get_llm()

    # 2. Load MCP tools (single-node mode) or create A2A clients (multi-node mode)
    self._mcp_tools = await self._load_mcp_tools()
    self._subagent_definitions = self._create_subagent_definitions()

    # 3. Load Skills
    self._skills = await self._load_skills()

    # 4. Build LangGraph
    await self._build_graph_async()

    self._initialized = True
```

### 4.2.2 Tool Loading

**Single-node mode** (MCP stdio):

```python
async def _load_mcp_tools(self) -> List[BaseTool]:
    """Load MCP tools via langchain-mcp-adapters."""

    # Build MCP server configuration
    mcp_servers = {}
    for agent_name in self._enabled_agents:
        mode = resolve_mcp_mode(agent_name)
        if mode == "stdio":
            mcp_servers[agent_name] = {
                "command": "go",
                "args": ["run", f"./mcp/{agent_name}/cmd/server", "stdio"],
                "transport": "stdio"
            }

    # Use MultiServerMCPClient to load all MCP servers
    async with MultiServerMCPClient(mcp_servers) as client:
        tools = client.get_tools()
        return tools
```

**Multi-node mode** (A2A):

```python
def _create_subagent_definitions(self) -> List[dict]:
    """Create subagent definitions for remote A2A agents."""

    definitions = []
    for agent_name in self._enabled_agents:
        if self._is_remote_agent(agent_name):
            # Remote A2A Agent
            definitions.append({
                "agent_name": agent_name,
                "mode": "remote",
                "agent_card_url": f"http://{agent_name}:8000/.well-known/agent-card.json",
                "llm_override": _get_subagent_model(agent_name)
            })
        else:
            # Local MCP Agent
            definitions.append({
                "agent_name": agent_name,
                "mode": "local"
            })

    return definitions
```

## 4.3 LangGraph Construction

### 4.3.1 `_build_graph_async()`

```python
async def _build_graph_async(self) -> CompiledStateGraph:
    """Build the compiled LangGraph state machine."""

    # 1. Load task configuration
    task_config = self._load_task_config()

    # 2. Generate system Prompt
    system_prompt = generate_platform_system_prompt(
        agents=self._agent_cards,
        rag_config=self._rag_config,
        use_structured_response=USE_STRUCTURED_RESPONSE
    )

    # 3. Build middleware stack
    middlewares = self._build_middlewares()

    # 4. Create Deep Agent
    self._graph: CompiledStateGraph = await create_deep_agent(
        llm=self._supervisor_llm,
        tools=self._mcp_tools,
        system_prompt=system_prompt,
        agent_name="platform-engineer",
        skills=self._skills,
        subagent_definitions=self._subagent_definitions,
        task_config=task_config,
        middleware=middlewares,
        checkpoint_saver=InMemorySaver(),  # or MongoDB for persistence
    )

    return self._graph
```

### 4.3.2 Deepagents Library Integration

CAIPE uses the `deepagents` library (an abstraction layer built on top of LangGraph):

```python
# deepagents.create_deep_agent() parameters
{
    "llm": LanguageModelLike,           # GPT-4o, Claude, etc.
    "tools": List[BaseTool],            # MCP tool list
    "system_prompt": str,               # System prompt
    "agent_name": str,                  # Agent name
    "skills": List[dict],              # Skills definitions
    "subagent_definitions": List[dict], # Subagent definitions
    "task_config": dict,                # Task configuration
    "middleware": List[Middleware],    # Middleware list
    "checkpoint_saver": CheckpointSaver # State persistence
}
```

## 4.4 Request Processing

### 4.4.1 Streaming Response Entry Point

```python
async def serve_stream(
    self,
    prompt: str,
    user_email: Optional[str] = None,
    session_id: Optional[str] = None,
    **kwargs
) -> AsyncIterator[str]:
    """Main entry point for streaming requests."""

    # Ensure initialized
    await self.ensure_initialized()

    # Inject user context
    enhanced_prompt = self._inject_context(prompt, user_email)

    # Invoke LangGraph
    async for event in self._graph.astream_events(
        {"messages": [HumanMessage(content=enhanced_prompt)]},
        config={"configurable": {"thread_id": session_id or str(uuid.uuid4())}}
    ):
        yield self._format_event(event)
```

### 4.4.2 Context Injection

```python
def _inject_context(self, prompt: str, user_email: Optional[str]) -> str:
    """Inject user context into prompt."""

    context = []
    if user_email:
        context.append(f"User email: {user_email}")
    context.append(f"Current date: {get_current_date()}")

    return f"{prompt}\n\nContext:\n" + "\n".join(context)
```

## 4.5 Middleware Configuration

### 4.5.1 Middleware Toggle

```python
# Environment variables control middleware toggles
ENABLE_MIDDLEWARE = os.getenv("ENABLE_MIDDLEWARE", "true").lower() == "true"
ENABLE_DETERMINISTIC_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_DETERMINISTIC_MIDDLEWARE", "true").lower() == "true"
ENABLE_SELF_SERVICE_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_SELF_SERVICE_MIDDLEWARE", "true").lower() == "true"
ENABLE_POLICY_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_POLICY_MIDDLEWARE", "true").lower() == "true"
ENABLE_SKILLS_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_SKILLS_MIDDLEWARE", "true").lower() == "true"
ENABLE_FILE_ARG_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_FILE_ARG_MIDDLEWARE", "true").lower() == "true"
```

### 4.5.2 Middleware Building

```python
def _build_middlewares(self) -> List[Any]:
    """Build the middleware stack."""

    middlewares = []

    if ENABLE_SKILLS_MIDDLEWARE:
        middlewares.append(SkillsMiddleware(
            skills=get_merged_skills(),
            skills_files=build_skills_files()
        ))

    if ENABLE_DETERMINISTIC_MIDDLEWARE:
        middlewares.append(DeterministicTaskMiddleware(
            task_config=self._task_config
        ))

    if ENABLE_POLICY_MIDDLEWARE:
        middlewares.append(PolicyMiddleware(
            policy_path="policy.lp"
        ))

    if ENABLE_SELF_SERVICE_MIDDLEWARE:
        middlewares.append(SelfServiceWorkflowMiddleware())

    middlewares.append(ModelRetryMiddleware(max_retries=3))

    return middlewares
```

## 4.6 RAG Integration

### 4.6.1 RAG Tool Wrapper

```python
# RAG tools have call limits to prevent overuse
self._rag_tools = [
    SearchCapWrapper(
        tool=search_tool,
        max_calls=MAX_SEARCH_CALLS
    ),
    FetchDocumentCapWrapper(
        tool=fetch_document_tool,
        max_calls=MAX_FETCH_DOCUMENT_CALLS
    )
]
```

### 4.6.2 RAG Enable Check

```python
ENABLE_RAG = os.getenv("ENABLE_RAG", "false").lower() in ("true", "1", "yes")
RAG_SERVER_URL = os.getenv("RAG_SERVER_URL", "http://localhost:9446")
```

## 4.7 Structured Response

### 4.7.1 Two Response Modes

CAIPE supports two final answer output modes:

| Mode | Environment Variable | Mechanism |
|------|----------------------|-----------|
| **Marker Mode** | `USE_STRUCTURED_RESPONSE=false` | LLM outputs `[FINAL ANSWER]` marker |
| **Structured Mode** | `USE_STRUCTURED_RESPONSE=true` | LLM calls `ResponseFormat` tool |

### 4.7.2 Marker Mode

```
LLM: I'll search for...
     🔍 searching...
     [FINAL ANSWER]
     ## Answer
     Here is the comprehensive answer...
```

### 4.7.3 Structured Mode

```python
# Use ResponseFormat tool to generate structured response
class PlatformEngineerResponse(BaseModel):
    content: str = Field(description="The final answer in markdown format")
    metadata: Optional[dict] = None
```

## 4.8 Source Code Anchors

| File | Line Numbers | Purpose |
|------|--------------|---------|
| `deep_agent.py` | 1-1773 | PlatformEngineerDeepAgent main class |
| `deep_agent.py` | 100-122 | Middleware configuration constants |
| `deep_agent.py` | 200-400 | Initialization flow |
| `deep_agent.py` | 500-700 | LangGraph construction |
| `deep_agent.py` | 800-1000 | Streaming response processing |

## 4.9 Chapter Summary

- `PlatformEngineerDeepAgent` is the core orchestrator of CAIPE
- Initialization flow: LLM → Tools → Skills → Graph
- Supports single-node (MCP stdio) and multi-node (A2A) modes
- Middleware precisely controlled via environment variables
- Structured response provides better user experience