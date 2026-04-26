# Chapter 21: Ingestors

## 21.1 Overview

Ingestors are responsible for ingesting content from various data sources into the RAG knowledge base.

## 21.2 Supported Data Sources

| Data Source | Type | Description |
|-------------|------|-------------|
| Web | General | Website scraping (Sitemap, Scrapy) |
| GitHub | Code | Repositories, Issues, PRs |
| Jira | Project | Issues, Comments |
| Slack | Messages | Channel messages |
| Confluence | Documents | Pages, Spaces |
| Backstage | Catalog | Service catalog entities |
| Kubernetes | Cluster | Resource definitions |

## 21.3 Web Ingestor

### 21.3.1 Architecture

```
WebIngestor
├── SitemapParser      — Parse sitemap.xml
├── ScrapyWorker       — Async page scraping
├── Parsers/           — Content parsing
│   ├── DocusaurusParser
│   ├── MkDocsParser
│   ├── SphinxParser
│   └── GenericParser
└── Chunking          — Content chunking
```

### 21.3.2 Configuration

```bash
# Web ingestor configuration
WEB_INGESTOR_CONCURRENCY=5
WEB_INGESTOR_TIMEOUT=30
```

## 21.4 GitHub Ingestor

### 21.4.1 Ingestion Content

```python
# knowledge_bases/rag/ingestors/src/ingestors/github/ingestor.py

class GitHubIngestor:
    """Ingest GitHub repositories, issues, and PRs."""

    async def ingest_repo(self, owner: str, repo: str):
        # 1. Get repository info
        repo_info = await github.repos.get(owner, repo)

        # 2. Get Issues
        issues = await github.issues.list(owner, repo, state="all")

        # 3. Get PRs
        pulls = await github.pulls.list(owner, repo, state="all")

        # 4. Store to Neo4j
        await graph.store_repo(repo_info)
        await graph.store_issues(issues)
        await graph.store_pulls(pulls)

        # 5. Generate vector embeddings
        chunks = self.chunker.chunk({
            "repo": repo_info,
            "issues": issues,
            "pulls": pulls
        })
        await vector_db.insert(chunks)
```

## 21.5 Jira Ingestor

### 21.5.1 Ingestion Content

```python
class JiraIngestor:
    """Ingest Jira issues and comments."""

    async def ingest_project(self, project_key: str):
        # 1. Get all Issues
        jql = f"project = {project_key} ORDER BY updated DESC"
        issues = await jira.jql(jql)

        # 2. Get comments
        for issue in issues:
            comments = await jira.issue.comments(issue.id)
            issue.comments = comments

        # 3. Store
        await self.store_issues(issues)
```

## 21.6 Slack Ingestor

### 21.6.1 Configuration

```bash
# Slack ingestor configuration
SLACK_LOOKBACK_DAYS=30  # Lookback days
SLACK_CHANNELS=#engineering,#releases
```

### 21.6.2 Ingestion Flow

```python
class SlackIngestor:
    """Ingest Slack messages and threads."""

    async def ingest_channel(self, channel_id: str):
        # 1. Get channel info
        channel = await slack.conversations.info(channel_id)

        # 2. Get message history
        messages = await slack.conversations.history(
            channel=channel_id,
            oldest=lookback_time
        )

        # 3. Get thread replies
        for msg in messages:
            if msg.thread_ts:
                replies = await slack.conversations.replies(
                    channel=channel_id,
                    thread_ts=msg.thread_ts
                )
                msg.replies = replies

        # 4. Store
        await self.store_messages(messages)
```

## 21.7 Ingestion Pipeline

### 21.7.1 Async Processing

```
Data Source → Redis Queue → Worker Pool → Process → Store
                ↑
          Ingestor API
          (POST /v1/datasources)
```

### 21.7.2 Worker Implementation

```python
# knowledge_bases/rag/ingestors/src/ingestors/worker.py

class IngestorWorker:
    """Async worker for processing ingestion tasks."""

    async def process(self, task: IngestTask):
        logger.info(f"Processing {task.type}: {task.url}")

        try:
            ingestor = self.get_ingestor(task.type)
            chunks = await ingestor.ingest(task.url)

            await self.vector_db.insert(chunks)
            await self.graph_db.insert(chunks)

            await self.redis.mark_complete(task.id)
            logger.info(f"Completed {task.type}: {task.url}")

        except Exception as e:
            logger.error(f"Failed {task.type}: {task.url} - {e}")
            await self.redis.mark_failed(task.id, str(e))
```

## 21.8 Content Chunking

### 21.8.1 Chunking Strategies

| Strategy | Description | Use Case |
|----------|-------------|----------|
| Fixed | Fixed-size chunks | General |
| Semantic | Chunk by semantic paragraphs | Documents |
| Recursive | Recursively chunk until appropriate size | Code |

### 21.8.2 Chunking Configuration

```python
chunk_config = {
    "chunk_size": 1000,        # Chunk size
    "chunk_overlap": 200,       # Overlap size
    "strategy": "recursive"     # Chunking strategy
}
```

## 21.9 Source Code Anchors

| File | Purpose |
|------|---------|
| `knowledge_bases/rag/ingestors/` | Ingestor implementations |
| `knowledge_bases/rag/ingestors/src/ingestors/webloader/` | Web ingestion |
| `knowledge_bases/rag/ingestors/src/ingestors/github/` | GitHub ingestion |
| `knowledge_bases/rag/ingestors/src/ingestors/slack/` | Slack ingestion |

## 21.10 Chapter Summary

- Ingestors support multiple data source ingestion
- Web ingestor uses Scrapy for page scraping
- GitHub/Jira/Slack ingestors fetch data from respective platform APIs
- Async processing via Redis queue
- Content chunking strategies are configurable
