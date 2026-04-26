# Chapter 20: RAG Server

## 20.1 Overview

RAG Server is the knowledge base backend service for CAIPE, providing document ingestion and semantic search capabilities.

## 20.2 Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        RAG Server (Port 9446)               │
├─────────────────────────────────────────────────────────────┤
│  REST API Layer                                             │
│  ├── POST /v1/datasources     — Add data source              │
│  ├── GET  /v1/search          — Semantic search              │
│  ├── GET  /v1/documents/{id}  — Get document                 │
│  └── GET  /v1/datasources     — List data sources            │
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

### 20.3.1 Add Data Source

```bash
# POST /v1/datasources
curl -X POST http://localhost:9446/v1/datasources \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://docs.example.com",
    "type": "web"
  }'
```

### 20.3.2 Search

```bash
# GET /v1/search?q=how+to+deploy
curl "http://localhost:9446/v1/search?q=how%20to%20deploy"
```

Response:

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

### 20.4.1 Search Flow

```python
# knowledge_bases/rag/server/src/server/query_service.py

class QueryService:
    async def search(self, query: str, limit: int = 10) -> List[SearchResult]:
        # 1. Generate query vector
        query_embedding = await self.embedding_service.encode(query)

        # 2. Vector search
        vector_results = await self.milvus.search(
            collection="documents",
            query_vector=query_embedding,
            limit=limit
        )

        # 3. Get documents
        docs = await self.get_documents(vector_results)

        # 4. Rerank (if enabled)
        if self.reranker:
            docs = await self.reranker.rerank(query, docs)

        return docs
```

## 20.5 Ingestion Flow

### 20.5.1 Web Ingestion

```python
# knowledge_bases/rag/ingestors/src/ingestors/webloader/ingestor.py

class WebIngestor:
    async def ingest(self, url: str) -> List[Document]:
        # 1. Fetch page
        html = await self.fetcher.fetch(url)

        # 2. Parse content
        parser = self.parser_registry.get_parser(url)
        content = parser.parse(html)

        # 3. Chunk
        chunks = self.chunker.chunk(content)

        # 4. Generate embeddings
        embeddings = await self.embedding_service.encode(chunks)

        # 5. Store
        await self.store_documents(chunks, embeddings)

        return chunks
```

## 20.6 MCP Tools

### 20.6.1 search tool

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

### 20.6.2 fetch_document tool

```python
class FetchDocumentTool:
    """Fetch full document from knowledge base."""

    name = "fetch_document"
    description = "Retrieve full document by ID"

    async def invoke(self, document_id: str) -> str:
        doc = await query_service.get_document(document_id)
        return doc.content
```

## 20.7 Configuration

### 20.7.1 Environment Variables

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

## 20.8 Source Code Anchors

| File | Purpose |
|------|---------|
| `knowledge_bases/rag/server/src/server/restapi.py` | REST API |
| `knowledge_bases/rag/server/src/server/query_service.py` | Query service |
| `multi_agents/platform_engineer/rag_tools.py` | RAG tools |

## 20.9 Chapter Summary

- RAG Server provides REST API for knowledge base
- Supports vector search and graph search
- MCP tools expose `search` and `fetch_document`
- Configuration via environment variables
- Supports Milvus, Neo4j, Redis storage
