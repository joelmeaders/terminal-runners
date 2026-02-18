# Agent Orchestration Research

This repository tracks research, designs, and development of agent orchestration patterns for planning, designing, developing, and improving software.

## 🎯 Goals

1. **Understand orchestration patterns** — Research and document proven patterns for coordinating multiple AI agents
2. **Define agent roles** — Create specifications for different agent types (Planner, Executor, Critic, Memory, etc.)
3. **Build skill framework** — Develop reusable skill definitions that agents can use
4. **Evaluate & iterate** — Establish criteria for assessing agent system quality

## 📁 Structure

```
agent-orchestration/
├── docs/
│   ├── patterns.md        # Orchestration pattern definitions & tradeoffs
│   ├── agent-roles.md     # Agent role specifications
│   └── evaluation.md      # Quality criteria & benchmarks
├── skills/
│   └── templates/         # Reusable skill definitions
├── src/
│   └── examples/         # Code examples (future)
├── CHANGES.md            # Changelog
└── TODO.md               # Future work tracking
```

## 🔄 Core Patterns

- **Orchestrator-Worker** — Central coordinator dispatches tasks to specialized workers
- **Hierarchical Planner** — Multi-level planning with parent/child agent relationships
- **Event-Driven Reactive** — Agents respond to triggers and state changes

## 🧠 Key Concepts

| Component | Purpose |
|-----------|---------|
| **Planner** | Breaks down goals into executable steps |
| **Executor** | Runs tool calls and actions |
| **Critic** | Evaluates outputs and suggests corrections |
| **Memory** | Short-term (working context) + long-term (vector store) |
| **Guardrails** | Safety: validation, sandboxing, rate limits |

## 🚀 Getting Started

1. Review `docs/patterns.md` to understand orchestration approaches
2. Check `docs/agent-roles.md` for role definitions
3. Look at `TODO.md` for planned improvements
4. Join the research discussion in issues

## 📚 Resources

- LangChain Agents (2025): https://python.langchain.com/docs/concepts/agents/
- Deep Agents: Modern agent features like automatic context compression
- LangGraph: Low-level orchestration framework
