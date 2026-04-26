# Part 4: MCP 工具系统

本部分深入剖析 Model Context Protocol (MCP) 在 CAIPE 中的实现。

## 章节内容

- [第 13 章：MCP 架构解析](./ch13-mcp-architecture.md) — Go 实现的 MCP 服务器
- [第 14 章：Tool Wrappers 工具包装器](./ch14-tool-wrappers.md) — Python 端的工具封装
- [第 15 章：Transport 传输模式](./ch15-transport.md) — STDIO 与 HTTP 传输

## 核心问题

- MCP 服务器如何实现？
- Python 端如何加载和调用 MCP 工具？
- STDIO 和 HTTP 传输有何区别？
- 工具错误如何处理和转换？
