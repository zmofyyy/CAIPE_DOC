# Chapter 23: Vector Storage

## 23.1 Overview

Vector storage is the core of the RAG knowledge base, responsible for storing and retrieving document embeddings.

## 23.2 Milvus Vector Database

### 23.2.1 Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Milvus                                  │
├─────────────────────────────────────────────────────────────┤
│  Collections                                                 │
│  ├── documents                                              │
│  │   ├── id: string (Primary Key)                          │
│  │   ├── embedding: float[MAX_DIM] (Vector Field)          │
│  │   ├── content: string                                    │
│  │   └── metadata: json                                     │
│  └── chunks                                                 │
│      ├── id: string                                         │
│      ├── embedding: float[MAX_DIM]                          │
│      └── content: string                                     │
├─────────────────────────────────────────────────────────────┤
│  Indexes                                                    │
│  └── IVF_FLAT / HNSW / DISKANN                            │
└─────────────────────────────────────────────────────────────┘
```

### 23.2.2 Collection Schema

```python
# Milvus Collection definition
collection_schema = {
    "fields": [
        {"name": "id", "type": "string", "is_primary": True},
        {"name": "embedding", "type": "float", "dim": 1536},
        {"name": "content", "type": "string"},
        {"name": "metadata", "type": "json"}
    ],
    "index_params": {
        "metric_type": "IP",  # Inner Product (for cosine)
        "index_type": "IVF_FLAT",
        "params": {"nlist": 128}
    }
}
```

## 23.3 Embedding Service

### 23.3.1 Embedding Models

```python
# knowledge_bases/rag/common/src/common/embeddings/factory.py

class EmbeddingsFactory:
    """Factory for creating embedding models."""

    @staticmethod
    def create(provider: str, model: str = None) -> Embeddings:
        if provider == "openai":
            return OpenAIEmbeddings(model=model or "text-embedding-3-small")
        elif provider == "azure":
            return AzureOpenAIEmbeddings(...)
        elif provider == "local":
            return LocalEmbeddings(model=model or "bert-base")
        else:
            raise ValueError(f"Unknown provider: {provider}")
```

### 23.3.2 Batch Processing

```python
async def encode_batch(self, texts: List[str]) -> List[List[float]]:
    """Encode texts in batches to handle large volumes."""

    embeddings = []
    batch_size = 100

    for i in range(0, len(texts), batch_size):
        batch = texts[i:i + batch_size]
        batch_embeddings = await self.embedding_model.aembed_documents(batch)
        embeddings.extend(batch_embeddings)

    return embeddings
```

## 23.4 Search Operations

### 23.4.1 Vector Search

```python
async def vector_search(
    self,
    query: str,
    collection: str = "documents",
    limit: int = 10
) -> List[SearchResult]:
    # 1. Generate query vector
    query_embedding = await self.embedding_service.encode(query)

    # 2. Search
    results = await self.milvus.search(
        collection_name=collection,
        query_vectors=[query_embedding],
        top_k=limit,
        output_fields=["id", "content", "metadata"]
    )

    # 3. Format
    return [
        SearchResult(
            id=r["id"],
            content=r["entity"]["content"],
            score=r["score"],
            metadata=r["entity"]["metadata"]
        )
        for r in results[0]
    ]
```

### 23.4.2 Hybrid Search

```python
async def hybrid_search(
    self,
    query: str,
    limit: int = 10,
    alpha: float = 0.7  # vector weight
) -> List[SearchResult]:
    # 1. Vector search
    vector_results = await self.vector_search(query, limit * 2)

    # 2. BM25 search
    bm25_results = await self.bm25_search(query, limit * 2)

    # 3. RRF fusion
    fused = self.rrf_fusion(
        [vector_results, bm25_results],
        k=60,
        weights=[alpha, 1 - alpha]
    )

    return fused[:limit]

def rrf_fusion(self, result_lists: List[List], k: int = 60, weights: List[float] = None) -> List:
    """Reciprocal Rank Fusion."""

    scores = {}
    for results, weight in zip(result_lists, weights or [1] * len(result_lists)):
        for rank, result in enumerate(results):
            doc_id = result.id
            score = weight * (1 / (k + rank + 1))
            scores[doc_id] = scores.get(doc_id, 0) + score

    return sorted(scores.items(), key=lambda x: x[1], reverse=True)
```

## 23.5 Storage Operations

### 23.5.1 Insert

```python
async def insert_documents(
    self,
    documents: List[Document],
    collection: str = "documents"
) -> List[str]:
    # 1. Generate embeddings
    contents = [doc.content for doc in documents]
    embeddings = await self.embedding_service.encode_batch(contents)

    # 2. Prepare data
    entities = [
        {
            "id": doc.id,
            "embedding": embedding,
            "content": doc.content,
            "metadata": doc.metadata
        }
        for doc, embedding in zip(documents, embeddings)
    ]

    # 3. Insert
    await self.milvus.insert(collection_name=collection, entities=entities)

    return [doc.id for doc in documents]
```

### 23.5.2 Delete

```python
async def delete_documents(
    self,
    ids: List[str],
    collection: str = "documents"
) -> int:
    """Delete documents by ID."""

    result = await self.milvus.delete(
        collection_name=collection,
        filter=f"id in {ids}"
    )

    return result.deleted_count
```

## 23.6 Redis Cache

### 23.6.1 Cache Strategy

```python
# Redis used for caching hot query results
cache_config = {
    "ttl": 3600,  # 1 hour
    "max_size": 10000
}

async def get_cached_search(self, query: str) -> Optional[List[SearchResult]]:
    key = f"search:{hash(query)}"
    cached = await self.redis.get(key)
    if cached:
        return json.loads(cached)
    return None

async def cache_search_results(self, query: str, results: List[SearchResult]):
    key = f"search:{hash(query)}"
    await self.redis.setex(
        key,
        self.cache_config["ttl"],
        json.dumps(results)
    )
```

## 23.7 Configuration

### 23.7.1 Environment Variables

```bash
# Milvus
MILVUS_HOST=localhost
MILVUS_PORT=19530
MILVUS_COLLECTION=documents

# Embeddings
EMBEDDING_PROVIDER=openai
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_DIM=1536

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB=0
```

## 23.8 Source Code Anchors

| File | Purpose |
|------|---------|
| `knowledge_bases/rag/common/src/common/embeddings/` | Embedding service |
| `knowledge_bases/rag/common/src/common/vector_db/` | Milvus client |

## 23.9 Chapter Summary

- Milvus is the primary vector storage engine
- Embedding models support OpenAI, Azure, local models
- Hybrid search combines vector and BM25
- RRF fusion merges multiple search results
- Redis used for caching hot queries
