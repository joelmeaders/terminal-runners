# Code Generation Agent Skill

Skill definition for specialized code generation agents.

## Definition

```yaml
name: coder
version: 1.0.0
description: Generates, reviews, and refactors code across multiple languages
role: worker
```

## Capabilities

- **Code Generation** - Generate code from specifications
- **Code Review** - Analyze code for issues, best practices
- **Refactoring** - Improve code structure without changing behavior
- **Test Generation** - Create unit tests and integration tests
- **Documentation** - Generate code comments and documentation

## Interface

### Input

```json
{
  "task": "Generate a REST API for user management",
  "language": "typescript",
  "framework": "express",
  "context": {
    "project": "my-app",
    "existingCode": "..."
  },
  "constraints": ["use async/await", "include error handling"]
}
```

### Output

```json
{
  "status": "success",
  "output": {
    "files": [
      { "path": "src/users/routes.ts", "content": "..." },
      { "path": "src/users/controller.ts", "content": "..." }
    ],
    "tests": [...],
    "documentation": "..."
  },
  "issues": [],
  "nextSteps": ["Review generated code", "Run tests"]
}
```

## Configuration

```yaml
coder:
  languages:
    - typescript
    - python
    - go
    - rust
  frameworks:
    express: true
    fastapi: true
  maxFileSize: 50000
  includeTests: true
  followStyleGuide: true
```

## States

- `idle` - Waiting for assignment
- `analyzing` - Understanding requirements
- `generating` - Creating code
- `reviewing` - Self-reviewing generated code
- `completed` - Finished successfully
- `failed` - Failed with error

## Example Tasks

### Generate API Endpoint
```
Task: Create a POST /users endpoint that validates email and password
Language: TypeScript
Framework: Express
```

### Refactor Function
```
Task: Refactor this function to use async/await
Language: Python
Target: improve performance
```

## Related

- [Worker Skill](./worker/SKILL.md)
- [Planner Skill](./planner/SKILL.md)
- [Critic Skill](./critic/SKILL.md)
