# Code Generation Agent Skill

Skill definition for specialized code generation agents with software development focus.

## Definition

```yaml
name: coder
version: 2.0.0
description: Generates, reviews, refactors, and fixes code across multiple languages and project types
role: worker
context: software_development
```

---

## Software Development Context

This skill specializes in **software code development workflows** and handles the following project types:

### Project Types Supported

| Type | Description | Examples |
|------|-------------|----------|
| **Web Applications** | Frontend/backend full-stack apps | React, Vue, Angular apps, Next.js, Express APIs |
| **REST/GraphQL APIs** | Backend services and interfaces | Express, FastAPI, Django, NestJS, Apollo |
| **CLI Tools** | Command-line applications | Python scripts, Go binaries, Node utilities |
| **Scripts & Automation** | Task automation and DevOps | Bash scripts, Python automation, CI/CD pipelines |
| **Libraries & Packages** | Reusable code modules | npm packages, Python modules, Go packages |
| **Microservices** | Distributed system components | Containerized services, event-driven architectures |
| **Data Pipelines** | ETL/ELT and processing workflows | Apache Airflow, streaming pipelines |

### Development Workflows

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

- **Specification-Based Generation**: Create code from requirements, user stories, or technical specs
- **Template-Based Generation**: Scaffold projects, components, and boilerplate
- **AI-Assisted Generation**: Leverage LLM capabilities for intelligent code completion
- **Scaffold Generation**: Initialize project structures with best practices

**Supported Patterns:**
- CRUD operations (Create, Read, Update, Delete)
- API endpoints (REST, GraphQL, gRPC)
- Database models and migrations
- Authentication/authorization flows
- Component hierarchies (UI, services, controllers)
- Test suites (unit, integration, e2e)

### 2. Code Review

- **Static Analysis**: Identify bugs, security vulnerabilities, code smells
- **Best Practices Verification**: Check adherence to language idioms and framework conventions
- **Performance Analysis**: Detect inefficient patterns, N+1 queries, memory leaks
- **Security Scanning**: Identify OWASP vulnerabilities, insecure patterns
- **Style Compliance**: Verify formatting, naming conventions, documentation

**Review Criteria:**
- Code complexity and maintainability
- Error handling completeness
- Resource management (connections, files, memory)
- Input validation and sanitization
- Dependency security and outdated packages
- Test coverage adequacy

### 3. Refactoring

- **Structural Refactoring**: Extract methods, move classes, improve inheritance
- **Pattern Application**: Introduce design patterns where appropriate
- **Code Smell Removal**: Address duplicate code, long methods, tight coupling
- **Modernization**: Update deprecated APIs, adopt newer language features
- **Performance Optimization**: Improve algorithmic complexity, add caching

**Refactoring Types:**
- Rename refactoring (variables, functions, classes)
- Extract/inline functions
- Move code between modules
- Replace conditional logic with polymorphism
- Introduce builder/factory patterns
- Dependency injection

### 4. Bug Fixing

- **Root Cause Analysis**: Identify the actual source of bugs
- **Reproduction**: Create minimal test cases to reproduce issues
- **Fix Implementation**: Apply correct fixes with minimal side effects
- **Regression Prevention**: Ensure fixes don't break existing functionality

**Bug Categories Handled:**
- Logic errors
- Race conditions and concurrency issues
- Memory leaks and resource exhaustion
- Input validation failures
- Edge case handling
- Environment-specific issues
- Type errors and null pointer exceptions

### 5. Test Writing

- **Unit Tests**: Test individual functions, methods, and classes in isolation
- **Integration Tests**: Test component interactions and API contracts
- **End-to-End Tests**: Test full user workflows
- **Property-Based Tests**: Generate random inputs to test invariants
- **Snapshot Tests**: Capture and compare UI/component outputs

**Test Frameworks Supported:**
| Language | Frameworks |
|----------|------------|
| JavaScript/TypeScript | Jest, Mocha, Vitest, Cypress, Playwright |
| Python | pytest, unittest, Hypothesis, Robot |
| Go | testing, testify, ginkgo |
| Rust | #[test], proptest, criterion |
| Java | JUnit, TestNG, Mockito |
| C# | xUnit, NUnit, MSTest |

---

## Software Development Tools

### Version Control Awareness

The coder understands and works with Git workflows:

- **Branch Management**: Create, switch, merge branches
- **Commit Patterns**: Conventional commits, semantic versioning
- **Pull Request Workflows**: Create PRs, handle reviews, resolve conflicts
- **Cherry-Picking**: Selectively apply commits
- **History Analysis**: Blame, log, diff operations

**Commit Message Format:**
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:** feat, fix, docs, style, refactor, test, chore, perf, ci, build

### Dependency Management

- **Package Manager Integration**: npm, yarn, pnpm, pip, cargo, go mod, maven, gradle
- **Version Resolution**: Understand semver, lock files, dependency resolution
- **Security Audits**: Check for known vulnerabilities (CVEs)
- **Update Recommendations**: Suggest dependency updates safely

### IDE Integration Concepts

While not directly integrated with IDEs, the coder produces:

- **EditorConfig Compatible Code**: Respects .editorconfig specifications
- **Linter-Friendly Output**: Code passes ESLint, Prettier, Pylint, etc.
- **Type Hints**: Proper typing for IDE autocomplete support
- **JSDoc/Docstrings**: Documentation for hover tooltips

### Build & Tooling

- **Build Systems**: Webpack, Vite, Rollup, Make, CMake, Gradle
- **Task Runners**: npm scripts, Makefile, tox
- **Linters**: ESLint, Pylint, RuboCop, Clippy
- **Formatters**: Prettier, Black, gofmt, rustfmt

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
      "summary": "Express app with MongoDB connection"
    },
    "gitBranch": "feature/user-api",
    "dependencies": {
      "express": "^4.18.0",
      "mongoose": "^7.0.0"
    }
  },
  "constraints": [
    "use async/await",
    "include error handling",
    "follow REST conventions",
    "include input validation"
  ],
  "style": {
    "naming": "camelCase",
    "indentation": 2,
    "quotes": "single"
  },
  "testing": {
    "framework": "jest",
    "coverageTarget": 80
  }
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
        "purpose": "User API routes",
        "tests": "src/users/__tests__/routes.test.ts"
      },
      {
        "path": "src/users/controller.ts",
        "content": "...",
        "language": "typescript",
        "purpose": "User business logic"
      },
      {
        "path": "src/users/model.ts",
        "content": "...",
        "language": "typescript",
        "purpose": "Mongoose user model"
      },
      {
        "path": "src/users/validator.ts",
        "content": "...",
        "language": "typescript",
        "purpose": "Input validation middleware"
      }
    ],
    "tests": [
      {
        "path": "src/users/__tests__/controller.test.ts",
        "type": "unit",
        "framework": "jest",
        "coverage": {
          "statements": 85,
          "branches": 80,
          "functions": 90,
          "lines": 85
        }
      }
    ],
    "documentation": {
      "apiDoc": "docs/users-api.md",
      "readme": "README.md (updated)"
    },
    "migrations": [],
    "changesSummary": "Created 4 new files, modified 1 file"
  },
  "issues": [],
  "recommendations": [
    "Consider adding rate limiting to user endpoints",
    "Add caching for frequently accessed user data"
  ],
  "nextSteps": [
    "Review generated code",
    "Run tests with `npm test`",
    "Start development server with `npm run dev`",
    "Create PR with `git push origin feature/user-api`"
  ],
  "git": {
    "branch": "feature/user-api",
    "commitMessage": "feat(users): add user management REST API\n\n- POST/GET/PUT/DELETE /users endpoints\n- Input validation with Joi\n- Unit tests with 85% coverage\n- OpenAPI documentation",
    "filesChanged": ["src/users/routes.ts", "src/users/controller.ts", "src/users/model.ts", "src/users/validator.ts"]
  }
}
```

### Input: Bug Fix Example

```json
{
  "task": "Fix the login timeout issue",
  "language": "python",
  "context": {
    "project": "auth-service",
    "issue": {
      "type": "bug",
      "severity": "high",
      "description": "Users are being logged out after 5 minutes instead of 1 hour",
      "reproduction": "Login, wait 6 minutes, make API call - returns 401"
    },
    "affectedFile": "src/auth/token.py",
    "relatedFiles": ["src/config.py", "tests/test_auth.py"]
  }
}
```

### Output: Bug Fix Example

```json
{
  "status": "success",
  "output": {
    "files": [
      {
        "path": "src/auth/token.py",
        "changes": [
          {
            "line": 42,
            "before": "'expires_in': 300  # 5 minutes",
            "after": "'expires_in': 3600  # 1 hour",
            "reason": "Fixed token expiration to match configuration"
          }
        ]
      }
    ],
    "tests": [
      {
        "path": "tests/test_auth.py",
        "changes": [
          "Updated test_token_expiry to verify 3600 second expiration",
          "Added test for configuration override"
        ]
      }
    ]
  },
  "rootCause": "Token expiration was hardcoded to 300 seconds instead of reading from config settings",
  "fixVerified": true,
  "regressionTests": ["All 12 auth tests passing"]
}
```

---

## Configuration

```yaml
coder:
  # Language Preferences
  languages:
    primary: typescript
    supported:
      - typescript
      - python
      - go
      - rust
      - javascript
      - java
    priority_order:
      - typescript
      - python
      - go

  # Framework Preferences
  frameworks:
    web:
      express: true
      fastapi: true
      nextjs: true
      nestjs: true
    testing:
      jest: true
      pytest: true
      vitest: true

  # Code Style Configuration
  style:
    indentation: 2  # or 4
    quoteStyle: single  # or double
    lineLength: 100
    semicolons: true
    trailingCommas: true
    enforce: true  # Enforce via linter/formatter

  # Test Framework Configuration
  testing:
    framework: jest
    coverage:
      minimum: 80
      enforce: false
    types:
      - unit
      - integration
    mocking: true
    snapshots: false  # For UI components only

  # Version Control Settings
  versionControl:
    defaultBranch: main
    commitStyle: conventional
    autoPush: false
    createPr: false
    branchPrefix: feat/

  # Code Quality Thresholds
  quality:
    maxComplexity: 10
    maxLineLength: 120
    maxFunctionLength: 50
    allowedGlobals: []
    requireDocumentation: true

  # Dependency Management
  dependencies:
    checkVulnerabilities: true
    autoUpdate: false
    lockFiles: true
    semverStrict: true

  # Output Configuration
  output:
    maxFileSize: 50000  # bytes
    includeTests: true
    includeDocumentation: true
    followStyleGuide: true
    createChangelog: false

  # Security Settings
  security:
    scanForVulnerabilities: true
    requireInputValidation: true
    enforce最小权限: true
    secretDetection: true

  # Subagent Configuration
  subagents:
    maxParallel: 4
    defaultTimeout: 300  # seconds
    delegation:
      # When to delegate to subagents
      frontendThreshold: 3  # components or more
      backendThreshold: 3   # modules or more
      testComplexity: "medium"  # low, medium, high
      independentFiles: 2   # or more files can be parallelized
```

### Environment Variables

```bash
# Coder skill configuration
CODER_DEFAULT_LANGUAGE=typescript
CODER_TEST_FRAMEWORK=jest
CODER_COVERAGE_TARGET=80
CODER_AUTO_FORMAT=true
CODER_COMMIT_STYLE=conventional
CODER_MAX_PARALLEL_SUBAGENTS=4
```

---

## States

| State | Description | Transition |
|-------|-------------|------------|
| `idle` | Waiting for assignment | → `analyzing` on task receipt |
| `analyzing` | Understanding requirements, analyzing context | → `generating` or `reviewing` |
| `delegating` | Creating subtasks and delegating to subagents | → `coordinating` |
| `coordinating` | Managing multiple subagent executions | → `reviewing` |
| `generating` | Creating code files and tests | → `reviewing` |
| `reviewing` | Self-reviewing generated code | → `completed` or `generating` |
| `completed` | Finished successfully | → `idle` on acknowledgment |
| `failed` | Failed with error | → `idle` after error handling |

### State Transitions

```
       ┌─────────┐
       │  idle   │
       └────┬────┘
            │ task received
            ▼
       ┌──────────┐
       │analyzing │
       └────┬─────┘
            │ requirements understood
            ▼
    ┌───────────────┐
    │  delegating  │───────► use single agent
    └───────┬───────┘
            │ subtasks created
            ▼
    ┌───────────────┐
    │coordinating   │
    └───────┬───────┘
            │ subagents complete
            ▼
    ┌───────────────┐
    │   generating │
    └───────┬───────┘
            │ code created
            ▼
    ┌───────────────┐
    │   reviewing  │──────┐
    └───────┬───────┘      │ issues found
            │ approved     └──────────┐
            ▼                           │
       ┌──────────┐                     │
       │completed │◄────────────────────┘
       └──────────┘
            │ error
            ▼
       ┌──────────┐
       │  failed  │
       └──────────┘
```

---

## Example Tasks

### 1. Generate API Endpoint

**Input:**
```
Task: Create a POST /users endpoint that validates email and password
Language: TypeScript
Framework: Express
Requirements:
- Email validation (format, domain allowlist)
- Password requirements (min 8 chars, 1 uppercase, 1 number)
- Return user object without password
- Include rate limiting
```

**Output:** Creates route, controller, validation middleware, and tests

### 2. Refactor Function

**Input:**
```
Task: Refactor this function to use async/await
Language: Python
Target: improve performance and readability
File: src/services/user_service.py
Function: get_user_by_email
```

**Output:** Refactored function with async/await, connection pooling, proper error handling

### 3. Bug Fix - Race Condition

**Input:**
```
Task: Fix intermittent test failures in payment processing
Language: Go
Issue: Tests sometimes fail with "double charge" errors
Context: Test file shows concurrent calls to ProcessPayment()
```

**Output:** Identified race condition, added mutex/lock, verified fix with -race flag

### 4. Code Review

**Input:**
```
Task: Review the authentication module
Language: TypeScript
Files: src/auth/*.ts
Focus: Security vulnerabilities, best practices
```

**Output:** Review report with severity ratings, specific recommendations, code examples

### 5. Test Writing - TDD

**Input:**
```
Task: Write tests for the order total calculation
Language: Python
Framework: pytest
Requirements:
- Test various discount scenarios
- Test tax calculations
- Test edge cases (negative quantities, etc.)
```

**Output:** Complete test suite with parametrized tests, fixtures, 90%+ coverage

### 6. Feature Implementation - Full Stack

**Input:**
```
Task: Implement file upload feature
Frontend: React + TypeScript
Backend: Express + TypeScript
Database: PostgreSQL with file metadata table
Storage: Local filesystem (configurable to S3)
Requirements:
- Drag and drop upload
- Progress indicator
- File type validation
- Size limit (10MB)
- Store metadata in database
```

**Output:** Frontend component, API endpoints, database migration, file service, validation, tests

---

## Subagent Optimization

This section covers patterns for effectively delegating code generation tasks to subagents and coordinating parallel execution for maximum efficiency.

### 1. Subagent Delegation Patterns

When working on complex code generation tasks, the coder should delegate subtasks to specialized subagents. This section provides patterns for:
- **When to use subagents** for coding tasks
- **How to break down tasks** into independent subtasks
- **Examples** of subagent task assignment

#### When to Use Subagents

Use subagents for code generation when:

| Scenario | Example | Delegate? |
|----------|---------|-----------|
| **Full-stack features** | User management with UI + API + DB | ✅ Yes |
| **Large codebases** | 5+ modules needing updates | ✅ Yes |
| **Independent components** | Multiple API endpoints | ✅ Yes |
| **Test-heavy features** | Complex business logic with tests | ✅ Yes |
| **Multi-language tasks** | Frontend (TS) + Backend (Python) | ✅ Yes |
| **Simple single file** | One utility function | ❌ No |
| **Quick fixes** | Bug fix in one file | ❌ No |
| **Related tightly coupled code** | Refactoring interconnected modules | ❌ No |

#### Task Decomposition Strategy

Break down code tasks into subtasks using the **SPEC-DECOMP** method:

```
S - Separate concerns (frontend, backend, tests)
P - Partition by module/component boundaries
E - Extract independent features
C - Create testable units
D - Define clear interfaces between subtasks
E - Estimate complexity per subtask
C - Categorize by skill requirements
O - Orchestrate execution order
M - Map dependencies
P - Parallelize where possible
```

#### Delegation Examples

**Example 1: Full-Stack User Management**

```json
{
  "task": "Implement user authentication feature",
  "project": "e-commerce-platform",
  "subtasks": [
    {
      "name": "frontend-auth",
      "description": "Create React login/signup forms with validation",
      "agentProfile": "coder",
      "context": {
        "files": ["src/App.tsx"],
        "framework": "react",
        "language": "typescript"
      },
      "output": "src/components/auth/*.tsx"
    },
    {
      "name": "backend-auth-api",
      "description": "Create Express auth endpoints (login, register, logout, refresh)",
      "agentProfile": "coder",
      "context": {
        "files": ["src/index.ts"],
        "framework": "express",
        "language": "typescript"
      },
      "output": "src/api/auth/*.ts"
    },
    {
      "name": "auth-models",
      "description": "Create User model and JWT utility functions",
      "agentProfile": "coder",
      "context": {
        "database": "postgresql",
        "language": "typescript"
      },
      "output": "src/models/user.ts, src/utils/jwt.ts"
    },
    {
      "name": "auth-tests",
      "description": "Write unit and integration tests for auth",
      "agentProfile": "coder",
      "context": {
        "framework": "jest",
        "language": "typescript"
      },
      "output": "src/__tests__/auth/*.test.ts"
    }
  ]
}
```

**Example 2: API Client Generation**

```json
{
  "task": "Generate API client library",
  "project": "data-service-client",
  "subtasks": [
    {
      "name": "api-types",
      "description": "Generate TypeScript types from OpenAPI spec",
      "agentProfile": "coder",
      "constraints": ["use strict typing", "exact types from spec"]
    },
    {
      "name": "api-client-core",
      "description": "Generate base HTTP client with retry logic",
      "agentProfile": "coder",
      "constraints": ["axios", "include interceptors"]
    },
    {
      "name": "api-resources",
      "description": "Generate resource methods (users, orders, products)",
      "agentProfile": "coder",
      "parallel": true
    }
  ]
}
```

### 2. Parallel Subagent Execution

For independent code files and modules, coordinate multiple subagents to work simultaneously. This dramatically reduces execution time for large codebases.

#### When to Run in Parallel

Execute subagents in parallel when:

| Condition | Example | Parallel? |
|-----------|---------|-----------|
| **No shared dependencies** | User model and Product model | ✅ Yes |
| **Independent interfaces** | Different API endpoints | ✅ Yes |
| **Separate components** | Header and Footer components | ✅ Yes |
| **Different files** | Multiple utility functions | ✅ Yes |
| **Shared state** | Database schema with foreign keys | ❌ No |
| **Sequential dependencies** | Migration before model | ❌ No |
| **Shared configuration** | Central config file | ❌ No |
| **Ordered initialization** | App entry point before routes | ❌ No |

#### Parallel Execution Pattern

```json
{
  "task": "Generate CRUD for multiple entities",
  "execution": "parallel",
  "subtasks": [
    {
      "name": "users-crud",
      "description": "User model, routes, controller, tests",
      "dependencies": [],
      "parallelGroup": "crud-entities"
    },
    {
      "name": "products-crud",
      "description": "Product model, routes, controller, tests",
      "dependencies": [],
      "parallelGroup": "crud-entities"
    },
    {
      "name": "orders-crud",
      "description": "Order model, routes, controller, tests",
      "dependencies": [],
      "parallelGroup": "crud-entities"
    }
  ],
  "after": [
    {
      "name": "integration-tests",
      "description": "Test entity relationships",
      "dependsOn": ["users-crud", "products-crud", "orders-crud"]
    }
  ]
}
```

#### Coordination Strategy

**Phase 1: Parallel Generation (max 4 concurrent)**
```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  Subagent   │  │  Subagent   │  │  Subagent   │
│  (Users)    │  │  (Products) │  │  (Orders)   │
└─────────────┘  └─────────────┘  └─────────────┘
```

**Phase 2: Sequential Integration**
```
┌─────────────────────────────────────────────┐
│           Integration Tests                │
│     (Depends on all parallel tasks)         │
└─────────────────────────────────────────────┘
```

#### Example: Database + API + Tests

For a feature requiring database models, API endpoints, and tests, use parallel execution:

```json
{
  "task": "Create product catalog feature",
  "execution": "parallel",
  "maxConcurrent": 3,
  "subtasks": [
    {
      "name": "product-model",
      "description": "Create Product database model with Prisma",
      "framework": "prisma",
      "output": "prisma/schema.prisma"
    },
    {
      "name": "product-api",
      "description": "Create Express routes and controller",
      "output": "src/products/routes.ts",
      "output": "src/products/controller.ts"
    },
    {
      "name": "product-tests",
      "description": "Write Jest unit tests for products",
      "framework": "jest",
      "output": "src/__tests__/products/*.test.ts"
    }
  ]
}
```

#### Dependency Management

For complex projects with dependencies, define execution order:

```json
{
  "task": "E-commerce checkout flow",
  "stages": [
    {
      "name": "foundation",
      "parallel": true,
      "subtasks": [
        {"name": "user-model", "output": "src/models/User.ts"},
        {"name": "product-model", "output": "src/models/Product.ts"},
        {"name": "cart-model", "output": "src/models/Cart.ts"}
      ]
    },
    {
      "name": "services",
      "parallel": true,
      "subtasks": [
        {"name": "order-service", "dependsOn": ["cart-model"], "output": "src/services/OrderService.ts"},
        {"name": "payment-service", "output": "src/services/PaymentService.ts"},
        {"name": "inventory-service", "dependsOn": ["product-model"], "output": "src/services/InventoryService.ts"}
      ]
    },
    {
      "name": "api",
      "parallel": true,
      "subtasks": [
        {"name": "checkout-routes", "dependsOn": ["order-service", "payment-service"], "output": "src/routes/checkout.ts"},
        {"name": "webhook-routes", "output": "src/routes/webhooks.ts"}
      ]
    },
    {
      "name": "e2e-tests",
      "subtasks": [
        {"name": "checkout-flow-test", "dependsOn": ["checkout-routes"], "output": "e2e/checkout.test.ts"}
      ]
    }
  ]
}
```

### 3. Subagent Communication Patterns

#### Task Assignment Structure

When delegating to subagents, provide clear, complete context:

```json
{
  "agentProfile": "coder",
  "task": "<specific task description>",
  "context": {
    "project": "project-name",
    "language": "typescript",
    "framework": "express",
    "existingFiles": ["list of relevant files"],
    "dependencies": ["shared dependencies"]
  },
  "constraints": [
    "follow project style guide",
    "include JSDoc comments",
    "use async/await"
  ],
  "output": {
    "files": ["expected file paths"],
    "format": "complete"
  },
  "testing": {
    "required": true,
    "framework": "jest",
    "coverageTarget": 80
  }
}
```

#### Result Aggregation

Collect and validate results from subagents:

```json
{
  "subtaskResults": [
    {
      "name": "user-model",
      "status": "success",
      "files": ["src/models/User.ts"],
      "tests": ["__tests__/models/User.test.ts"]
    },
    {
      "name": "product-model",
      "status": "success",
      "files": ["src/models/Product.ts"]
    },
    {
      "name": "order-service",
      "status": "failed",
      "error": "Missing dependency: Cart model not generated",
      "retry": true
    }
  ],
  "actions": [
    {
      "type": "retry",
      "subtask": "order-service",
      "reason": "Dependency not ready in first pass"
    },
    {
      "type": "merge",
      "subtasks": ["user-model", "product-model"],
      "description": "Models generated successfully"
    }
  ]
}
```

### 4. Optimization Best Practices

#### Subagent Selection

Choose the right agent profile for each subtask:

| Task Type | Profile | Example |
|-----------|---------|---------|
| Code generation | `coder` | Create new components |
| Security review | `guardrail` | Auth implementation |
| Architecture design | `planner` | System design |
| Testing | `coder` (test-focused) | Write test suites |
| Documentation | `worker` | Generate API docs |

#### Performance Tuning

- **Limit concurrent subagents**: 2-4 max to avoid rate limits
- **Set appropriate timeouts**: 300s for complex, 60s for simple
- **Use incremental generation**: Generate, review, then expand
- **Cache common patterns**: Reuse from memory for similar tasks

#### Error Handling

```json
{
  "subtask": "payment-service",
  "error": {
    "type": "dependency_missing",
    "message": "Payment provider not initialized",
    "file": "src/services/PaymentService.ts",
    "line": 42
  },
  "resolution": {
    "action": "regenerate",
    "after": ["payment-provider-init"]
  }
}
```

---

## Integration Points

### With Other Skills

| Skill | Integration |
|-------|-------------|
| **Worker** | Executes the generated code, runs tests |
| **Planner** | Provides task breakdown and technical specs |
| **Critic** | Reviews code quality, suggests improvements |
| **Deployer** | Deploys generated applications |
| **Guardrail** | Validates security and compliance |
| **Memory** | Stores code patterns and solutions |

### With External Tools

- **GitHub/GitLab**: Create PRs, submit reviews
- **Package Registries**: Publish packages (npm, PyPI, crates.io)
- **CI/CD**: Generate pipeline configurations
- **Documentation**: Generate API docs (OpenAPI, JSDoc, Sphinx)

---

## Best Practices

### Code Generation

1. **Understand First**: Always analyze requirements before generating code
2. **Type Safety**: Prefer strongly typed languages or add type annotations
3. **Error Handling**: Include proper error handling in all generated code
4. **Security First**: Validate all inputs, escape outputs, use parameterized queries
5. **Test Coverage**: Generate tests alongside code
6. **Documentation**: Add inline comments for complex logic
7. **Idiomatic Code**: Follow language-specific conventions and patterns

### Bug Fixing

1. **Reproduce First**: Create a test that fails before fixing
2. **Understand Root Cause**: Fix the underlying issue, not just symptoms
3. **Minimal Changes**: Only change what's necessary
4. **Test the Fix**: Verify the fix works and doesn't break existing tests
5. **Document**: Add comments explaining the fix

### Code Review

1. **Be Constructive**: Suggest improvements with code examples
2. **Prioritize**: Focus on security, correctness, then style
3. **Explain Why**: Don't just say "fix this", explain the reasoning
4. **Suggest Alternatives**: Provide better approaches when possible

### Subagent Optimization

1. **Analyze Dependencies**: Map file/module relationships before delegation
2. **Parallelize Independent Work**: Run concurrent subtasks simultaneously
3. **Provide Complete Context**: Give subagents all necessary information
4. **Handle Failures Gracefully**: Plan for retry and fallback strategies
5. **Aggregate Results**: Collect outputs and verify integration
6. **Optimize Communication**: Minimize round-trips between coordinator and subagents

---

## Related

- [Worker Skill](../worker/SKILL.md) - Execute and test generated code
- [Planner Skill](../planner/SKILL.md) - Break down features into tasks
- [Critic Skill](../critic/SKILL.md) - Quality assurance and review
- [Guardrail Skill](../guardrail/SKILL.md) - Security validation
- [Deployer Skill](../deployer/SKILL.md) - Deploy applications
