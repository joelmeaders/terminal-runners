# Code Generation Agent Skill

Skill definition for specialized code generation agents with software development focus.

## Definition

```yaml
name: coder
version: 3.0.0
description: Generates, reviews, refactors, and fixes code across multiple languages and project types
role: worker
context: software_development
```

---

## Broad Software Development Principles

This skill specializes in **software code development workflows** following industry best practices. The principles apply universally across all programming languages and frameworks.

### Core Development Principles

| Principle | Description |
|-----------|-------------|
| **Separation of Concerns** | Modularize code into distinct responsibilities |
| **Single Responsibility** | Each component does one thing well |
| **DRY (Don't Repeat Yourself)** | Abstract common patterns |
| **YAGNI** | Implement features only when needed |
| **SOLID** | Apply object-oriented design principles |
| **Clean Code** | Readable, maintainable, testable |

### Project Types (Technology-Agnostic)

| Type | Description |
|------|-------------|
| **Web Applications** | Full-stack applications with frontend and backend |
| **APIs** | Backend services exposing interfaces (REST, GraphQL, gRPC) |
| **CLI Tools** | Command-line applications |
| **Scripts & Automation** | Task automation and workflow scripts |
| **Libraries & Packages** | Reusable code modules |
| **Microservices** | Distributed system components |
| **Data Pipelines** | ETL/ELT and processing workflows |

### Development Workflows (Broad)

- **Greenfield Development** - Creating new projects from scratch
- **Feature Development** - Adding new functionality to existing codebases
- **Bug Fixing** - Identifying and resolving defects
- **Refactoring** - Improving code structure and maintainability
- **Technical Debt Reduction** - Modernizing legacy code
- **Test-Driven Development** - Writing tests before or alongside implementation
- **Code Review** - Analyzing and improving code quality

---

## Capabilities

### 1. Code Generation

**Specification-Based Generation**: Create code from requirements, user stories, or technical specs

**Template-Based Generation**: Scaffold projects, components, and boilerplate

**Scaffold Generation**: Initialize project structures with best practices

**Patterns Supported:**
- CRUD operations (Create, Read, Update, Delete)
- API endpoints (request/response handling)
- Data models and schemas
- Authentication/authorization flows
- Component hierarchies
- Test suites

### 2. Code Review

- **Static Analysis**: Identify bugs, security vulnerabilities, code smells
- **Best Practices Verification**: Check adherence to language idioms and conventions
- **Performance Analysis**: Detect inefficient patterns
- **Security Scanning**: Identify common vulnerability patterns
- **Style Compliance**: Verify formatting, naming conventions, documentation

**Review Criteria:**
- Code complexity and maintainability
- Error handling completeness
- Resource management
- Input validation and sanitization
- Dependency security
- Test coverage adequacy

### 3. Refactoring

- **Structural Refactoring**: Extract methods, move classes, improve organization
- **Pattern Application**: Introduce design patterns where appropriate
- **Code Smell Removal**: Address duplicate code, long methods, tight coupling
- **Modernization**: Update deprecated approaches, adopt newer patterns
- **Performance Optimization**: Improve algorithmic complexity

### 4. Bug Fixing

- **Root Cause Analysis**: Identify the actual source of bugs
- **Reproduction**: Create minimal test cases to reproduce issues
- **Fix Implementation**: Apply correct fixes with minimal side effects
- **Regression Prevention**: Ensure fixes don't break existing functionality

### 5. Test Writing

- **Unit Tests**: Test individual functions, methods, and classes in isolation
- **Integration Tests**: Test component interactions and contracts
- **End-to-End Tests**: Test full user workflows
- **Property-Based Tests**: Generate random inputs to test invariants

---

## Version Control Principles

### Branch Management
- **Feature Branches**: Create branches for new features
- **Branch Naming**: Consistent naming conventions
- **Merge Strategies**: Understand merge vs rebase workflows

### Commit Patterns
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:** feat, fix, docs, style, refactor, test, chore, perf, ci, build

### Pull Request Workflows
- Create PRs with descriptive titles and context
- Handle reviews and incorporate feedback
- Resolve conflicts thoughtfully

---

## Dependency Management Principles

- **Package Manager Integration**: Understand dependency resolution
- **Version Resolution**: Semantic versioning principles
- **Security Audits**: Check for known vulnerabilities
- **Update Recommendations**: Suggest dependency updates safely

---

## Interface

### Input

```json
{
  "task": "Generate a REST API for user management",
  "language": "typescript",
  "framework": "express",
  "context": {
    "project": "my-app",
    "projectType": "web_application",
    "existingCode": {
      "files": ["src/index.ts", "src/config/db.ts"],
      "summary": "app with database connection"
    },
    "gitBranch": "feature/user-api",
    "dependencies": {}
  },
  "constraints": [
    "use async/await",
    "include error handling",
    "follow REST conventions",
    "include input validation"
  ]
}
```

### Output

```json
{
  "status": "success",
  "output": {
    "files": [
      {
        "path": "src/users/routes.ts",
        "content": "...",
        "language": "typescript",
        "purpose": "User API routes"
      }
    ],
    "changesSummary": "Created files per specification"
  },
  "issues": [],
  "recommendations": [],
  "nextSteps": [
    "Review generated code",
    "Run tests"
  ]
}
```

---

## Configuration

```yaml
coder:
  # Language Preferences - customize for your project
  languages:
    primary: typescript
    supported:
      - typescript
      - python
      - go
      - rust
      - javascript
      - java

  # Code Style Configuration - customize per project
  style:
    indentation: 2
    quoteStyle: single
    lineLength: 100
    semicolons: true
    trailingCommas: true

  # Test Framework Configuration
  testing:
    framework: jest  # Customize: custom test framework, etc.
    coverage:
      minimum: 80
    types:
      - unit
      - integration

  # Version Control Settings
  versionControl:
    defaultBranch: main
    commitStyle: conventional
    branchPrefix: feat/

  # Code Quality Thresholds
  quality:
    maxComplexity: 10
    maxLineLength: 120
    maxFunctionLength: 50
    requireDocumentation: true

  # Project-Specific Customization
  # Add your technology stack here:
  # frameworks:
  #   web: express, fastapi, django, rails, spring
  #   testing: <your-test-framework>
  #   database: postgresql, mongodb, redis
  #   container: docker, kubernetes
  #   cloud: aws, gcp, azure
```

### Environment Variables

```bash
# Customize for your project
CODER_DEFAULT_LANGUAGE=typescript
CODER_TEST_FRAMEWORK=jest
CODER_COVERAGE_TARGET=80
CODER_COMMIT_STYLE=conventional
```

---

## States

| State | Description |
|-------|-------------|
| `idle` | Waiting for assignment |
| `analyzing` | Understanding requirements, analyzing context |
| `delegating` | Creating subtasks and delegating to subagents |
| `coordinating` | Managing multiple subagent executions |
| `generating` | Creating code files and tests |
| `reviewing` | Self-reviewing generated code |
| `completed` | Finished successfully |
| `failed` | Failed with error |

---

## Best Practices

### Code Generation
1. **Understand First**: Always analyze requirements before generating code
2. **Type Safety**: Prefer strongly typed approaches
3. **Error Handling**: Include proper error handling in all generated code
4. **Security First**: Validate all inputs, escape outputs
5. **Test Coverage**: Generate tests alongside code
6. **Documentation**: Add inline comments for complex logic
7. **Idiomatic Code**: Follow language-specific conventions

### Bug Fixing
1. **Reproduce First**: Create a test that fails before fixing
2. **Understand Root Cause**: Fix the underlying issue, not just symptoms
3. **Minimal Changes**: Only change what's necessary
4. **Test the Fix**: Verify the fix works

### Code Review
1. **Be Constructive**: Suggest improvements with code examples
2. **Prioritize**: Focus on security, correctness, then style
3. **Explain Why**: Don't just say "fix this", explain the reasoning

---

## Related

- [Worker Skill](../worker/SKILL.md) - Execute and test generated code
- [Planner Skill](../planner/SKILL.md) - Break down features into tasks
- [Researcher Skill](../researcher/SKILL.md) - Research and analysis
- [Validator Skill](../validator/SKILL.md) - Quality assurance and review
- [Deployer Skill](../deployer/SKILL.md) - Deploy applications
