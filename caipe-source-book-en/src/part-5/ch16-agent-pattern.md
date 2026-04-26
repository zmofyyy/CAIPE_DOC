# Chapter 16: Agent Pattern and Base Class

## 16.1 Pattern Overview

CAIPE's Sub-Agents follow a unified implementation pattern:

```
BaseLangGraphAgent (Abstract Base Class)
    │
    ├── get_agent_name()      # Return agent name
    ├── get_system_instruction() # Return system prompt
    ├── get_mcp_config()      # Return MCP configuration
    └── get_response_format_class() # Return response format

GitHubAgent (Concrete Implementation)
SlackAgent (Concrete Implementation)
ArgoCDAgent (Concrete Implementation)
```

## 16.2 BaseLangGraphAgent

### 16.2.1 Abstract Methods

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

### 16.2.2 Initialization Flow

```python
def __init__(self):
    # 1. Initialize LLM
    self.model = LLMFactory().get_llm()

    # 2. Initialize tracing
    self.tracing = TracingManager()

    # 3. Initialize tokenizer
    self.tokenizer = tiktoken.encoding_for_model("gpt-4")

    # 4. Set context limit
    self.max_context_tokens = get_context_limit_for_provider(
        os.getenv("LLM_PROVIDER", "azure-openai")
    )
```

## 16.3 Agent Structure

### 16.3.1 Directory Structure

```
agents/
└── github/
    ├── agent_github/
    │   ├── __init__.py
    │   ├── __main__.py
    │   ├── protocol_bindings/
    │   │   └── a2a_server/
    │   │       ├── agent.py      # Agent implementation
    │   │       └── agent_executor.py
    │   └── graph.py              # LangGraph definition
    └── mcp/
        └── mcp_github/           # MCP server (Go)
            ├── cmd/server/main.go
            └── tools/
```

### 16.3.2 Agent Class Implementation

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

## 16.4 LangGraph Creation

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

## 16.5 A2A Server Integration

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

## 16.6 System Prompt Design

### 16.6.1 Principles

1. **Define Role** — Define who the Agent is
2. **List Capabilities** — Specify what it can do
3. **Limit Scope** — Specify what it cannot do
4. **Provide Examples** — Give usage examples

### 16.6.2 GitHub Agent Example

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

## 16.7 Response Format

### 16.7.1 Pydantic Model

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

## 16.8 Source Code Anchors

| File | Purpose |
|------|---------|
| `utils/a2a_common/base_langgraph_agent.py` | Base class implementation |
| `agents/*/protocol_bindings/a2a_server/agent.py` | Concrete Agent implementation |
| `agents/*/graph.py` | LangGraph definition |

## 16.9 Chapter Summary

- Sub-Agents inherit from `BaseLangGraphAgent` abstract base class
- Directory structure follows a unified pattern
- A2A Server is integrated via `agent_executor.py`
- System prompt clearly defines role, capabilities, and limits
- Response format uses Pydantic models to ensure structure
