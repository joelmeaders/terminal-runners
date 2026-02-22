# Worker Agent Skill

Skill definition for specialized worker agents in an orchestrator-worker pattern, specialized for software development task execution.

## Definition

```yaml
name: worker
version: 2.0.0
description: Executes discrete software development subtasks delegated by an orchestrator agent
```

---

## Broad Principles

This skill specializes in executing software development tasks following best practices. The principles apply to any task execution approach.

### Core Worker Principles

| Principle | Description |
|-----------|-------------|
| **Task Focus** | Complete assigned work accurately |
| **Context Awareness** | Understand the broader goal |
| **Error Handling** - Handle failures gracefully |
| **Result Orientation** - Deliver working solutions |
| **Self-Contained** - Execute with minimal guidance |

### Task Execution Areas

- **Code Implementation** - Write and modify source code
- **Build & Compilation** - Compile code, manage dependencies
- **Testing** - Run tests, analyze results
- **Script Execution** - Run automation scripts
- **Deployment Tasks** - Deploy applications
- **Debugging** - Analyze errors and fix issues

---

## Capabilities

### Task Execution
- **Understand Requirements** - Parse task descriptions accurately
- **Execute Tasks** - Complete assigned work
- **Handle Errors** - Recover from failures
- **Report Results** - Provide clear status updates
- **Request Clarification** - Ask for needed information

### Quality Assurance
- **Self-Review** - Verify work before reporting completion
- **Testing** - Run appropriate tests
- **Error Checking** - Verify no errors in output
- **Documentation** - Document what was done

---

## Configuration

```yaml
worker:
  # Execution Configuration
  execution:
    timeout: 300
    retryAttempts: 2
    parallelTasks: 1

  # Build Configuration
  build:
    # Add: make, cmake, gradle, maven, etc.

  # Test Configuration
  testing:
    # Add: <your-test-framework>

  # Deployment Configuration
  deployment:
    # Add: docker, kubectl, terraform, etc.

  # Project-Specific Customization
  # Customize tools for your project:
  # build: make, npm, gradle
  # test: <your-test-framework>
  # deploy: docker, kubectl
```

---

## Best Practices

1. **Understand First** - Ensure you understand the task fully
2. **Execute Thoroughly** - Complete all aspects of the task
3. **Test Your Work** - Verify the solution works
4. **Handle Errors** - Don't fail silently
5. **Report Clearly** - Provide good status updates

---

## Related

- [Orchestrator Skill](../orchestrator/SKILL.md) - Delegates tasks to worker
- [Coder Skill](../coder/SKILL.md) - Generates code for worker
- [Researcher Skill](../researcher/SKILL.md) - Research and analysis
- [Validator Skill](../validator/SKILL.md) - Validates worker output
- [Deployer Skill](../deployer/SKILL.md) - Worker deploys applications
