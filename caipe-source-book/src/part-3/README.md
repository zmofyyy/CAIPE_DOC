# Part 3: A2A 协议

本部分深入剖析 Google 的 Agent-to-Agent (A2A) 协议在 CAIPE 中的实现。

## 章节内容

- [第 9 章：A2A Server 实现](./ch09-a2a-server.md) — Starlette 服务器与端点
- [第 10 章：A2A Client 客户端](./ch10-a2a-client.md) — 远程 Agent 连接工具
- [第 11 章：Streaming 架构](./ch11-streaming.md) — SSE 流式响应机制
- [第 12 章：Task Events 事件系统](./ch12-task-events.md) — 状态更新与产物事件

## 核心问题

- A2A Server 如何处理请求和流式响应？
- Supervisor 如何通过 A2A 调用远程 Agent？
- SSE 事件是如何生成和传输的？
- Task 状态是如何管理的？
