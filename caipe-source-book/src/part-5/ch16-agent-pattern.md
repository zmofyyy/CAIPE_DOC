# 第 16 章：Agent 模式与基类

## 16.1 模式概述

CAIPE 的 Sub-Agent 遵循统一的实现模式：

```
BaseLangGraphAgent (抽象基类)
    │
    ├── get_agent_name()      # 返回 Agent 名称
    ├── get_system_instruction() # 返回系统提示
    ├── get_mcp_config()      # 返回 MCP 配置
    └── get_response_format_class() # 返回响应格式

GitHubAgent (具体实现)
SlackAgent (具体实现)
ArgoCDAgent (具体实现)
```

## 16.2 BaseLangGraphAgent

### 16.2.1 抽象方法

```python
# ai_platform_engineering/utils/a2a_common/base_langgraph_agent.py

class BaseLangGraphAgent(ABC):
    """Abstract base class for LangGraph-based A2A agents."""

    @abstractmethod
    def get_agent_name(self) -> str:
        """Return the agent's name."""
        pass

    @abstractmethod
    def get_system_instruction(self) -> str:
        """Return the system instruction/prompt."""
        pass

    @abstractmethod
    def get_response_format_instruction(self) -> str:
        """Return instruction for response format."""
        pass

    @abstractmethod
    def get_response_format_class(self) -> type[BaseModel]:
        """Return Pydantic model for structured response."""
        pass

    def get_mcp_config(self, server_path: str) -> Dict[str, Any]:
        """Return MCP server configuration for stdio mode."""
        raise NotImplementedError

    def get_mcp_http_config(self) -> Optional[Dict[str, Any]]:
        """Return HTTP MCP configuration."""
        return None

    @abstractmethod
    def get_tool_working_message(self) -> str:
        """Return message shown while using tools."""
        pass

    @abstractmethod
    def get_tool_processing_message(self) -> str:
        """Return message shown while processing tool results."""
        pass

    def get_additional_tools(self) -> List[BaseTool]:
        """Return additional custom tools."""
        return []
```

### 16.2.2 初始化流程

```python
def __init__(self):
    # 1. 初始化 LLM
    self.model = LLMFactory().get_llm()

    # 2. 初始化追踪
    self.tracing = TracingManager()

    # 3. 初始化 tokenizer
    self.tokenizer = tiktoken.encoding_for_model("gpt-4")

    # 4. 设置上下文限制
    self.max_context_tokens = get_context_limit_for_provider(
        os.getenv("LLM_PROVIDER", "azure-openai")
    )
```

## 16.3 Agent 结构

### 16.3.1 目录结构

```
agents/
└── github/
    ├── agent_github/
    │   ├── __init__.py
    │   ├── __main__.py
    │   ├── protocol_bindings/
    │   │   └── a2a_server/
    │   │       ├── agent.py      # Agent 实现
    │   │       └── agent_executor.py
    │   └── graph.py              # LangGraph 定义
    └── mcp/
        └── mcp_github/           # MCP 服务器 (Go)
            ├── cmd/server/main.go
            └── tools/
```

### 16.3.2 Agent 类实现

```python
# agents/github/agent_github/protocol_bindings/a2a_server/agent.py

class GitHubAgent(BaseLangGraphAgent):
    """GitHub Agent - handles repository management, PRs, issues."""

    def get_agent_name(self) -> str:
        return "github"

    def get_system_instruction(self) -> str:
        return """You are a GitHub expert.

You can help with:
- Creating and managing repositories
- Working with pull requests
- Managing issues
- Managing collaborators

Always verify actions before executing."""

    def get_response_format_class(self) -> type[BaseModel]:
        return GitHubResponse

    def get_tool_working_message(self) -> str:
        return "🔄 Working with GitHub API..."

    def get_tool_processing_message(self) -> str:
        return "📝 Processing GitHub response..."

    def get_mcp_config(self, server_path: str) -> Dict[str, Any]:
        return {
            "github": {
                "command": "go",
                "args": ["run", server_path, "stdio"],
                "transport": "stdio"
            }
        }
```

## 16.4 LangGraph 创建

### 16.4.1 create_react_agent

```python
# agents/github/agent_github/graph.py

from langgraph.prebuilt import create_react_agent

def get_graph():
    """Create the GitHub Agent graph."""

    model = LLMFactory().get_llm()
    tools = agent.get_mcp_tools()

    graph = create_react_agent(
        model,
        tools,
        state_modifier=agent.get_system_instruction()
    )

    return graph
```

## 16.5 A2A Server 集成

### 16.5.1 Agent Executor

```python
# agents/github/protocol_bindings/a2a_server/agent_executor.py

class GitHubAgentExecutor(BaseAgentExecutor):
    """A2A executor for GitHub Agent."""

    async def execute(
        self,
        task: Task,
        context: Context
    ) -> AsyncIterator[Event]:

        prompt = task.input.text

        async for event in self.graph.astream_events(
            {"messages": [HumanMessage(content=prompt)]}
        ):
            yield TaskArtifactUpdateEvent(
                task_id=task.task_id,
                artifact=Artifact(
                    name="response",
                    parts=[Part(text=event["data"]["chunk"].content)]
                )
            )
```

## 16.6 系统提示设计

### 16.6.1 原则

1. **明确角色** — 定义 Agent 是谁
2. **列出能力** — 明确可以做什么
3. **限制范围** — 明确不能做什么
4. **提供示例** — 给出使用示例

### 16.6.2 GitHub Agent 示例

```python
SYSTEM_INSTRUCTION = """You are a GitHub expert specializing in repository management and collaboration.

## Your Capabilities
- Create and manage repositories
- Work with pull requests (create, review, merge)
- Manage issues (create, update, close)
- Manage collaborators and teams
- Manage repository settings

## Your Principles
1. Always verify repository names are valid
2. Confirm destructive actions before execution
3. Provide clear feedback on operations
4. Use appropriate labels and assignees

## Example Prompts
- "Create a new repository named 'my-project'"
- "List all repositories for user 'myorg'"
- "Create a PR to merge 'feature-branch' into 'main'"
"""
```

## 16.7 响应格式

### 16.7.1 Pydantic 模型

```python
# agents/github/response_format.py

from pydantic import BaseModel, Field

class GitHubResponse(BaseModel):
    """Structured response for GitHub Agent."""

    content: str = Field(
        description="The response content in markdown format"
    )
    operation: str = Field(
        description="The operation performed"
    )
    result: Optional[Dict[str, Any]] = Field(
        description="Structured result data",
        default=None
    )
    success: bool = Field(
        description="Whether the operation succeeded"
    )
```

## 16.8 源码锚点

| 文件 | 用途 |
|------|------|
| `utils/a2a_common/base_langgraph_agent.py` | 基类实现 |
| `agents/*/protocol_bindings/a2a_server/agent.py` | 具体 Agent 实现 |
| `agents/*/graph.py` | LangGraph 定义 |

## 16.9 本章小结

- Sub-Agent 继承 `BaseLangGraphAgent` 抽象基类
- 目录结构遵循统一模式
- A2A Server 通过 `agent_executor.py` 集成
- 系统提示明确角色、能力和限制
- 响应格式使用 Pydantic 模型保证结构化
