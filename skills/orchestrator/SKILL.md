# Orchestrator Skill

Skill definition for the Orchestrator agent role - combining task planning and multi-agent coordination for software development workflows.

## Definition

```yaml
name: orchestrator
version: 3.0.0
description: Unified orchestration - task planning and multi-agent coordination for software development
role: orchestrator
domain: software_development
```

---

## Broad Principles

This skill specializes in coordinating software development workflows following best practices. The principles apply to any orchestration approach.

### Core Orchestration Principles

| Principle | Description |
|-----------|-------------|
| **Task Decomposition** | Break complex work into manageable subtasks |
| **Dependency Management** | Understand and handle task dependencies |
| **Parallelization** | Execute independent tasks concurrently |
| **Coordination** | Manage multiple agents effectively |
| **Monitoring** | Track progress and handle issues |

### Orchestration Areas

- **Project Planning** - Break epics into user stories and tasks
- **Release Coordination** - Manage version planning
- **Build Pipelines** - Design and coordinate CI/CD workflows
- **Feature Flags** - Manage feature rollout
- **Environment Management** - Coordinate dev, staging, prod

### Workflow Coordination

- **Task Dependencies** - Understand what must happen first
- **Parallel Execution** - Run independent tasks together
- **Result Aggregation** - Combine outputs from subtasks
- **Error Handling** - Manage failures gracefully

---

## Capabilities

### Task Management
- **Planning** - Create task breakdowns
- **Prioritization** - Order tasks by importance
- **Assignment** - Delegate tasks to appropriate agents
- **Tracking** - Monitor task progress
- **Completion** - Verify task success

### Multi-Agent Coordination
- **Agent Selection** - Choose right agent for each subtask
- **Delegation Patterns** - Define how to delegate work
- **Communication** - Pass context between agents
- **Result Handling** - Process outputs from agents

---

## Configuration

```yaml
orchestrator:
  # Execution Configuration
  execution:
    maxParallel: 4
    defaultTimeout: 300
    retryAttempts: 2

  # Agent Configuration
  agents:
    # Define available agent profiles for your project
    # Add: coder, worker, validator, deployer, etc.

  # Task Configuration
  tasks:
    defaultPriority: medium
    autoAssign: true

  # Project-Specific Customization
  # Customize agent profiles for your project:
  # profiles:
  #   - coder
  #   - worker
  #   - validator
```

---

## Best Practices

1. **Decompose Wisely** - Break tasks to right granularity
2. **Leverage Parallelism** - Run independent tasks concurrently
3. **Provide Context** - Give agents all needed information
4. **Handle Failures** - Plan for error cases
5. **Monitor Progress** - Keep track of all subtasks

---

## Related

- [Worker Skill](../worker/SKILL.md) - Executes subtasks
- [Validator Skill](../validator/SKILL.md) - Validates outputs
- [Coder Skill](../coder/SKILL.md) - Generates code
- [Researcher Skill](../researcher/SKILL.md) - Research and analysis
- [Deployer Skill](../deployer/SKILL.md) - Deploys applications
