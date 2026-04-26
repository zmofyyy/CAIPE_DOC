# 第 20 章：RAG Server

## 20.1 概述

RAG Server 是 CAIPE 的知识库后端服务，提供文档摄取和语义搜索能力。

## 20.2 架构概览

```
┌─────────────────────────────────────────────────────────────┐
│                        RAG Server (Port 9446)               │
├─────────────────────────────────────────────────────────────┤
│  REST API Layer                                             │
│  ├── POST /v1/datasources     — 添加数据源                 │
│  ├── GET  /v1/search          — 语义搜索                   │
│  ├── GET  /v1/documents/{id}  — 获取文档                   │
│  └── GET  /v1/datasources     — 列出数据源                 │
├─────────────────────────────────────────────────────────────┤
│  Query Service                                             │
│  ├── Vector Search (Milvus)                                │
│  ├── Graph Search (Neo4j)                                   │
│  └── Reranking                                              │
├─────────────────────────────────────────────────────────────┤
│  Storage Layer                                             │
│  ├── Milvus (Vector DB)                                    │
│  ├── Neo4j (Graph DB)                                      │
│  └── Redis (Cache/Queue)                                   │
└─────────────────────────────────────────────────────────────┘
```

## 20.3 REST API

### 20.3.1 添加数据源

```bash
# POST /v1/datasources
curl -X POST http://localhost:9446/v1/datasources \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://docs.example.com",
    "type": "web"
  }'
```

### 20.3.2 搜索

```bash
# GET /v1/search?q=how+to+deploy
curl "http://localhost:9446/v1/search?q=how%20to%20deploy"
```

响应：

```json
{
  "results": [
    {
      "id": "doc-123",
      "content": "To deploy an application...",
      "metadata": {
        "source": "https://docs.example.com/deploy",
        "score": 0.92
      }
    }
  ]
}
```

## 20.4 Query Service

### 20.4.1 搜索流程

```python
# knowledge_bases/rag/server/src/server/query_service.py

class QueryService:
    async def search(self, query: str, limit: int = 10) -> List[SearchResult]:
        # 1. 生成查询向量
        query_embedding = await self.embedding_service.encode(query)

        # 2. 向量搜索
        vector_results = await self.milvus.search(
            collection="documents",
            query_vector=query_embedding,
            limit=limit
        )

        # 3. 获取文档
        docs = await self.get_documents(vector_results)

        # 4. 重排序（如启用）
        if self.reranker:
            docs = await self.reranker.rerank(query, docs)

        return docs
```

## 20.5 摄取流程

### 20.5.1 Web 摄取

```python
# knowledge_bases/rag/ingestors/src/ingestors/webloader/ingestor.py

class WebIngestor:
    async def ingest(self, url: str) -> List[Document]:
        # 1. 抓取页面
        html = await self.fetcher.fetch(url)

        # 2. 解析内容
        parser = self.parser_registry.get_parser(url)
        content = parser.parse(html)

        # 3. 分块
        chunks = self.chunker.chunk(content)

        # 4. 生成嵌入
        embeddings = await self.embedding_service.encode(chunks)

        # 5. 存储
        await self.store_documents(chunks, embeddings)

        return chunks
```

## 20.6 MCP 工具

### 20.6.1 search 工具

```python
# rag_tools.py

class SearchTool:
    """RAG search tool for querying knowledge base."""

    name = "search"
    description = "Search the knowledge base for relevant information"

    async def invoke(self, query: str) -> str:
        results = await query_service.search(query, limit=5)
        return format_results(results)
```

### 20.6.2 fetch_document 工具

```python
class FetchDocumentTool:
    """Fetch full document from knowledge base."""

    name = "fetch_document"
    description = "Retrieve full document by ID"

    async def invoke(self, document_id: str) -> str:
        doc = await query_service.get_document(document_id)
        return doc.content
```

## 20.7 配置

### 20.7.1 环境变量

```bash
# RAG Server
RAG_SERVER_URL=http://localhost:9446
ENABLE_RAG=true

# Milvus
MILVUS_HOST=localhost
MILVUS_PORT=19530

# Neo4j
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=password

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
```

## 20.8 源码锚点

| 文件 | 用途 |
|------|------|
| `knowledge_bases/rag/server/src/server/restapi.py` | REST API |
| `knowledge_bases/rag/server/src/server/query_service.py` | 查询服务 |
| `multi_agents/platform_engineer/rag_tools.py` | RAG 工具 |

## 20.9 本章小结

- RAG Server 提供知识库的 REST API
- 支持向量搜索和图搜索
- MCP 工具暴露 `search` 和 `fetch_document`
- 配置通过环境变量控制
- 支持 Milvus、Neo4j、Redis 存储
