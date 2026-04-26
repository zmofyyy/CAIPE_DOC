# Part 2: Supervisor Engine

This section provides an in-depth analysis of the implementation mechanism of CAIPE's core — Platform Engineer Supervisor.

## Chapter Contents

- [Chapter 4: Deep Agent Deep Dive](./ch04-deep-agent.md) — PlatformEngineerDeepAgent main class
- [Chapter 5: Graph and State Management](./ch05-graph-state.md) — LangGraph state machine construction
- [Chapter 6: System Prompt Assembly](./ch06-system-prompt.md) — Prompt generation and assembly
- [Chapter 7: Middleware Stack](./ch07-middleware.md) — Skills, Policy, Deterministic middleware
- [Chapter 8: Agent Registry](./ch08-agent-registry.md) — Agent discovery and registration

## Core Questions

- How does Supervisor initialize and build LangGraph?
- How does state persist between Agent invocations?
- How does Middleware control Agent behavior?
- How are Agents discovered and registered?