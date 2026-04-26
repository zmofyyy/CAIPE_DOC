# Appendix B: Configuration Reference

## B.1 Environment Variables

### B.1.1 Supervisor Configuration

| Variable | Default Value | Description |
|----------|---------------|-------------|
| `DISTRIBUTED_AGENTS` | empty | empty=single-node, `all`=fully distributed, `argocd,github`=hybrid |
| `ENABLE_MIDDLEWARE` | `true` | Enable middleware |
| `ENABLE_RAG` | `false` | Enable RAG |
| `RAG_SERVER_URL` | `http://localhost:9446` | RAG server address |
| `MONGODB_URI` | `mongodb://localhost:27017` | MongoDB connection string |
| `USE_STRUCTURED_RESPONSE` | `true` | Use structured response |

### B.1.2 Middleware Switches

| Variable | Default Value | Description |
|----------|---------------|-------------|
| `ENABLE_DETERMINISTIC_MIDDLEWARE` | `true` | Deterministic task middleware |
| `ENABLE_SELF_SERVICE_MIDDLEWARE` | `true` | Self-service middleware |
| `ENABLE_POLICY_MIDDLEWARE` | `true` | Policy middleware |
| `ENABLE_SKILLS_MIDDLEWARE` | `true` | Skills middleware |
| `ENABLE_FILE_ARG_MIDDLEWARE` | `true` | File argument middleware |

### B.1.3 MCP Configuration

| Variable | Default Value | Description |
|----------|---------------|-------------|
| `MCP_<AGENT>_MODE` | `stdio` | MCP transport mode (`stdio` or `http`) |
| `MCP_<AGENT>_URL` | local | MCP server address in HTTP mode |
| `<AGENT>_MCP_SERVER_PATH` | - | MCP server path |

### B.1.4 LLM Configuration

| Variable | Default Value | Description |
|----------|---------------|-------------|
| `LLM_PROVIDER` | `azure-openai` | LLM provider |
| `OPENAI_API_KEY` | - | OpenAI API Key |
| `AZURE_OPENAI_ENDPOINT` | - | Azure OpenAI endpoint |
| `ANTHROPIC_API_KEY` | - | Anthropic API Key |

### B.1.5 RAG Configuration

| Variable | Default Value | Description |
|----------|---------------|-------------|
| `MILVUS_HOST` | `localhost` | Milvus host |
| `MILVUS_PORT` | `19530` | Milvus port |
| `NEO4J_URI` | `bolt://localhost:7687` | Neo4j URI |
| `NEO4J_USER` | `neo4j` | Neo4j user |
| `NEO4J_PASSWORD` | - | Neo4j password |
| `REDIS_HOST` | `localhost` | Redis host |
| `REDIS_PORT` | `6379` | Redis port |

## B.2 YAML Configuration

### B.2.1 prompt_config.yaml

```yaml
agent_name: "AI Platform Engineer"
agent_description: "..."

system_prompt_template: |
  You are {agent_name}. {rag_instructions}
  {tool_instructions}
  {final_answer_instructions}

agent_prompts:
  github:
    system_prompt: "You are a GitHub expert..."

agent_skill_examples:
  general:
    - "How do I create a GitHub issue?"
  github:
    - "Create a PR for the main branch"
```

### B.2.2 task_config.yaml

```yaml
tasks:
  - name: "github-onboarding"
    description: "Complete GitHub onboarding"
    steps:
      - agent: "github"
        action: "create-repo"
        input:
          name: "{user.repo_name}"
```

### B.2.3 policy.lp

```prolog
allowed(Agent, Action) :-
    user_role(User, Role),
    role_permission(Role, Action).

user_role(user@example.com, engineer).
role_permission(engineer, github_read).
role_permission(engineer, github_write).
```

## B.3 Docker Compose Profiles

| Profile | Services | Description |
|---------|----------|-------------|
| `caipe-supervisor` | Supervisor | Core orchestrator |
| `caipe-ui` | Next.js UI | Web interface |
| `caipe-mongodb` | MongoDB | Session storage |
| `rag` | RAG Server + Milvus | Knowledge base (vector) |
| `graph_rag` | RAG + Neo4j | Knowledge base (graph) |
| `tracing` | Langfuse | Observability |

## B.4 Helm Values

### B.4.1 Basic Configuration

```yaml
global:
  deploymentMode: multi-node

tags:
  caipe-ui: true
  caipe-mongodb: true
  rag: false

image:
  repository: ghcr.io/cnoe-io/ai-platform-engineering
  tag: latest
  pullPolicy: IfNotPresent

caipe-supervisor:
  replicaCount: 1
  service:
    type: ClusterIP
    port: 8000

caipe-ui:
  replicaCount: 1
  service:
    type: LoadBalancer
    port: 3000
  env:
    NEXT_PUBLIC_A2A_BASE_URL: "http://caipe-supervisor:8000"
```

### B.4.2 Resource Limits

```yaml
caipe-supervisor:
  resources:
    requests:
      memory: "2Gi"
      cpu: "1000m"
    limits:
      memory: "4Gi"
      cpu: "2000m"

caipe-mongodb:
  resources:
    requests:
      memory: "1Gi"
      cpu: "500m"
    limits:
      memory: "2Gi"
      cpu: "1000m"
```

### B.4.3 Health Checks

```yaml
caipe-supervisor:
  livenessProbe:
    httpGet:
      path: /health
      port: 8000
    initialDelaySeconds: 30
    periodSeconds: 10

  readinessProbe:
    httpGet:
      path: /ready
      port: 8000
    initialDelaySeconds: 5
    periodSeconds: 5
```

## B.5 A2A Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/.well-known/agent-card.json` | GET | Get Agent Card |
| `/tasks/send` | POST | Sync task sending |
| `/tasks/send-streaming` | POST | Streaming task sending |
| `/health` | GET | Health check |

## B.6 RAG API

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/v1/datasources` | POST | Add data source |
| `/v1/datasources` | GET | List data sources |
| `/v1/search` | GET | Search |
| `/v1/documents/{id}` | GET | Get document |
