# 附录 B：配置参考

## B.1 环境变量

### B.1.1 Supervisor 配置

| 变量 | 默认值 | 描述 |
|------|--------|------|
| `DISTRIBUTED_AGENTS` | 空 | 空=单节点, `all`=全分布式, `argocd,github`=混合 |
| `ENABLE_MIDDLEWARE` | `true` | 启用中间件 |
| `ENABLE_RAG` | `false` | 启用 RAG |
| `RAG_SERVER_URL` | `http://localhost:9446` | RAG 服务器地址 |
| `MONGODB_URI` | `mongodb://localhost:27017` | MongoDB 连接字符串 |
| `USE_STRUCTURED_RESPONSE` | `true` | 使用结构化响应 |

### B.1.2 中间件开关

| 变量 | 默认值 | 描述 |
|------|--------|------|
| `ENABLE_DETERMINISTIC_MIDDLEWARE` | `true` | 确定性任务中间件 |
| `ENABLE_SELF_SERVICE_MIDDLEWARE` | `true` | 自助服务中间件 |
| `ENABLE_POLICY_MIDDLEWARE` | `true` | 策略中间件 |
| `ENABLE_SKILLS_MIDDLEWARE` | `true` | Skills 中间件 |
| `ENABLE_FILE_ARG_MIDDLEWARE` | `true` | 文件参数中间件 |

### B.1.3 MCP 配置

| 变量 | 默认值 | 描述 |
|------|--------|------|
| `MCP_<AGENT>_MODE` | `stdio` | MCP 传输模式 (`stdio` 或 `http`) |
| `MCP_<AGENT>_URL` | 本地 | HTTP 模式下的 MCP 服务器地址 |
| `<AGENT>_MCP_SERVER_PATH` | - | MCP 服务器路径 |

### B.1.4 LLM 配置

| 变量 | 默认值 | 描述 |
|------|--------|------|
| `LLM_PROVIDER` | `azure-openai` | LLM 提供商 |
| `OPENAI_API_KEY` | - | OpenAI API Key |
| `AZURE_OPENAI_ENDPOINT` | - | Azure OpenAI 端点 |
| `ANTHROPIC_API_KEY` | - | Anthropic API Key |

### B.1.5 RAG 配置

| 变量 | 默认值 | 描述 |
|------|--------|------|
| `MILVUS_HOST` | `localhost` | Milvus 主机 |
| `MILVUS_PORT` | `19530` | Milvus 端口 |
| `NEO4J_URI` | `bolt://localhost:7687` | Neo4j URI |
| `NEO4J_USER` | `neo4j` | Neo4j 用户 |
| `NEO4J_PASSWORD` | - | Neo4j 密码 |
| `REDIS_HOST` | `localhost` | Redis 主机 |
| `REDIS_PORT` | `6379` | Redis 端口 |

## B.2 YAML 配置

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

| Profile | 服务 | 描述 |
|---------|------|------|
| `caipe-supervisor` | Supervisor | 核心编排器 |
| `caipe-ui` | Next.js UI | Web 界面 |
| `caipe-mongodb` | MongoDB | 会话存储 |
| `rag` | RAG Server + Milvus | 知识库 (向量) |
| `graph_rag` | RAG + Neo4j | 知识库 (图) |
| `tracing` | Langfuse | 可观测性 |

## B.4 Helm Values

### B.4.1 基础配置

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

### B.4.2 资源限制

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

### B.4.3 健康检查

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

## B.5 A2A 端点

| 端点 | 方法 | 描述 |
|------|------|------|
| `/.well-known/agent-card.json` | GET | 获取 Agent Card |
| `/tasks/send` | POST | 同步任务发送 |
| `/tasks/send-streaming` | POST | 流式任务发送 |
| `/health` | GET | 健康检查 |

## B.6 RAG API

| 端点 | 方法 | 描述 |
|------|------|------|
| `/v1/datasources` | POST | 添加数据源 |
| `/v1/datasources` | GET | 列出数据源 |
| `/v1/search` | GET | 搜索 |
| `/v1/documents/{id}` | GET | 获取文档 |
