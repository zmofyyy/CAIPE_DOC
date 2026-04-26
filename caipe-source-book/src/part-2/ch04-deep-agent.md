# 第 4 章：Deep Agent 深度解析

## 4.1 概述

`deep_agent.py` (1773 行) 是 CAIPE Supervisor 的核心实现，定义了 `PlatformEngineerDeepAgent` 类，负责：

1. 初始化 LLM 和工具
2. 构建 LangGraph 状态机
3. 处理用户请求和流式响应
4. 管理中间件栈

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

## 4.2 初始化流程

### 4.2.1 `ensure_initialized()`

```python
async def ensure_initialized(self) -> None:
    if self._initialized:
        return

    # 1. 创建 Supervisor LLM
    self._supervisor_llm = LLMFactory(provider).get_llm()

    # 2. 加载 MCP 工具（单节点模式）或创建 A2A 客户端（多节点模式）
    self._mcp_tools = await self._load_mcp_tools()
    self._subagent_definitions = self._create_subagent_definitions()

    # 3. 加载 Skills
    self._skills = await self._load_skills()

    # 4. 构建 LangGraph
    await self._build_graph_async()

    self._initialized = True
```

### 4.2.2 工具加载

**单节点模式** (MCP stdio)：

```python
async def _load_mcp_tools(self) -> List[BaseTool]:
    """Load MCP tools via langchain-mcp-adapters."""

    # 构建 MCP 服务器配置
    mcp_servers = {}
    for agent_name in self._enabled_agents:
        mode = resolve_mcp_mode(agent_name)
        if mode == "stdio":
            mcp_servers[agent_name] = {
                "command": "go",
                "args": ["run", f"./mcp/{agent_name}/cmd/server", "stdio"],
                "transport": "stdio"
            }

    # 使用 MultiServerMCPClient 加载所有 MCP 服务器
    async with MultiServerMCPClient(mcp_servers) as client:
        tools = client.get_tools()
        return tools
```

**多节点模式** (A2A)：

```python
def _create_subagent_definitions(self) -> List[dict]:
    """Create subagent definitions for remote A2A agents."""

    definitions = []
    for agent_name in self._enabled_agents:
        if self._is_remote_agent(agent_name):
            # 远程 A2A Agent
            definitions.append({
                "agent_name": agent_name,
                "mode": "remote",
                "agent_card_url": f"http://{agent_name}:8000/.well-known/agent-card.json",
                "llm_override": _get_subagent_model(agent_name)
            })
        else:
            # 本地 MCP Agent
            definitions.append({
                "agent_name": agent_name,
                "mode": "local"
            })

    return definitions
```

## 4.3 LangGraph 构建

### 4.3.1 `_build_graph_async()`

```python
async def _build_graph_async(self) -> CompiledStateGraph:
    """Build the compiled LangGraph state machine."""

    # 1. 加载任务配置
    task_config = self._load_task_config()

    # 2. 生成系统 Prompt
    system_prompt = generate_platform_system_prompt(
        agents=self._agent_cards,
        rag_config=self._rag_config,
        use_structured_response=USE_STRUCTURED_RESPONSE
    )

    # 3. 构建中间件栈
    middlewares = self._build_middlewares()

    # 4. 创建 Deep Agent
    self._graph: CompiledStateGraph = await create_deep_agent(
        llm=self._supervisor_llm,
        tools=self._mcp_tools,
        system_prompt=system_prompt,
        agent_name="platform-engineer",
        skills=self._skills,
        subagent_definitions=self._subagent_definitions,
        task_config=task_config,
        middleware=middlewares,
        checkpoint saver=InMemorySaver(),  # or MongoDB for persistence
    )

    return self._graph
```

### 4.3.2 Deepagents 库集成

CAIPE 使用 `deepagents` 库（一个构建在 LangGraph 之上的抽象层）：

```python
# deepagents.create_deep_agent() 参数
{
    "llm": LanguageModelLike,           # GPT-4o, Claude, etc.
    "tools": List[BaseTool],            # MCP 工具列表
    "system_prompt": str,               # 系统提示
    "agent_name": str,                  # Agent 名称
    "skills": List[dict],              # Skills 定义
    "subagent_definitions": List[dict], # 子 Agent 定义
    "task_config": dict,                # 任务配置
    "middleware": List[Middleware],    # 中间件列表
    "checkpoint_saver": CheckpointSaver # 状态持久化
}
```

## 4.4 请求处理

### 4.4.1 流式响应入口

```python
async def serve_stream(
    self,
    prompt: str,
    user_email: Optional[str] = None,
    session_id: Optional[str] = None,
    **kwargs
) -> AsyncIterator[str]:
    """Main entry point for streaming requests."""

    # 确保已初始化
    await self.ensure_initialized()

    # 注入用户上下文
    enhanced_prompt = self._inject_context(prompt, user_email)

    # 调用 LangGraph
    async for event in self._graph.astream_events(
        {"messages": [HumanMessage(content=enhanced_prompt)]},
        config={"configurable": {"thread_id": session_id or str(uuid.uuid4())}}
    ):
        yield self._format_event(event)
```

### 4.4.2 上下文注入

```python
def _inject_context(self, prompt: str, user_email: Optional[str]) -> str:
    """Inject user context into prompt."""

    context = []
    if user_email:
        context.append(f"User email: {user_email}")
    context.append(f"Current date: {get_current_date()}")

    return f"{prompt}\n\nContext:\n" + "\n".join(context)
```

## 4.5 中间件配置

### 4.5.1 中间件开关

```python
# 环境变量控制中间件开关
ENABLE_MIDDLEWARE = os.getenv("ENABLE_MIDDLEWARE", "true").lower() == "true"
ENABLE_DETERMINISTIC_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_DETERMINISTIC_MIDDLEWARE", "true").lower() == "true"
ENABLE_SELF_SERVICE_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_SELF_SERVICE_MIDDLEWARE", "true").lower() == "true"
ENABLE_POLICY_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_POLICY_MIDDLEWARE", "true").lower() == "true"
ENABLE_SKILLS_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_SKILLS_MIDDLEWARE", "true").lower() == "true"
ENABLE_FILE_ARG_MIDDLEWARE = ENABLE_MIDDLEWARE and os.getenv("ENABLE_FILE_ARG_MIDDLEWARE", "true").lower() == "true"
```

### 4.5.2 中间件构建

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

## 4.6 RAG 集成

### 4.6.1 RAG 工具包装器

```python
# RAG 工具带有调用限制，防止过度使用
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

### 4.6.2 RAG 启用检查

```python
ENABLE_RAG = os.getenv("ENABLE_RAG", "false").lower() in ("true", "1", "yes")
RAG_SERVER_URL = os.getenv("RAG_SERVER_URL", "http://localhost:9446")
```

## 4.7 结构化响应

### 4.7.1 两种响应模式

CAIPE 支持两种最终答案输出模式：

| 模式 | 环境变量 | 机制 |
|------|----------|------|
| **Marker Mode** | `USE_STRUCTURED_RESPONSE=false` | LLM 输出 `[FINAL ANSWER]` marker |
| **Structured Mode** | `USE_STRUCTURED_RESPONSE=true` | LLM 调用 `ResponseFormat` tool |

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
# 使用 ResponseFormat tool 生成结构化响应
class PlatformEngineerResponse(BaseModel):
    content: str = Field(description="The final answer in markdown format")
    metadata: Optional[dict] = None
```

## 4.8 源码锚点

| 文件 | 行号 | 用途 |
|------|------|------|
| `deep_agent.py` | 1-1773 | PlatformEngineerDeepAgent 主类 |
| `deep_agent.py` | 100-122 | 中间件配置常量 |
| `deep_agent.py` | 200-400 | 初始化流程 |
| `deep_agent.py` | 500-700 | LangGraph 构建 |
| `deep_agent.py` | 800-1000 | 流式响应处理 |

## 4.9 本章小结

- `PlatformEngineerDeepAgent` 是 CAIPE 的核心编排器
- 初始化流程：LLM → 工具 → Skills → Graph
- 支持单节点 (MCP stdio) 和多节点 (A2A) 两种模式
- 中间件通过环境变量精确控制开关
- 结构化响应提供更好的用户体验
