# Part 5: Sub-Agent 实现

本部分介绍 CAIPE 中各子智能体 (Sub-Agent) 的实现模式和具体案例。

## 章节内容

- [第 16 章：Agent 模式与基类](./ch16-agent-pattern.md) — `BaseLangGraphAgent` 模式
- [第 17 章：GitHub Agent](./ch17-github-agent.md) — 代码托管 Agent
- [第 18 章：ArgoCD Agent](./ch18-argocd-agent.md) — GitOps Agent
- [第 19 章：Slack Agent](./ch19-slack-agent.md) — 团队沟通 Agent

## 核心问题

- Sub-Agent 如何继承和扩展基类？
- 每个 Agent 如何配置 MCP 工具？
- Agent 如何实现 A2A 接口？
- Agent 的系统提示如何设计？
