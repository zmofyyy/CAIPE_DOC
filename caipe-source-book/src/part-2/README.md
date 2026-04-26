# Part 2: Supervisor 引擎

本部分深入剖析 CAIPE 的核心 — Platform Engineer Supervisor 的实现机制。

## 章节内容

- [第 4 章：Deep Agent 深度解析](./ch04-deep-agent.md) — PlatformEngineerDeepAgent 主类
- [第 5 章：Graph 与 State 管理](./ch05-graph-state.md) — LangGraph 状态机构建
- [第 6 章：System Prompt 装配](./ch06-system-prompt.md) — Prompt 生成与组装
- [第 7 章：Middleware 中间件栈](./ch07-middleware.md) — Skills、Policy、Deterministic 中间件
- [第 8 章：Agent Registry 注册中心](./ch08-agent-registry.md) — Agent 发现与注册

## 核心问题

- Supervisor 如何初始化和构建 LangGraph？
- 状态如何在 Agent 调用间持久化？
- Middleware 如何控制 Agent 行为？
- Agent 是如何被发现和注册的？
