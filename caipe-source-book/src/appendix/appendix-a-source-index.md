# 附录 A：源码锚点索引

## A.1 核心文件索引

### A.1.1 Supervisor / Deep Agent

| 文件 | 行数 | 描述 |
|------|------|------|
| `multi_agents/platform_engineer/deep_agent.py` | 1773 | Platform Engineer 主类 |
| `multi_agents/platform_engineer/graph.py` | 3 | LangGraph 入口 |
| `multi_agents/platform_engineer/state.py` | 38 | 状态定义 |
| `multi_agents/platform_engineer/prompts.py` | 217 | Prompt 生成 |
| `multi_agents/platform_engineer/rag_tools.py` | ~200 | RAG 工具 |
| `multi_agents/platform_engineer/response_format.py` | ~100 | 响应格式 |

### A.1.2 A2A 协议

| 文件 | 描述 |
|------|------|
| `multi_agents/platform_engineer/protocol_bindings/a2a/main.py` | A2A Server 入口 |
| `multi_agents/platform_engineer/protocol_bindings/a2a/agent.py` | A2A Agent 实现 |
| `multi_agents/platform_engineer/protocol_bindings/a2a/agent_executor.py` | A2A Executor |
| `utils/a2a_common/base_langgraph_agent.py` | 基础 Agent 类 (2485行) |
| `utils/a2a_common/a2a_remote_agent_connect.py` | A2A 客户端工具 |
| `utils/a2a_common/base_langgraph_agent_executor.py` | A2A 执行器 |
| `utils/a2a_common/langmem_utils.py` | 消息总结 |

### A.1.3 MCP 工具

| 文件 | 描述 |
|------|------|
| `utils/mcp_config.py` | MCP 配置解析 |
| `utils/deepagents_custom/tool_error_handling.py` | 工具错误处理 |
| `agents/*/mcp/mcp_*/` | 各 Agent 的 MCP 服务器 (Go) |

### A.1.4 Sub-Agents

| Agent | 文件 |
|--------|------|
| GitHub | `agents/github/agent_github/protocol_bindings/a2a_server/agent.py` |
| ArgoCD | `agents/argocd/agent_argocd/protocol_bindings/a2a_server/agent.py` |
| Slack | `agents/slack/agent_slack/protocol_bindings/a2a_server/agent.py` |
| Jira | `agents/jira/agent_jira/protocol_bindings/a2a_server/agent.py` |

### A.1.5 RAG 知识库

| 文件 | 描述 |
|------|------|
| `knowledge_bases/rag/server/src/server/restapi.py` | RAG REST API |
| `knowledge_bases/rag/server/src/server/query_service.py` | 查询服务 |
| `knowledge_bases/rag/ingestors/src/ingestors/` | 各数据源摄取器 |
| `knowledge_bases/rag/common/src/common/graph_db/neo4j/graph_db.py` | Neo4j 实现 |
| `knowledge_bases/rag/common/src/common/embeddings/` | 嵌入服务 |
| `knowledge_bases/rag/agent_ontology/` | Ontology Agent |

### A.1.6 Middleware

| 文件 | 描述 |
|------|------|
| `utils/deepagents_custom/middleware.py` | Middleware 基类 |
| `utils/deepagents_custom/policy_middleware.py` | 策略中间件 |
| `utils/deepagents_custom/self_service_middleware.py` | 自助服务中间件 |
| `utils/deepagents_custom/deterministic_middleware.py` | 确定性任务中间件 |
| `skills_middleware/catalog.py` | Skills 目录 |
| `skills_middleware/middleware.py` | Skills Middleware |

## A.2 按功能索引

### A.2.1 初始化

- `deep_agent.py`: `ensure_initialized()` — 初始化入口
- `deep_agent.py`: `_load_mcp_tools()` — 工具加载
- `deep_agent.py`: `_build_graph_async()` — Graph 构建
- `base_langgraph_agent.py`: `_load_mcp_tools()` — MCP 工具加载

### A.2.2 请求处理

- `deep_agent.py`: `serve_stream()` — 流式响应入口
- `agent_executor.py`: `execute()` — A2A 执行
- `base_langgraph_agent.py`: `stream()` — 流式处理

### A.2.3 Prompt 生成

- `prompts.py`: `generate_system_prompt()` — Prompt 生成
- `prompts.py`: `load_prompt_config()` — 配置加载
- `rag_prompts.py`: `get_rag_instructions()` — RAG 指令

### A.2.4 工具调用

- `base_langgraph_agent.py`: `_wrap_mcp_tools()` — 工具包装
- `tool_error_handling.py`: `wrap_tools_with_error_handling()` — 错误处理
- `base_langgraph_agent.py`: `_truncate_output()` — 输出截断

### A.2.5 状态管理

- `state.py`: `InputState`, `OutputState`, `AgentState` — 状态定义
- `context_config.py`: `get_context_limit_for_provider()` — 上下文限制
- `langmem_utils.py`: `summarize_messages()` — 消息总结

## A.3 关键类/函数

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

## A.4 配置路径

| 配置 | 默认路径 |
|------|----------|
| Prompt 配置 | `prompt_config.yaml` |
| Task 配置 | `task_config.yaml` |
| Policy | `policy.lp` |
| Skills | `skills/` |
| Skills 配置 | `skills_middleware/config.yaml` |
