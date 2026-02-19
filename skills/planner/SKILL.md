# Planner Skill

Skill definition for the Planner agent role.

## Definition

```yaml
name: planner
version: 1.0.0
description: Decomposes high-level goals into executable task lists
role: planner
```

## Capabilities

- **Task Decomposition** - Break complex goals into atomic tasks
- **Dependency Analysis** - Identify task dependencies and ordering
- **Complexity Estimation** - Estimate effort and priority for each task
- **Parallelization Detection** - Identify tasks that can run concurrently

## Interface

### Input

```json
{
  "goal": "Research topic X and write a summary",
  "context": { "format": "markdown" },
  "constraints": ["max 500 words", "include sources"]
}
```

### Output

```json
{
  "tasks": [
    {
      "id": "1",
      "description": "Search for recent papers on topic X",
      "dependencies": [],
      "priority": "high",
      "estimatedComplexity": "simple"
    },
    {
      "id": "2", 
      "description": "Summarize findings",
      "dependencies": ["1"],
      "priority": "high",
      "estimatedComplexity": "moderate"
    }
  ],
  "reasoning": "Decomposed into search and summarize phases..."
}
```

## Configuration

```yaml
planner:
  maxTasks: 10           # Maximum tasks to generate
  includeReasoning: true # Include reasoning in output
  defaultPriority: medium
```

## Usage

```javascript
const planner = await skill.load('planner');
const result = await planner.execute({
  goal: "Build a task management app",
  context: { project: "webapp" }
});
```

## Related

- [Worker Skill](../worker/SKILL.md)
- [Coordinator Skill](../coordinator/SKILL.md)
- [AgentMessage Protocol](../agent-message-protocol.md)
