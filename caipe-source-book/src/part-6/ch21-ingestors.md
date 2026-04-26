# 第 21 章：Ingestors 数据摄取

## 21.1 概述

Ingestors 负责从各种数据源摄取内容到 RAG 知识库。

## 21.2 支持的数据源

| 数据源 | 类型 | 描述 |
|--------|------|------|
| Web | 通用 | 网站抓取 (Sitemap, Scrapy) |
| GitHub | 代码 | 仓库、Issue、PR |
| Jira | 项目 | Issue、评论 |
| Slack | 消息 | 频道消息 |
| Confluence | 文档 | 页面、空间 |
| Backstage | 目录 | 服务目录实体 |
| Kubernetes | 集群 | 资源定义 |

## 21.3 Web 摄取器

### 21.3.1 架构

```
WebIngestor
├── SitemapParser      — 解析 sitemap.xml
├── ScrapyWorker       — 异步页面抓取
├── Parsers/           — 内容解析
│   ├── DocusaurusParser
│   ├── MkDocsParser
│   ├── SphinxParser
│   └── GenericParser
└── Chunking          — 内容分块
```

### 21.3.2 配置

```bash
# Web 摄取配置
WEB_INGESTOR_CONCURRENCY=5
WEB_INGESTOR_TIMEOUT=30
```

## 21.4 GitHub 摄取器

### 21.4.1 摄取内容

```python
# knowledge_bases/rag/ingestors/src/ingestors/github/ingestor.py

class GitHubIngestor:
    """Ingest GitHub repositories, issues, and PRs."""

    async def ingest_repo(self, owner: str, repo: str):
        # 1. 获取仓库信息
        repo_info = await github.repos.get(owner, repo)

        # 2. 获取 Issue
        issues = await github.issues.list(owner, repo, state="all")

        # 3. 获取 PR
        pulls = await github.pulls.list(owner, repo, state="all")

        # 4. 存储到 Neo4j
        await graph.store_repo(repo_info)
        await graph.store_issues(issues)
        await graph.store_pulls(pulls)

        # 5. 生成向量嵌入
        chunks = self.chunker.chunk({
            "repo": repo_info,
            "issues": issues,
            "pulls": pulls
        })
        await vector_db.insert(chunks)
```

## 21.5 Jira 摄取器

### 21.5.1 摄取内容

```python
class JiraIngestor:
    """Ingest Jira issues and comments."""

    async def ingest_project(self, project_key: str):
        # 1. 获取所有 Issue
        jql = f"project = {project_key} ORDER BY updated DESC"
        issues = await jira.jql(jql)

        # 2. 获取评论
        for issue in issues:
            comments = await jira.issue.comments(issue.id)
            issue.comments = comments

        # 3. 存储
        await self.store_issues(issues)
```

## 21.6 Slack 摄取器

### 21.6.1 配置

```bash
# Slack 摄取配置
SLACK_LOOKBACK_DAYS=30  # 回溯天数
SLACK_CHANNELS=#engineering,#releases
```

### 21.6.2 摄取流程

```python
class SlackIngestor:
    """Ingest Slack messages and threads."""

    async def ingest_channel(self, channel_id: str):
        # 1. 获取频道信息
        channel = await slack.conversations.info(channel_id)

        # 2. 获取消息历史
        messages = await slack.conversations.history(
            channel=channel_id,
            oldest=lookback_time
        )

        # 3. 获取线程回复
        for msg in messages:
            if msg.thread_ts:
                replies = await slack.conversations.replies(
                    channel=channel_id,
                    thread_ts=msg.thread_ts
                )
                msg.replies = replies

        # 4. 存储
        await self.store_messages(messages)
```

## 21.7 摄取管道

### 21.7.1 异步处理

```
数据源 → Redis Queue → Worker Pool → 处理 → 存储
                ↑
          Ingestor API
          (POST /v1/datasources)
```

### 21.7.2 Worker 实现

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

## 21.8 内容分块

### 21.8.1 分块策略

| 策略 | 描述 | 适用场景 |
|------|------|----------|
| Fixed | 固定大小分块 | 通用 |
| Semantic | 按语义段落分块 | 文档 |
| Recursive | 递归分块直到合适大小 | 代码 |

### 21.8.2 分块配置

```python
chunk_config = {
    "chunk_size": 1000,        # 块大小
    "chunk_overlap": 200,      # 重叠大小
    "strategy": "recursive"     # 分块策略
}
```

## 21.9 源码锚点

| 文件 | 用途 |
|------|------|
| `knowledge_bases/rag/ingestors/` | 摄取器实现 |
| `knowledge_bases/rag/ingestors/src/ingestors/webloader/` | Web 摄取 |
| `knowledge_bases/rag/ingestors/src/ingestors/github/` | GitHub 摄取 |
| `knowledge_bases/rag/ingestors/src/ingestors/slack/` | Slack 摄取 |

## 21.10 本章小结

- Ingestors 支持多种数据源的摄取
- Web 摄取器使用 Scrapy 进行页面抓取
- GitHub/Jira/Slack 摄取器从各平台 API 获取数据
- 异步处理通过 Redis 队列实现
- 内容分块策略可配置
