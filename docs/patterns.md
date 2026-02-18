# Orchestration Patterns

This document details the three core agent orchestration patterns, their tradeoffs, and when to use each.

---

## 1. Orchestrator-Worker Pattern

### Overview
A central orchestrator agent coordinates multiple specialized worker agents. The orchestrator breaks down tasks, delegates to workers, and aggregates results.

### Components
- **Orchestrator**: Task decomposition, worker selection, result aggregation
- **Workers**: Specialized agents with narrow tool sets (e.g., "search worker", "code worker")

### When to Use
- Multiple independent tasks that can run in parallel
- Tasks requiring different skill sets
- Need for centralized control and visibility

### Tradeoffs

| Pros | Cons |
|------|------|
| Clear separation of concerns | Orchestrator can become bottleneck |
| Easy to add new worker types | Higher latency for sequential dependencies |
| Workers are reusable | More complex error handling |

### Example Flow
1. User asks: "Research topic X and write a summary"
2. Orchestrator decomposes: (1) search, (2) summarize
3. Dispatch "search worker" and "writer worker" in parallel
4. Workers return results
5. Orchestrator aggregates into final response

---

## 2. Hierarchical Planner Pattern

### Overview
Multi-level planning where parent agents delegate to child agents with scoped responsibilities. Each level handles different abstraction layers.

### Components
- **Root Agent**: High-level goal understanding
- **Planner Agent**: Creates execution plans
- **Sub-Planners**: Detailed task breakdown
- **Executors**: Run specific tools/actions

### When to Use
- Complex multi-step projects (e.g., "build a webapp")
- Projects with clear phase boundaries (plan → implement → test → deploy)
- Need for nested context management

### Tradeoffs

| Pros | Cons |
|------|------|
| Scales to very complex tasks | Harder to debug and trace |
| Natural abstraction layers | Context fragmentation risk |
| Allows specialized sub-agents | More tokens/compute |

### Example Flow
1. Root: "Build me a task management app"
2. Planner: Creates plan (DB schema → API → UI → tests)
3. Sub-planners: Break each phase into tasks
4. Executors: Run code, tests, deployment
5. Results bubble up through hierarchy

---

## 3. Event-Driven Reactive Pattern

### Overview
Agents respond to events (webhooks, messages, state changes) rather than being explicitly invoked. Good for real-time systems.

### Components
- **Event Bus**: Captures and routes events
- **Reactive Agents**: Listen for specific event types
- **State Store**: Maintains system state
- **Action Queue**: Queues and executes responses

### When to Use
- Real-time monitoring/responses
- Integration with external systems (GitHub, Slack, etc.)
- Event sourcing architectures

### Tradeoffs

| Pros | Cons |
|------|------|
| Highly responsive | Harder to predict behavior |
| Decoupled components | Debugging distributed events |
| Scales horizontally | Event ordering challenges |

---

## Choosing a Pattern

| Scenario | Recommended Pattern |
|----------|-------------------|
| Parallel independent tasks | Orchestrator-Worker |
| Complex phased project | Hierarchical Planner |
| Real-time event processing | Event-Driven Reactive |
| Hybrid needs | Combine patterns |

---

## Additional Considerations

### Memory Management
- **Short-term**: Current conversation context
- **Long-term**: Vector store for past sessions
- **Cross-agent**: Shared memory for multi-agent coordination

### Safety Guardrails
- Output validation (schema checking)
- Rate limiting (prevent runaway loops)
- Sandbox execution (code, shell commands)
- Human-in-the-loop for critical actions

### Error Handling
- Retry with backoff
- Fallback to alternative agents
- Graceful degradation
- Clear error propagation

---

## References

- LangChain Agents: https://python.langchain.com/docs/concepts/agents/
- Deep Agents: Automatic context compression, virtual filesystem
- LangGraph: Low-level orchestration runtime
- AutoGPT: Community best practices for autonomous agents
