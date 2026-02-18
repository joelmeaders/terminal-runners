# Changelog

All notable changes to this agent orchestration research project.

---

## [2026-02-17] Evaluation Criteria Added

### Added
- **docs/evaluation.md** - Quality metrics and benchmarks for agent systems
  - Task completion metrics (success rate, completion time, retry rate)
  - Output quality metrics (accuracy, hallucination rate, coherence)
  - Efficiency metrics (token cost, latency, tool calls)
  - Safety & reliability metrics (guardrail pass rate, error recovery)
  - Adaptability metrics (zero-shot, context window, tool discovery)
  - Pattern-specific benchmarks for each orchestration pattern
  - Evaluation methodology (automated + human)
  - Safety evaluation framework
  - Reporting template

### Updated
- TODO.md: Marked evaluation criteria as completed

---

## [2026-02-17] Initial Research & Setup

### Added
- **README.md** - Project overview, goals, structure
- **docs/patterns.md** - Detailed orchestration patterns (Orchestrator-Worker, Hierarchical Planner, Event-Driven Reactive) with tradeoffs and use cases
- **docs/agent-roles.md** - Core agent role specifications (Planner, Executor, Critic, Memory Manager, Guardrail, Coordinator)
- **TODO.md** - Backlog of future work and priorities
- Initial commit with scaffold

### Expanded
- README: Added structure, goals, resources, core concepts
- patterns.md: Detailed pattern descriptions, comparison table, decision guidance

---

## [2026-02-18] Role Prompt Templates

### Added
- **skills/templates/role-prompts.md** - Comprehensive prompt templates for 6 core agent roles:
  - Planner Agent: Goal decomposition
  - Executor Agent: Task execution
  - Critic Agent: Output evaluation
  - Memory Manager: Storage/retrieval
  - Guardrail Agent: Safety enforcement
  - Coordinator Agent: Multi-agent orchestration

---

## [2026-02-17] Repository Created

### Added
- Initial scaffold: `README.md`, `CHANGES.md`, `docs/patterns.md`
- `skills/` and `src/` directories
