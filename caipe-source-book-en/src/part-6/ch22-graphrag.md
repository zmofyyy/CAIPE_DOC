# Chapter 22: GraphRAG

## 22.1 Overview

GraphRAG leverages knowledge graphs to enhance retrieval capabilities, combining vector search with graph relationships.

## 22.2 Architecture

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

## 22.3 Neo4j Graph Database

### 22.3.1 Schema

```cypher
// Node types
(:Document)
(:Chunk)
(:Entity)
(:Relationship)
(:Datasource)

// Relationship types
(:Document)-[:HAS_CHUNK]->(:Chunk)
(:Chunk)-[:EMBEDDING]->(:Vector)
(:Entity)-[:RELATES_TO]->(:Entity)
(:Chunk)-[:MENTIONS]->(:Entity)
(:Datasource)-[:CONTAINS]->(:Document)
```

### 22.3.2 Storing Documents

```python
# knowledge_bases/rag/common/src/common/graph_db/neo4j/graph_db.py

async def store_document(self, doc: Document, chunks: List[Chunk]):
    # 1. Create document node
    await self.run("""
        CREATE (d:Document {
            id: $id,
            title: $title,
            url: $url,
            datasource: $datasource
        })
    """, id=doc.id, title=doc.title, url=doc.url, datasource=doc.datasource)

    # 2. Create Chunk nodes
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

## 22.4 Entity Extraction

### 22.4.1 LLM Extraction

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

### 22.4.2 Relationship Discovery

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

## 22.5 GraphRAG Query

### 22.5.1 Query Flow

```python
async def graphrag_search(self, query: str, limit: int = 10) -> List[Result]:
    # 1. Extract entities from query
    query_entities = await self.entity_extractor.extract(query)

    # 2. Vector search for initial results
    vector_results = await self.vector_search(query, limit * 2)

    # 3. Graph expansion: get related entities
    related_entities = set()
    for entity in query_entities:
        neighbors = await self.graph.get_neighbors(entity.name)
        related_entities.update(neighbors)

    # 4. Get related documents
    related_chunks = await self.graph.get_chunks_for_entities(related_entities)

    # 5. Merge and rerank
    merged = self.merge_results(vector_results, related_chunks)

    return merged[:limit]
```

### 22.5.2 Graph Query Example

```cypher
// Find all documents related to "Kubernetes"
MATCH (e:Entity {name: "Kubernetes"})
      -[:RELATES_TO*1..2]->(related:Entity)
      <-[:MENTIONS]-(c:Chunk)
      <-[:HAS_CHUNK]-(d:Document)
RETURN DISTINCT d, c
ORDER BY size((c)-[:MENTIONS]->()) DESC
LIMIT 10
```

## 22.6 Agent Ontology

### 22.6.1 Automatic Ontology Discovery

```python
# knowledge_bases/rag/agent_ontology/ontology_agent.py

class OntologyAgent:
    """Agent for autonomous entity and relationship discovery."""

    async def analyze_corpus(self, documents: List[Document]):
        """Analyze corpus and discover ontology."""

        # 1. Collect all entities
        all_entities = []
        for doc in documents:
            entities = await self.entity_extractor.extract(doc.content)
            all_entities.extend(entities)

        # 2. Deduplicate and cluster
        clusters = self.cluster_entities(all_entities)

        # 3. Discover relationships
        for cluster in clusters:
            relationships = await self.discover_relationships(cluster.entities)
            await self.graph.store_relationships(relationships)

        # 4. Update schema
        await self.update_schema(clusters)
```

## 22.7 Configuration

### 22.7.1 Environment Variables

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

## 22.8 BM25 Search

### 22.8.1 Keyword Search

```python
async def bm25_search(self, query: str, limit: int = 10) -> List[Result]:
    """BM25 keyword search complement to vector search."""

    # Use Milvus BM25 or external service
    results = await self.search_client.bm25(
        collection="chunks",
        query=query,
        limit=limit
    )

    return results
```

## 22.9 Source Code Anchors

| File | Purpose |
|------|---------|
| `knowledge_bases/rag/common/src/common/graph_db/neo4j/graph_db.py` | Neo4j implementation |
| `knowledge_bases/rag/agent_ontology/` | Ontology Agent |

## 22.10 Chapter Summary

- GraphRAG combines vector search and knowledge graphs
- Neo4j stores entities and relationships
- LLM is used for entity extraction and relationship discovery
- Graph expansion enhances retrieval relevance
- BM25 serves as a complement to vector search
