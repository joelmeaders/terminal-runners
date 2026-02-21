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
