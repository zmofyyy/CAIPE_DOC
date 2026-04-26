# Chapter 26: Deployment

## 26.1 Overview

CAIPE supports multiple deployment methods: Docker Compose (development and testing) and Helm (production Kubernetes).

## 26.2 Docker Compose Deployment

### 26.2.1 Development Mode

```bash
# Clone repository
git clone https://github.com/cnoe-io/ai-platform-engineering.git
cd ai-platform-engineering

# Copy environment variables
cp .env.example .env
# Edit .env and fill in API keys

# Start all services
docker compose -f docker-compose.dev.yaml --profile caipe-ui up
```

### 26.2.2 Configuration File

```yaml
# docker-compose.dev.yaml (excerpt)
services:
  caipe-supervisor:
    build: .
    profiles: ["caipe-supervisor"]
    environment:
      - DISTRIBUTED_AGENTS=${DISTRIBUTED_AGENTS:-}
      - RAG_SERVER_URL=http://rag-server:9446
      - MONGODB_URI=mongodb://caipe-mongodb:27017
    ports:
      - "8000:8000"

  caipe-mongodb:
    image: mongo:7
    profiles: ["caipe-mongodb"]

  caipe-ui:
    build: ./ui
    profiles: ["caipe-ui"]
    ports:
      - "3001:3000"
```

### 26.2.3 Single-Node Mode

```bash
# Single node (all Agents in same container)
docker compose -f docker-compose.single-node.yaml --profile caipe-ui up
```

## 26.3 Kubernetes Helm Deployment

### 26.3.1 Install Helm Chart

```bash
# Add Helm repository
helm repo add cncf https://cnoe-io.github.io/helm-charts
helm repo update

# Install
helm install caipe cncf/ai-platform-engineering \
  --set tags.caipe-ui=true \
  --set caipe-ui.env.NEXT_PUBLIC_A2A_BASE_URL=https://caipe.example.com
```

### 26.3.2 values.yaml

```yaml
# values.yaml
global:
  deploymentMode: multi-node  # single-node or multi-node

tags:
  caipe-ui: true
  caipe-mongodb: true
  rag: false
  tracing: false

caipe-supervisor:
  replicaCount: 2
  env:
    DISTRIBUTED_AGENTS: "all"
    ENABLE_RAG: "true"

caipe-ui:
  env:
    NEXT_PUBLIC_A2A_BASE_URL: "https://caipe.example.com"
```

## 26.4 Profiles Overview

| Profile | Services | Purpose |
|---------|---------|---------|
| `caipe-supervisor` | Supervisor Agent | Core orchestrator |
| `caipe-mongodb` | MongoDB | Session storage |
| `caipe-ui` | Next.js UI | Web interface |
| `rag` | RAG Server + Milvus | Knowledge base |
| `graph_rag` | RAG + Neo4j | Knowledge graph |
| `tracing` | Langfuse | Observability |

## 26.5 Environment Variables

### 26.5.1 Supervisor

```bash
# Agent configuration
DISTRIBUTED_AGENTS=              # Empty=single-node, all=full distributed, github,argocd=hybrid
ENABLE_MIDDLEWARE=true
ENABLE_RAG=false
RAG_SERVER_URL=http://rag-server:9446

# LLM configuration
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-xxx
```

### 26.5.2 Database

```bash
# MongoDB
MONGODB_URI=mongodb://user:pass@host:27017
MONGODB_DATABASE=caipe

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
```

## 26.6 Resource Requests

### 26.6.1 Recommended Configuration

```yaml
# Supervisor
resources:
  requests:
    memory: "2Gi"
    cpu: "1000m"
  limits:
    memory: "4Gi"
    cpu: "2000m"

# MongoDB
resources:
  requests:
    memory: "1Gi"
    cpu: "500m"
  limits:
    memory: "2Gi"
    cpu: "1000m"
```

## 26.7 High Availability

### 26.7.1 Multi-Replica Deployment

```yaml
# values.yaml
caipe-supervisor:
  replicaCount: 3

caipe-mongodb:
  replicaSet: rs0
```

### 26.7.2 Health Checks

```yaml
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

## 26.8 Source Code Anchors

| File | Purpose |
|------|---------|
| `docker-compose.dev.yaml` | Development environment configuration |
| `docker-compose.single-node.yaml` | Single-node configuration |
| `charts/` | Helm Chart |

## 26.9 Chapter Summary

- Docker Compose is suitable for development and testing
- Helm Chart is suitable for production Kubernetes
- Profiles control which components are enabled
- Multi-replica deployment supports high availability
- Environment variables control all configuration
