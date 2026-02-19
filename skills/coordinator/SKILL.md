# Coordinator Skill

Skill definition for the Coordinator (Orchestrator) agent role.

## Definition

```yaml
name: coordinator
version: 1.0.0
description: Orchestrates multiple agents to accomplish complex goals
role: coordinator
```

## Capabilities

- **Agent Selection** - Choose appropriate agents for tasks
- **Task Routing** - Route tasks to selected agents
- **Result Aggregation** - Combine results from multiple agents
- **Error Recovery** - Handle failures across agents

## Interface

### Input

```json
{
  "goal": "Research topic X and write a summary",
  "availableAgents": [
    { "id": "search-worker", "capabilities": ["search", "fetch"] },
    { "id": "writer-worker", "capabilities": ["write", "edit"] }
  ],
  "context": { "format": "markdown" }
}
```

### Output

```json
{
  "plan": {
    "sequence": [
      {
        "step": 1,
        "agent": "search-worker",
        "task": "Search for recent papers on topic X",
        "dependsOn": [],
        "parallelWith": []
      },
      {
        "step": 2,
        "agent": "writer-worker", 
        "task": "Summarize findings",
        "dependsOn": [1],
        "parallelWith": []
      }
    ]
  },
  "executionStrategy": "sequential",
  "fallbackPlan": "If search fails, use cached data"
}
```

## Configuration

```yaml
coordinator:
  maxAgents: 5           # Max agents to coordinate
  timeoutMs: 300000       # Total timeout
  retryFailedAgents: true
  aggregateStrategy: merge  # merge | concatenate | chain
  parallelByDefault: false
```

## Usage

```javascript
const coordinator = await skill.load('coordinator');
const plan = await coordinator.plan({
  goal: "Build a webapp",
  availableAgents: agents
});

// Execute the plan
await coordinator.execute(plan, { onProgress: callback });
```

## Related

- [Planner Skill](../planner/SKILL.md)
- [Worker Skill](../worker/SKILL.md)
- [AgentMessage Protocol](../../docs/agent-message-protocol.md)
