# Appendix A: Source Code Anchor Index

## A.1 Core File Index

### A.1.1 Supervisor / Deep Agent

| File | Lines | Description |
|------|-------|-------------|
| `multi_agents/platform_engineer/deep_agent.py` | 1773 | Platform Engineer Main Class |
| `multi_agents/platform_engineer/graph.py` | 3 | LangGraph Entry |
| `multi_agents/platform_engineer/state.py` | 38 | State Definition |
| `multi_agents/platform_engineer/prompts.py` | 217 | Prompt Generation |
| `multi_agents/platform_engineer/rag_tools.py` | ~200 | RAG Tools |
| `multi_agents/platform_engineer/response_format.py` | ~100 | Response Format |

### A.1.2 A2A Protocol

| File | Description |
|------|-------------|
| `multi_agents/platform_engineer/protocol_bindings/a2a/main.py` | A2A Server Entry |
| `multi_agents/platform_engineer/protocol_bindings/a2a/agent.py` | A2A Agent Implementation |
| `multi_agents/platform_engineer/protocol_bindings/a2a/agent_executor.py` | A2A Executor |
| `utils/a2a_common/base_langgraph_agent.py` | Base Agent Class (2485 lines) |
| `utils/a2a_common/a2a_remote_agent_connect.py` | A2A Client Tool |
| `utils/a2a_common/base_langgraph_agent_executor.py` | A2A Executor |
| `utils/a2a_common/langmem_utils.py` | Message Summarization |

### A.1.3 MCP Tools

| File | Description |
|------|-------------|
| `utils/mcp_config.py` | MCP Configuration Parsing |
| `utils/deepagents_custom/tool_error_handling.py` | Tool Error Handling |
| `agents/*/mcp/mcp_*/` | MCP Servers for Each Agent (Go) |

### A.1.4 Sub-Agents

| Agent | File |
|-------|------|
| GitHub | `agents/github/agent_github/protocol_bindings/a2a_server/agent.py` |
| ArgoCD | `agents/argocd/agent_argocd/protocol_bindings/a2a_server/agent.py` |
| Slack | `agents/slack/agent_slack/protocol_bindings/a2a_server/agent.py` |
| Jira | `agents/jira/agent_jira/protocol_bindings/a2a_server/agent.py` |

### A.1.5 RAG Knowledge Base

| File | Description |
|------|-------------|
| `knowledge_bases/rag/server/src/server/restapi.py` | RAG REST API |
| `knowledge_bases/rag/server/src/server/query_service.py` | Query Service |
| `knowledge_bases/rag/ingestors/src/ingestors/` | Data Source Ingestors |
| `knowledge_bases/rag/common/src/common/graph_db/neo4j/graph_db.py` | Neo4j Implementation |
| `knowledge_bases/rag/common/src/common/embeddings/` | Embedding Service |
| `knowledge_bases/rag/agent_ontology/` | Ontology Agent |

### A.1.6 Middleware

| File | Description |
|------|-------------|
| `utils/deepagents_custom/middleware.py` | Middleware Base Class |
| `utils/deepagents_custom/policy_middleware.py` | Policy Middleware |
| `utils/deepagents_custom/self_service_middleware.py` | Self-Service Middleware |
| `utils/deepagents_custom/deterministic_middleware.py` | Deterministic Task Middleware |
| `skills_middleware/catalog.py` | Skills Catalog |
| `skills_middleware/middleware.py` | Skills Middleware |

## A.2 Index by Function

### A.2.1 Initialization

- `deep_agent.py`: `ensure_initialized()` — Initialization Entry
- `deep_agent.py`: `_load_mcp_tools()` — Tool Loading
- `deep_agent.py`: `_build_graph_async()` — Graph Construction
- `base_langgraph_agent.py`: `_load_mcp_tools()` — MCP Tool Loading

### A.2.2 Request Handling

- `deep_agent.py`: `serve_stream()` — Streaming Response Entry
- `agent_executor.py`: `execute()` — A2A Execution
- `base_langgraph_agent.py`: `stream()` — Streaming Processing

### A.2.3 Prompt Generation

- `prompts.py`: `generate_system_prompt()` — Prompt Generation
- `prompts.py`: `load_prompt_config()` — Configuration Loading
- `rag_prompts.py`: `get_rag_instructions()` — RAG Instructions

### A.2.4 Tool Invocation

- `base_langgraph_agent.py`: `_wrap_mcp_tools()` — Tool Wrapping
- `tool_error_handling.py`: `wrap_tools_with_error_handling()` — Error Handling
- `base_langgraph_agent.py`: `_truncate_output()` — Output Truncation

### A.2.5 State Management

- `state.py`: `InputState`, `OutputState`, `AgentState` — State Definitions
- `context_config.py`: `get_context_limit_for_provider()` — Context Limit
- `langmem_utils.py`: `summarize_messages()` — Message Summarization

## A.3 Key Classes/Functions

### A.3.1 Deep Agent

```python
class PlatformEngineerDeepAgent:
    async def ensure_initialized(self)
    async def serve_stream(self, prompt, **kwargs)
    def _build_graph_async(self) -> CompiledStateGraph
    def _create_subagent_definitions(self) -> List[dict]
    def _build_middlewares(self) -> List[Any]
```

### A.3.2 Base Agent

```python
class BaseLangGraphAgent(ABC):
    def get_agent_name(self) -> str
    def get_system_instruction(self) -> str
    def get_mcp_config(self, server_path: str) -> Dict
    def _load_mcp_tools(self, args: dict) -> List[BaseTool]
    def _wrap_mcp_tools(self, tools: List) -> List
```

### A.3.3 A2A Client

```python
class A2ARemoteAgentConnectTool:
    async def invoke(self, prompt: str, session_id: str) -> AsyncIterator[str]
    async def get_agent_card(self) -> Optional[Dict]
    async def invoke_with_retry(self, prompt: str) -> AsyncIterator[str]
```

## A.4 Configuration Paths

| Configuration | Default Path |
|--------------|--------------|
| Prompt Configuration | `prompt_config.yaml` |
| Task Configuration | `task_config.yaml` |
| Policy | `policy.lp` |
| Skills | `skills/` |
| Skills Configuration | `skills_middleware/config.yaml` |
