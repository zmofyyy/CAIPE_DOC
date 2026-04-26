# Chapter 1: Product Vision and Design Goals

## 1.1 What is CAIPE?

**CAIPE** (Community AI Platform Engineering, pronounced "cape") is an open-source multi-agent AI system (MAS) led by the [CNOE (Cloud Native Operational Excellence)](https://cnoe.io/) forum. It provides platform engineering teams with a way to transition from manual, task-driven processes to more adaptive and automated operations.

CAIPE's core design philosophy: **Let specialists do specialized work**. Instead of building one general-purpose AI that tries to solve everything, CAIPE builds a team of specialized sub-agents, each focused on a specific domain (GitHub, ArgoCD, Jira, etc.), coordinated through standard protocols.

## 1.2 Core Features

### 1.2.1 Multi-Agent Architecture

CAIPE uses the **Supervisor/Subagent pattern**:

| Component | Responsibility | Example |
|-----------|---------------|---------|
| **Supervisor** | Understands user intent, routes to appropriate subagents | Platform Engineer |
| **Subagent** | Executes domain-specific operations | GitHub Agent, ArgoCD Agent, Jira Agent |

### 1.2.2 Dual Deployment Modes

CAIPE supports two completely different deployment architectures:

| Mode | Description | Use Case |
|------|-------------|----------|
| **Single-Node** | All agents run in a single process via MCP stdio | Development, simple deployments |
| **Multi-Node** | Supervisor orchestrates multiple remote agents via A2A | Production, scalable deployments |

### 1.2.3 Rich Tool Integrations

CAIPE integrates with external systems through **MCP (Model Context Protocol)**:

- **GitHub**: Repository management, PR operations, Issue handling
- **ArgoCD**: Application sync, status queries, health checks
- **Jira/Confluence**: Project management, document retrieval
- **PagerDuty**: Alert management, on-call scheduling
- **Slack/Webex**: Team communication, message delivery
- **AWS**: Resource management, cloud operations

### 1.2.4 Knowledge Augmentation (RAG)

Built-in **Retrieval Augmented Generation (RAG)** system supporting:

- Vector search (Milvus)
- Knowledge graphs (Neo4j GraphRAG)
- Multi-source data ingestion (Web, Jira, Slack, Confluence, GitHub)

## 1.3 Comparison with Hermes Agent

| Dimension | Hermes Agent | CAIPE |
|-----------|-------------|-------|
| **Design Goal** | Self-evolving agent, single general-purpose agent | Multi-agent coordination, specialized sub-agents |
| **Tool Ecosystem** | 40+ built-in tools | MCP architecture, extensible toolset |
| **Platform Support** | 15 messaging platforms | Engineering tool integrations (GitHub, ArgoCD, etc.) |
| **Learning Loop** | Self-evolution, Skills auto-improvement | External knowledge base persistence |
| **Code Scale** | ~227K lines Python | ~165K lines Python |
| **License** | MIT | Apache 2.0 |

## 1.4 System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Interface                          │
│                   (Next.js UI / Backstage Plugin)               │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    A2A Protocol Layer                           │
│              (Google Agent-to-Agent Protocol)                   │
└─────────────────────────────────────────────────────────────────┘
                                │
          ┌─────────────────────┴─────────────────────┐
          ▼                                           ▼
┌─────────────────────┐                   ┌─────────────────────┐
│   Supervisor        │                   │   Sub-Agents        │
│   (Platform        │◄──── A2A ────────►│   (GitHub, ArgoCD,   │
│    Engineer)       │   (Streaming)     │    Jira, PagerDuty) │
└─────────────────────┘                   └─────────────────────┘
          │                                           │
          │ MCP (stdio)                               │ MCP (HTTP/stdio)
          ▼                                           ▼
┌─────────────────────┐                   ┌─────────────────────┐
│   RAG Server        │                   │   MCP Servers       │
│   (Knowledge Base)  │                   │   (Go-based)        │
└─────────────────────┘                   └─────────────────────┘
```

## 1.5 Source Code Directory Overview

```
ai_platform_engineering/
├── multi_agents/            # Supervisor core
│   ├── platform_engineer/   # Platform Engineer Agent
│   │   ├── deep_agent.py           # Main agent class (1773 lines)
│   │   ├── graph.py                 # LangGraph state machine
│   │   ├── state.py                 # State definitions
│   │   ├── prompts.py               # Prompt generation
│   │   └── protocol_bindings/       # A2A protocol bindings
│   │       └── a2a/                  # A2A Starlette implementation
│   │           ├── main.py           # A2A server entry
│   │           ├── agent.py          # Agent implementation (2240 lines)
│   │           └── agent_executor.py # Executor
│   └── agent_registry.py     # Agent registry (43100 lines)
├── agents/                   # Sub-agent implementations
│   ├── github/              # GitHub Agent
│   ├── argocd/              # ArgoCD Agent
│   ├── jira/                # Jira Agent
│   ├── slack/               # Slack Agent
│   └── ...                  # Other agents
├── utils/
│   └── a2a_common/          # A2A protocol common library
│       ├── base_langgraph_agent.py   # Base agent class (2485 lines)
│       ├── base_langgraph_agent_executor.py  # A2A executor
│       └── a2a_remote_agent_connect.py       # Remote agent connection
├── knowledge_bases/         # RAG knowledge base system
│   └── rag/
│       ├── server/          # RAG REST API
│       ├── ingestors/       # Data ingestors
│       └── common/          # Common components
├── mcp/                     # MCP servers (Go implementation)
│   ├── mcp_github/
│   ├── mcp_argocd/
│   ├── mcp_jira/
│   └── ...
└── skills_middleware/       # Skills middleware
```

## 1.6 Version Information

| Metric | Value |
|--------|-------|
| **Version** | v0.3.x (latest) |
| **Languages** | Python 3.13+, Go 1.21+ |
| **Code Size** | ~165K lines Python |
| **Core Files** | `deep_agent.py` (1773 lines), `base_langgraph_agent.py` (2485 lines) |
| **Agent Count** | 12+ platform agents |
| **MCP Servers** | 10+ Go implementations |
| **License** | Apache 2.0 |

## 1.7 Reading Suggestions

- **Quick Overview**: Read Chapter 3 (Ten-Minute Mental Model) first to build a global map
- **Deep Dive**: Then read Chapter 4 (Deep Agent) and Chapters 9-11 (A2A Protocol)
- **Part-based Reading**: Each part is relatively independent, choose based on interest
- **Source Code Reference**: Each chapter includes source code anchors, clone the repo and read alongside

## 1.8 Source Code Anchors

Source files referenced in this chapter:

| File | Purpose |
|------|---------|
| `multi_agents/platform_engineer/deep_agent.py` | Platform Engineer main class |
| `multi_agents/platform_engineer/graph.py` | LangGraph construction |
| `multi_agents/agent_registry.py` | Agent registry |
