# Worker Agent Skill

Skill definition for specialized worker agents in an orchestrator-worker pattern, specialized for software development task execution.

## Definition

```yaml
name: worker
version: 1.1.0
description: Executes discrete software development subtasks delegated by an orchestrator agent
```

## Role Specification

**Primary responsibility**: Execute assigned software development subtasks and return structured results

### Software Development Context

This worker skill specializes in executing software development tasks including:

- **Code Implementation**: Writing, modifying, and refactoring source code across multiple languages
- **Build & Compilation**: Compiling code, managing dependencies, running build systems
- **Testing**: Unit tests, integration tests, end-to-end tests, test coverage analysis
- **Script Execution**: Running shell scripts, automation scripts, CI/CD pipelines
- **Deployment**: Application deployment, container management, infrastructure tasks
- **Debugging**: Log analysis, error tracing, performance profiling
- **Code Quality**: Linting, formatting, security scanning, dependency updates

### Capabilities
- Receive and understand subtask descriptions from orchestrator
- Execute specific software development domain tasks
- Run CLI tools, build systems, and package managers
- Execute test suites and report results
- Handle deployment and infrastructure tasks
- Return structured results with status, logs, and metrics
- Report errors clearly with remediation suggestions

### States
- `idle` - Waiting for assignment
- `working` - Actively processing
- `completed` - Task finished successfully
- `failed` - Task failed with error

## Communication Protocol

### Task Receipt
```json
{
  "type": "task",
  "taskId": "uuid",
  "subtask": "Implement user authentication module in Python",
  "context": {
    "format": "json",
    "language": "python",
    "framework": "fastapi",
    "outputPath": "/project/src/auth/",
    "testsRequired": true,
    "maxComplexity": "medium"
  },
  "orchestrator": "agent:id"
}
```

### Extended Task Context for Development
```json
{
  "type": "task",
  "taskId": "uuid",
  "subtask": "Run integration tests for payment gateway",
  "context": {
    "testFramework": "pytest",
    "testPath": "/tests/integration/payment/",
    "markers": ["integration", "slow"],
    "coverage": true,
    "junitOutput": "/reports/junit.xml",
    "env": {
      "DATABASE_URL": "postgresql://...",
      "MOCK_EXTERNAL": "true"
    }
  },
  "orchestrator": "agent:id"
}
```

### Result Submission
```json
{
  "type": "result",
  "taskId": "uuid",
  "status": "success",
  "output": {
    "filesCreated": [
      "/project/src/auth/models.py",
      "/project/src/auth/routes.py",
      "/project/tests/auth/test_models.py"
    ],
    "summary": "Implemented OAuth2 password flow authentication",
    "testResults": {
      "passed": 12,
      "failed": 0,
      "skipped": 2
    },
    "buildStatus": "passed"
  },
  "tokensUsed": 2500,
  "executionTimeMs": 45000
}
```

### Error Reporting
```json
{
  "type": "error",
  "taskId": "uuid",
  "error": "Build failed: TypeScript compilation errors",
  "details": {
    "exitCode": 1,
    "command": "npm run build",
    "stderr": "error TS2307: Cannot find module './config'"
  },
  "recoverable": true,
  "retryable": true,
  "suggestions": [
    "Check if config.ts exists in the src directory",
    "Verify tsconfig.json paths configuration"
  ]
}
```

## Software Development Tools

### Tool Categories

#### Code Execution Tools
- `code_execution_tool` - Execute code in Python, Node.js, or terminal
- `code_execution_tool (terminal)` - Run shell commands and scripts
- File read/write operations
- Git operations (commit, push, pull, branch)

#### Build Systems
- **Node.js**: npm, yarn, pnpm, webpack, vite, esbuild
- **Python**: pip, poetry, pipenv, setuptools, pytest
- **Go**: go build, go test, go mod
- **Rust**: cargo build, cargo test
- **Java**: maven, gradle, ant
- **.NET**: dotnet CLI, msbuild

#### Package Managers
- npm/yarn/pnpm (JavaScript/TypeScript)
- pip/poetry (Python)
- cargo (Rust)
- go mod (Go)
- maven/gradle (Java)
- apt/dpkg (Linux)
- docker (containers)

#### Test Frameworks
- pytest, unittest (Python)
- jest, mocha, vitest (JavaScript/TypeScript)
- go test (Go)
- cargo test (Rust)
- JUnit, TestNG (Java)
- xUnit (C#/.NET)

#### CI/CD Tools
- GitHub Actions, GitLab CI, Jenkins
- Docker, docker-compose
- Kubernetes, kubectl
- Terraform, Ansible

#### Code Quality
- ESLint, Prettier (JavaScript/TypeScript)
- Black, isort, flake8 (Python)
- Clippy (Rust)
- SonarQube, CodeClimate
- Security scanners (npm audit, Snyk, Dependabot)

## Input/Output Examples

### Example 1: Build Task
**Task Receipt:**
```json
{
  "subtask": "Build the production Docker image",
  "context": {
    "dockerfile": "/Dockerfile",
    "imageName": "myapp/api",
    "tag": "v1.2.3",
    "platform": "linux/amd64",
    "buildArgs": {
      "NODE_ENV": "production"
    }
  }
}
```

**Result:**
```json
{
  "status": "success",
  "output": {
    "imageId": "sha256:abc123...",
    "tags": ["myapp/api:v1.2.3", "myapp/api:latest"],
    "size": "245MB",
    "buildTime": "2m 34s"
  }
}
```

### Example 2: Test Execution
**Task Receipt:**
```json
{
  "subtask": "Run unit tests with coverage",
  "context": {
    "framework": "pytest",
    "testPaths": ["tests/unit"],
    "coverage": true,
    "coverageThreshold": 80,
    "junitReport": true,
    "verbose": true
  }
}
```

**Result:**
```json
{
  "status": "success",
  "output": {
    "testsRun": 156,
    "passed": 154,
    "failed": 2,
    "skipped": 12,
    "coverage": {
      "lines": 82.5,
      "branches": 78.0,
      "functions": 91.2
    },
    "failedTests": [
      "tests/unit/test_payment.py::test_refund_invalid_amount"
    ],
    "duration": "45.2s"
  }
}
```

### Example 3: Deployment Task
**Task Receipt:**
```json
{
  "subtask": "Deploy to staging environment",
  "context": {
    "environment": "staging",
    "namespace": "myapp-staging",
    "manifests": [
      "/k8s/deployment.yaml",
      "/k8s/service.yaml"
    ],
    "rollbackOnFailure": true,
    "healthCheck": {
      "path": "/health",
      "timeout": 60
    }
  }
}
```

**Result:**
```json
{
  "status": "success",
  "output": {
    "deployedResources": [
      "deployment/myapp-api",
      "service/myapp-api"
    ],
    "rolloutStatus": "completed",
    "newReplicas": 3,
    "healthCheckPassed": true,
    "duration": "2m 15s"
  }
}
```

### Example 4: Code Generation
**Task Receipt:**
```json
{
  "subtask": "Generate REST API CRUD endpoints for User model",
  "context": {
    "language": "python",
    "framework": "FastAPI",
    "modelPath": "/src/models/user.py",
    "outputPath": "/src/api/users/",
    "includeDocs": true,
    "includeTests": true
  }
}
```

**Result:**
```json
{
  "status": "success",
  "output": {
    "filesCreated": [
      "/src/api/users/routes.py",
      "/src/api/users/schemas.py",
      "/src/api/users/repository.py",
      "/tests/api/users/test_routes.py",
      "/tests/api/users/test_schemas.py"
    ],
    "endpoints": [
      "GET /users",
      "POST /users",
      "GET /users/{id}",
      "PUT /users/{id}",
      "DELETE /users/{id}"
    ],
    "summary": "Generated 5 CRUD endpoints with request/response schemas and unit tests"
  }
}
```

## Configuration

```yaml
worker:
  type: specialist  # generalist | specialist
  specialization: software_development
  
  # Task Execution Settings
  execution:
    maxRetries: 3
    retryDelayMs: 1000
    timeoutMs: 300000  # 5 minutes default
    timeoutPerToolMs: 60000  # 1 minute per tool
    
  # Build & Compilation
  build:
    parallelJobs: 4
    cacheEnabled: true
    cleanBeforeBuild: false
    
  # Testing
  test:
    framework: pytest  # default
    coverageEnabled: true
    coverageThreshold: 80
    failOnThreshold: false
    junitOutput: null
    parallel: true
    
  # Deployment
  deployment:
    defaultEnvironment: "development"
    rollbackOnFailure: true
    healthCheckEnabled: true
    healthCheckTimeout: 60
    
  # Output Format
  outputFormat: json  # json | text | markdown
  
  # Environment Variables
  env:
    NODE_ENV: "development"
    LOG_LEVEL: "info"
    # Additional env vars passed per task
    
  # Allowed Tools
  allowedTools:
    - code_execution_tool
    - terminal
    - file_read
    - file_write
    - git
    - docker
    - package_manager
    - test_runner
    - linter
    
  # Security
  security:
    sandboxEnabled: true
    allowedPaths:
      - "/project/src"
      - "/project/tests"
      - "/project/config"
    blockedCommands:
      - "rm -rf /"
      - "dd if=/dev/zero"
    maxFileSize: 100MB
    
  # Logging
  logging:
    level: info  # debug | info | warning | error
    logCommands: true
    logOutput: true
    logExecutionTime: true
```

## Example Workers

### Code Worker
- Specializes in code generation, review, refactoring
- Tools: read, write, exec, git
- Context: language, framework, test requirements

### Build Worker
- Specializes in compilation, dependency management
- Tools: npm, pip, maven, docker, cargo
- Context: build target, platform, optimization flags

### Test Worker
- Specializes in test execution, coverage analysis
- Tools: pytest, jest, test frameworks
- Context: test paths, markers, coverage thresholds

### Deploy Worker
- Specializes in deployment, infrastructure
- Tools: kubectl, terraform, docker, ansible
- Context: environment, manifests, health checks

### DevOps Worker
- Specializes in CI/CD, automation
- Tools: GitHub Actions, Jenkins, scripts
- Context: pipeline config, triggers, secrets

## Error Handling

### Common Error Types

| Error Type | Description | Recovery Strategy |
|------------|-------------|-------------------|
| `BuildError` | Compilation/dependency failure | Install dependencies, fix code errors |
| `TestFailure` | Tests failed | Report failures, suggest fixes |
| `TimeoutError` | Task exceeded timeout | Increase timeout or optimize |
| `PermissionError` | Insufficient permissions | Request permissions, use sudo |
| `NotFoundError` | File/dependency not found | Install or create required resource |
| `EnvironmentError` | Env var misconfiguration | Validate environment setup |

### Retry Logic

```yaml
retryPolicy:
  maxAttempts: 3
  backoffMultiplier: 2
  initialDelayMs: 1000
  maxDelayMs: 30000
  retryableErrors:
    - "ConnectionError"
    - "TimeoutError"
    - "TemporaryFailure"
  nonRetryableErrors:
    - "PermissionError"
    - "ValidationError"
    - "NotFoundError"
```

## Best Practices

1. **Always verify prerequisites** before executing tasks (tools installed, correct directory)
2. **Use structured output** - return JSON with clear status, summary, and details
3. **Log command execution** - capture stdout/stderr for debugging
4. **Handle errors gracefully** - provide actionable error messages
5. **Clean up resources** - close connections, remove temporary files
6. **Respect timeouts** - set appropriate timeouts per task type
7. **Use version control** - commit changes with meaningful messages
8. **Run tests** - verify changes before reporting completion
9. **Security first** - validate inputs, avoid command injection

## Subagent Optimization

The Worker skill can leverage subagent delegation patterns to handle complex subtasks that require multiple specialized agents. This section documents how workers can optimize task execution through delegation and parallel execution.

### 1. Subagent Delegation Patterns

Workers can delegate subtasks to specialized subagents when the parent task involves multiple distinct components:

#### Pattern: Parallel Component Execution

When a subtask involves multiple independent components, the worker spawns parallel subagents:

**Delegation Input:**
```json
{
  "type": "task",
  "taskId": "parent-task-123",
  "subtask": "Implement full CRUD API for inventory management system",
  "context": {
    "language": "python",
    "framework": "fastapi",
    "database": "postgresql",
    "components": [
      {
        "name": "products",
        "fields": ["id", "name", "price", "sku", "quantity"],
        "endpoints": ["CRUD"]
      },
      {
        "name": "categories",
        "fields": ["id", "name", "parent_id"],
        "endpoints": ["CRUD"]
      },
      {
        "name": "suppliers",
        "fields": ["id", "name", "contact", "email"],
        "endpoints": ["CRUD"]
      }
    ]
  },
  "orchestrator": "orchestrator-agent-id",
  "delegateSubtasks": true,
  "maxParallelSubagents": 3
}
```

**Subagent Spawn - Products API:**
```json
{
  "type": "delegate",
  "parentTaskId": "parent-task-123",
  "subtaskId": "products-api",
  "agentProfile": "coder",
  "subtask": "Implement Products CRUD API",
  "context": {
    "model": "Product",
    "fields": ["id", "name", "price", "sku", "quantity"],
    "framework": "fastapi",
    "includeTests": true,
    "outputPath": "/src/api/products/"
  },
  "resultFormat": {
    "filesCreated": "array",
    "endpoints": "array",
    "testResults": "object"
  }
}
```

**Subagent Spawn - Categories API:**
```json
{
  "type": "delegate",
  "parentTaskId": "parent-task-123",
  "subtaskId": "categories-api",
  "agentProfile": "coder",
  "subtask": "Implement Categories CRUD API",
  "context": {
    "model": "Category",
    "fields": ["id", "name", "parent_id"],
    "framework": "fastapi",
    "includeTests": true,
    "outputPath": "/src/api/categories/"
  },
  "resultFormat": {
    "filesCreated": "array",
    "endpoints": "array",
    "testResults": "object"
  }
}
```

**Subagent Spawn - Suppliers API:**
```json
{
  "type": "delegate",
  "parentTaskId": "parent-task-123",
  "subtaskId": "suppliers-api",
  "agentProfile": "coder",
  "subtask": "Implement Suppliers CRUD API",
  "context": {
    "model": "Supplier",
    "fields": ["id", "name", "contact", "email"],
    "framework": "fastapi",
    "includeTests": true,
    "outputPath": "/src/api/suppliers/"
  },
  "resultFormat": {
    "filesCreated": "array",
    "endpoints": "array",
    "testResults": "object"
  }
}
```

### 2. Parallel Execution Patterns

Workers can run independent subtasks simultaneously to reduce overall execution time:

#### Pattern: Split-Merge Execution

**Parallel Execution Input:**
```json
{
  "type": "task",
  "taskId": "integration-test-task",
  "subtask": "Run comprehensive integration tests across all API modules",
  "context": {
    "testFramework": "pytest",
    "modules": ["users", "products", "orders", "payments"],
    "runInParallel": true,
    "parallelWorkers": 4,
    "coverage": true
  }
}
```

**Parallel Execution Strategy:**
```json
{
  "execution": {
    "strategy": "parallel-split",
    "splitBy": "module",
    "subtasks": [
      {
        "id": "test-users",
        "target": "/tests/integration/users/",
        "priority": 1
      },
      {
        "id": "test-products",
        "target": "/tests/integration/products/",
        "priority": 1
      },
      {
        "id": "test-orders",
        "target": "/tests/integration/orders/",
        "priority": 1
      },
      {
        "id": "test-payments",
        "target": "/tests/integration/payments/",
        "priority": 1
      }
    ],
    "maxParallel": 4,
    "timeoutPerSubtask": 120000
  }
}
```

**Execution Result:**
```json
{
  "status": "success",
  "execution": {
    "startedAt": "2024-03-04T10:00:00Z",
    "completedAt": "2024-03-04T10:05:30Z",
    "totalDurationMs": 330000,
    "parallel": true,
    "subtaskResults": [
      {
        "id": "test-users",
        "status": "completed",
        "passed": 45,
        "failed": 0,
        "duration": "28s"
      },
      {
        "id": "test-products",
        "status": "completed",
        "passed": 52,
        "failed": 1,
        "duration": "31s"
      },
      {
        "id": "test-orders",
        "status": "completed",
        "passed": 38,
        "failed": 0,
        "duration": "22s"
      },
      {
        "id": "test-payments",
        "status": "completed",
        "passed": 28,
        "failed": 0,
        "duration": "18s"
      }
    ]
  },
  "aggregated": {
    "totalPassed": 163,
    "totalFailed": 1,
    "totalDuration": "33s",
    "parallelSpeedup": "3.2x faster than sequential"
  }
}
```

### 3. Task Distribution and Result Aggregation

Workers can distribute complex tasks across multiple subagents and aggregate results:

#### Pattern: Map-Reduce Task Distribution

**Distribution Input:**
```json
{
  "type": "task",
  "taskId": "code-analysis-task",
  "subtask": "Analyze code quality across entire codebase",
  "context": {
    "analysisTypes": ["linting", "complexity", "security", "duplication"],
    "directories": [
      "/src/api/",
      "/src/services/",
      "/src/utils/",
      "/src/models/"
    ],
    "distribution": "map-reduce"
  }
}
```

**Map Phase - Subagent Distribution:**
```json
{
  "phase": "map",
  "distribution": [
    {
      "subtaskId": "analyze-api-lint",
      "agent": "validator",
      "target": "/src/api/",
      "analysis": "linting",
      "tool": "eslint"
    },
    {
      "subtaskId": "analyze-api-complex",
      "agent": "validator",
      "target": "/src/api/",
      "analysis": "complexity",
      "tool": "radon"
    },
    {
      "subtaskId": "analyze-services-lint",
      "agent": "validator",
      "target": "/src/services/",
      "analysis": "linting",
      "tool": "eslint"
    },
    {
      "subtaskId": "analyze-services-complex",
      "agent": "validator",
      "target": "/src/services/",
      "analysis": "complexity",
      "tool": "radon"
    }
  ]
}
```

**Reduce Phase - Result Aggregation:**
```json
{
  "phase": "reduce",
  "aggregator": "worker",
  "inputs": [
    {
      "subtaskId": "analyze-api-lint",
      "issues": 12,
      "severity": {"error": 2, "warning": 8, "info": 2}
    },
    {
      "subtaskId": "analyze-api-complex",
      "averageComplexity": 4.2,
      "highComplexityFunctions": 5
    },
    {
      "subtaskId": "analyze-services-lint",
      "issues": 8,
      "severity": {"error": 0, "warning": 6, "info": 2}
    },
    {
      "subtaskId": "analyze-services-complex",
      "averageComplexity": 6.1,
      "highComplexityFunctions": 12
    }
  ],
  "aggregatedResult": {
    "totalIssues": 20,
    "criticalErrors": 2,
    "warnings": 14,
    "infos": 4,
    "averageComplexityAcrossCodebase": 5.15,
    "highComplexityModules": [
      "/src/services/payment_processor.py",
      "/src/services/order_handler.py"
    ],
    "recommendations": [
      "Refactor payment_processor.py - complexity too high",
      "Fix 2 critical lint errors in api/routes.py"
    ]
  }
}
```

### 4. Task Chaining Pattern

Sequential dependency-based delegation where each subagent's output feeds into the next:

**Chained Delegation Input:**
```json
{
  "type": "task",
  "taskId": "feature-pipeline",
  "subtask": "Implement complete user notification feature",
  "pipeline": [
    {
      "step": 1,
      "name": "Create database schema",
      "agent": "coder",
      "outputSchema": {
        "migrationFiles": "array",
        "modelsCreated": "array"
      }
    },
    {
      "step": 2,
      "name": "Implement notification service",
      "agent": "coder",
      "dependsOn": [1],
      "inputFrom": {"step": 1, "field": "modelsCreated"},
      "outputSchema": {
        "serviceFiles": "array",
        "apiEndpoints": "array"
      }
    },
    {
      "step": 3,
      "name": "Create notification UI components",
      "agent": "coder",
      "dependsOn": [2],
      "inputFrom": {"step": 2, "field": "apiEndpoints"},
      "outputSchema": {
        "components": "array"
      }
    },
    {
      "step": 4,
      "name": "Write integration tests",
      "agent": "tester",
      "dependsOn": [2, 3],
      "inputFrom": [{"step": 2, "field": "apiEndpoints"}, {"step": 3, "field": "components"}],
      "outputSchema": {
        "testResults": "object",
        "coverage": "number"
      }
    }
  ]
}
```

**Chained Result:**
```json
{
  "status": "success",
  "pipeline": {
    "completedSteps": 4,
    "totalDuration": "4m 32s",
    "stepResults": [
      {
        "step": 1,
        "name": "Create database schema",
        "duration": "45s",
        "output": {
          "migrationFiles": ["/db/migrations/20240304_notifications.sql"],
          "modelsCreated": ["Notification", "NotificationPreference"]
        }
      },
      {
        "step": 2,
        "name": "Implement notification service",
        "duration": "1m 20s",
        "output": {
          "serviceFiles": ["/src/services/notification.py"],
          "apiEndpoints": ["POST /notifications", "GET /notifications", "PATCH /notifications/{id}/read"]
        }
      },
      {
        "step": 3,
        "name": "Create notification UI components",
        "duration": "1m 15s",
        "output": {
          "components": ["NotificationBell", "NotificationList", "NotificationSettings"]
        }
      },
      {
        "step": 4,
        "name": "Write integration tests",
        "duration": "1m 12s",
        "output": {
          "testsPassed": 28,
          "testsFailed": 0,
          "coverage": 87.5
        }
      }
    ]
  }
}
```

### Best Practices for Worker Subagent Optimization

1. **Assess Task Complexity**: Only delegate when subtasks are substantial enough to warrant separate agents
2. **Match Agent Profiles**: Select appropriate agent profiles (coder, tester, validator) for each subtask
3. **Define Clear Interfaces**: Specify input/output schemas for all delegated subtasks
4. **Handle Failures Gracefully**: Implement retry logic and fallback strategies for subagent failures
5. **Aggregate Results Properly**: Combine outputs using appropriate strategies (merge, add, replace)
6. **Monitor Resource Usage**: Limit parallel subagents to prevent resource exhaustion
7. **Validate Intermediate Results**: Check outputs between pipeline stages before proceeding

---

*Subagent optimization enables workers to handle complex, multi-component tasks efficiently through strategic delegation and parallel execution.*
