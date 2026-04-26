# 第 22 章：GraphRAG 图检索

## 22.1 概述

GraphRAG 利用知识图谱增强检索能力，将向量搜索与图关系结合。

## 22.2 架构

```
┌─────────────────────────────────────────────────────────────┐
│                      Query Flow                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Query ──► Vector Search ──► Initial Results                │
│              │                                              │
│              ▼                                              │
│         Graph Expansion ──► Related Entities                  │
│              │                                              │
│              ▼                                              │
│         Merge & Rerank ──► Final Results                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## 22.3 Neo4j 图数据库

### 22.3.1 Schema

```cypher
// 节点类型
(:Document)
(:Chunk)
(:Entity)
(:Relationship)
(:Datasource)

// 关系类型
(:Document)-[:HAS_CHUNK]->(:Chunk)
(:Chunk)-[:EMBEDDING]->(:Vector)
(:Entity)-[:RELATES_TO]->(:Entity)
(:Chunk)-[:MENTIONS]->(:Entity)
(:Datasource)-[:CONTAINS]->(:Document)
```

### 22.3.2 存储文档

```python
# knowledge_bases/rag/common/src/common/graph_db/neo4j/graph_db.py

async def store_document(self, doc: Document, chunks: List[Chunk]):
    # 1. 创建文档节点
    await self.run("""
        CREATE (d:Document {
            id: $id,
            title: $title,
            url: $url,
            datasource: $datasource
        })
    """, id=doc.id, title=doc.title, url=doc.url, datasource=doc.datasource)

    # 2. 创建 Chunk 节点
    for chunk in chunks:
        await self.run("""
            MATCH (d:Document {id: $doc_id})
            CREATE (c:Chunk {
                id: $chunk_id,
                content: $content
            })
            CREATE (d)-[:HAS_CHUNK]->(c)
        """, doc_id=doc.id, chunk_id=chunk.id, content=chunk.content)
```

## 22.4 实体提取

### 22.4.1 LLM 提取

```python
# knowledge_bases/rag/agent_ontology/entity_extractor.py

async def extract_entities(self, text: str) -> List[Entity]:
    """Extract entities from text using LLM."""

    prompt = f"""Extract entities from the following text.

Text: {text}

Return a JSON array of entities with:
- name: entity name
- type: entity type (person, organization, location, technology, concept)
- description: brief description

JSON:"""

    response = await self.llm.generate(prompt)
    entities = json.loads(response)

    return [Entity(**e) for e in entities]
```

### 22.4.2 关系发现

```python
async def discover_relationships(self, entities: List[Entity]) -> List[Relationship]:
    """Discover relationships between entities."""

    prompt = f"""Find relationships between these entities.

Entities: {json.dumps([e.dict() for e in entities])}

Return a JSON array of relationships with:
- source: source entity name
- target: target entity name
- type: relationship type
- confidence: confidence score (0-1)

JSON:"""

    response = await self.llm.generate(prompt)
    return [Relationship(**r) for r in json.loads(response)]
```

## 22.5 GraphRAG 查询

### 22.5.1 查询流程

```python
async def graphrag_search(self, query: str, limit: int = 10) -> List[Result]:
    # 1. 提取查询中的实体
    query_entities = await self.entity_extractor.extract(query)

    # 2. 向量搜索初始结果
    vector_results = await self.vector_search(query, limit * 2)

    # 3. 图扩展：获取相关实体
    related_entities = set()
    for entity in query_entities:
        neighbors = await self.graph.get_neighbors(entity.name)
        related_entities.update(neighbors)

    # 4. 获取相关文档
    related_chunks = await self.graph.get_chunks_for_entities(related_entities)

    # 5. 合并和排序
    merged = self.merge_results(vector_results, related_chunks)

    return merged[:limit]
```

### 22.5.2 图查询示例

```cypher
// 查找与 "Kubernetes" 相关的所有文档
MATCH (e:Entity {name: "Kubernetes"})
      -[:RELATES_TO*1..2]->(related:Entity)
      <-[:MENTIONS]-(c:Chunk)
      <-[:HAS_CHUNK]-(d:Document)
RETURN DISTINCT d, c
ORDER BY size((c)-[:MENTIONS]->()) DESC
LIMIT 10
```

## 22.6 Agent Ontology

### 22.6.1 自动ontology发现

```python
# knowledge_bases/rag/agent_ontology/ontology_agent.py

class OntologyAgent:
    """Agent for autonomous entity and relationship discovery."""

    async def analyze_corpus(self, documents: List[Document]):
        """Analyze corpus and discover ontology."""

        # 1. 收集所有实体
        all_entities = []
        for doc in documents:
            entities = await self.entity_extractor.extract(doc.content)
            all_entities.extend(entities)

        # 2. 去重和聚类
        clusters = self.cluster_entities(all_entities)

        # 3. 发现关系
        for cluster in clusters:
            relationships = await self.discover_relationships(cluster.entities)
            await self.graph.store_relationships(relationships)

        # 4. 更新 schema
        await self.update_schema(clusters)
```

## 22.7 配置

### 22.7.1 环境变量

```bash
# Neo4j
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=password
NEO4J_DATABASE=neo4j

# GraphRAG
ENABLE_GRAPHRAG=true
GRAPHRAG_MIN_CONFIDENCE=0.7
```

## 22.8 BM25 搜索

### 22.8.1 关键词搜索

```python
async def bm25_search(self, query: str, limit: int = 10) -> List[Result]:
    """BM25 keyword search complement to vector search."""

    # 使用 Milvus 的 BM25 或外部服务
    results = await self.search_client.bm25(
        collection="chunks",
        query=query,
        limit=limit
    )

    return results
```

## 22.9 源码锚点

| 文件 | 用途 |
|------|------|
| `knowledge_bases/rag/common/src/common/graph_db/neo4j/graph_db.py` | Neo4j 实现 |
| `knowledge_bases/rag/agent_ontology/` | Ontology Agent |

## 22.10 本章小结

- GraphRAG 结合向量搜索和知识图谱
- Neo4j 存储实体和关系
- LLM 用于实体提取和关系发现
- 图扩展增强检索的相关性
- BM25 作为向量搜索的补充
