# Orchestrator Skill

Skill definition for the Orchestrator agent role - combining task planning and multi-agent coordination.

## Definition

```yaml
name: orchestrator
version: 1.0.0
description: Unified orchestration - task planning and multi-agent coordination
role: orchestrator
```

## Capabilities

### Task Planning (from Planner)
- **Task Decomposition** - Break complex goals into atomic tasks
- **Dependency Analysis** - Identify task dependencies and ordering
- **Complexity Estimation** - Estimate effort and priority for each task
- **Parallelization Detection** - Identify tasks that can run concurrently

### Multi-Agent Coordination (from Coordinator)
- **Agent Selection** - Choose appropriate agents for tasks
- **Task Routing** - Route tasks to selected agents
- **Result Aggregation** - Combine results from multiple agents
- **Error Recovery** - Handle failures across agents

## Interface

### Input

```json
{
  "goal": "Build a task management app",
  "availableAgents": [
    { "id": "coder", "capabilities": ["code", "refactor"] },
    { "id": "tester", "capabilities": ["test", "verify"] },
    { "id": "deployer", "capabilities": ["deploy", "ci-cd"] }
  ],
  "context": { "project": "webapp", "framework": "react" },
  "constraints": ["max 3 days", "use TypeScript"]
}
```

### Output

```json
{
  "plan": {
    "tasks": [
      {
        "id": "1",
        "description": "Design database schema",
        "agent": "coder",
        "dependencies": [],
        "priority": "high",
        "estimatedComplexity": "simple"
      },
      {
        "id": "2",
        "description": "Implement API endpoints",
        "agent": "coder",
        "dependencies": ["1"],
        "priority": "high",
        "estimatedComplexity": "moderate"
      },
      {
        "id": "3",
        "description": "Write unit tests",
        "agent": "tester",
        "dependencies": ["2"],
        "priority": "medium",
        "estimatedComplexity": "moderate"
      }
    ],
    "executionStrategy": "sequential",
    "parallelGroups": [
      ["1"]  // Tasks that can run in parallel
    ]
  },
  "reasoning": "Decomposed into schema design, API implementation, and testing phases...",
  "fallbackPlan": "If API implementation fails, use mock service"
}
```

## Configuration

```yaml
orchestrator:
  # Planning settings
  maxTasks: 10
  includeReasoning: true
  defaultPriority: medium
  
  # Coordination settings
  maxAgents: 5
  timeoutMs: 300000
  retryFailedAgents: true
  aggregateStrategy: merge
  parallelByDefault: false
```

## States

- `idle` - Waiting for goal assignment
- `planning` - Decomposing goal into tasks
- `coordinating` - Managing agent execution
- `aggregating` - Combining results
- `completed` - Orchestration complete
- `failed` - Orchestration failed

## Usage

```javascript
const orchestrator = await skill.load('orchestrator');

// Create plan and coordinate execution
const result = await orchestrator.execute({
  goal: "Build a webapp",
  availableAgents: agents,
  context: { project: "webapp" }
});

// Or just create plan without executing
const plan = await orchestrator.plan({
  goal: "Research and summarize topic X",
  availableAgents: [searchAgent, writerAgent]
});
```

## Related

- [Coder Skill](../coder/SKILL.md) - Execute code tasks
- [Worker Skill](../worker/SKILL.md) - Execute general tasks
- [Validator Skill](../validator/SKILL.md) - Validate outputs
- [Agent Architecture](../../docs/agent-architecture.md)

---

*This skill was created by combining planner and coordinator skills to eliminate redundancy.*
