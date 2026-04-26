# 第 26 章：Deployment 部署

## 26.1 概述

CAIPE 支持多种部署方式：Docker Compose（开发和测试）和 Helm（生产 Kubernetes）。

## 26.2 Docker Compose 部署

### 26.2.1 开发模式

```bash
# 克隆仓库
git clone https://github.com/cnoe-io/ai-platform-engineering.git
cd ai-platform-engineering

# 复制环境变量
cp .env.example .env
# 编辑 .env 填入 API keys

# 启动所有服务
docker compose -f docker-compose.dev.yaml --profile caipe-ui up
```

### 26.2.2 配置文件

```yaml
# docker-compose.dev.yaml (节选)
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

### 26.2.3 单节点模式

```bash
# 单节点（所有 Agent 在同一容器）
docker compose -f docker-compose.single-node.yaml --profile caipe-ui up
```

## 26.3 Kubernetes Helm 部署

### 26.3.1 安装 Helm Chart

```bash
# 添加 Helm 仓库
helm repo add cncf https://cnoe-io.github.io/helm-charts
helm repo update

# 安装
helm install caipe cncf/ai-platform-engineering \
  --set tags.caipe-ui=true \
  --set caipe-ui.env.NEXT_PUBLIC_A2A_BASE_URL=https://caipe.example.com
```

### 26.3.2 values.yaml

```yaml
# values.yaml
global:
  deploymentMode: multi-node  # single-node 或 multi-node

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

## 26.4 Profiles 概览

| Profile | 服务 | 用途 |
|---------|------|------|
| `caipe-supervisor` | Supervisor Agent | 核心编排器 |
| `caipe-mongodb` | MongoDB | 会话存储 |
| `caipe-ui` | Next.js UI | Web 界面 |
| `rag` | RAG Server + Milvus | 知识库 |
| `graph_rag` | RAG + Neo4j | 知识图谱 |
| `tracing` | Langfuse | 可观测性 |

## 26.5 环境变量

### 26.5.1 Supervisor

```bash
# Agent 配置
DISTRIBUTED_AGENTS=              # 空=单节点, all=全分布式, github,argocd=混合
ENABLE_MIDDLEWARE=true
ENABLE_RAG=false
RAG_SERVER_URL=http://rag-server:9446

# LLM 配置
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-xxx
```

### 26.5.2 数据库

```bash
# MongoDB
MONGODB_URI=mongodb://user:pass@host:27017
MONGODB_DATABASE=caipe

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
```

## 26.6 资源请求

### 26.6.1 推荐配置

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

## 26.7 高可用

### 26.7.1 多副本部署

```yaml
# values.yaml
caipe-supervisor:
  replicaCount: 3

caipe-mongodb:
  replicaSet: rs0
```

### 26.7.2 健康检查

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

## 26.8 源码锚点

| 文件 | 用途 |
|------|------|
| `docker-compose.dev.yaml` | 开发环境配置 |
| `docker-compose.single-node.yaml` | 单节点配置 |
| `charts/` | Helm Chart |

## 26.9 本章小结

- Docker Compose 适合开发和测试
- Helm Chart 适合生产 Kubernetes
- Profile 控制启用哪些组件
- 多副本部署支持高可用
- 环境变量控制所有配置
