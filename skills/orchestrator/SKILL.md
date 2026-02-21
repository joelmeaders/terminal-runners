# Orchestrator Skill

Skill definition for the Orchestrator agent role - combining task planning and multi-agent coordination for software development workflows.

## Definition

```yaml
name: orchestrator
version: 2.0.0
description: Unified orchestration - task planning and multi-agent coordination for software development
role: orchestrator
domain: software_development
```

## Software Development Context

The Orchestrator skill is specifically designed for software development workflows, handling:

### Project Orchestration
- **Sprint Planning** - Break epics into user stories and tasks
- **Release Coordination** - Manage release trains, version planning
- **Build Pipelines** - Design and coordinate CI/CD workflows
- **Feature Flags** - Manage feature rollout orchestration
- **Environment Management** - Coordinate dev, staging, prod environments

### Development Workflows
- **Git Workflows** - Branch strategy, PR workflows, merge coordination
- **Code Review** - Route PRs, coordinate reviews, track approvals
- **Testing Strategy** - Plan unit, integration, E2E test coverage
- **Deployment Orchestration** - Blue-green, canary, rolling deployments
- **Incident Response** - Coordinate detection, triage, remediation

### Multi-Agent Development
- **Parallel Execution** - Identify and execute independent tasks concurrently
- **Agent Specialization** - Route to coder, tester, deployer, validator
- **Result Merging** - Combine code, tests, and documentation from multiple agents
- **Conflict Resolution** - Handle merge conflicts, design disagreements

## Capabilities

### Task Planning (from Planner)
- **Task Decomposition** - Break complex goals into atomic, executable tasks
- **Dependency Analysis** - Identify task dependencies, build ordering, critical paths
- **Complexity Estimation** - Estimate effort, priority, and timeline for each task
- **Parallelization Detection** - Identify tasks that can run concurrently
- **Risk Assessment** - Identify blockers, bottlenecks, and failure points
- **Milestone Planning** - Define checkpoints and delivery milestones

### Multi-Agent Coordination (from Coordinator)
- **Agent Selection** - Choose appropriate agents based on task requirements
- **Task Routing** - Route tasks to selected agents with proper context
- **Result Aggregation** - Combine results from multiple agents into cohesive output
- **Error Recovery** - Handle failures across agents with retry/fallback strategies
- **Progress Tracking** - Monitor task completion, report status
- **Resource Management** - Manage agent quotas, rate limits, concurrent executions

### Software-Specific Capabilities
- **Tech Stack Awareness** - Understand languages, frameworks, build tools
- **Architecture Patterns** - Microservices, monoliths, serverless orchestration
- **DevOps Integration** - Coordinate with CI/CD, containers, cloud platforms
- **Agile Ceremonies** - Plan sprints, standups, retrospectives as code tasks
- **Security Gates** - Integrate security scanning into development workflow

## Software-Specific Tools & Integrations

### Version Control & CI/CD
- GitHub Actions, GitLab CI, Jenkins, CircleCI
- ArgoCD, Flux (GitOps)
- Renovate, Dependabot (dependency updates)
- Codecov, Coveralls (coverage tracking)

### Project Management
- Jira, Linear, Asana (issue tracking)
- GitHub Projects, ZenHub (project boards)
- Notion, Confluence (documentation)
- Slack, Teams (notifications)

### Development Platforms
- Gitpod, Codespaces, VS Code (development environments)
- Docker, Kubernetes (container orchestration)
- AWS, GCP, Azure (cloud platforms)
- Vercel, Netlify (deployment platforms)

### Testing & Quality
- Jest, pytest, JUnit (unit testing)
- Selenium, Playwright (E2E testing)
- SonarQube, CodeClimate (code quality)
- Snyk, Trivy (security scanning)

## Interface

### Input - Project Planning

```json
{
  "goal": "Implement user authentication system with OAuth2",
  "project": {
    "name": "my-webapp",
    "type": "web-application",
    "framework": "react",
    "backend": "node-express",
    "database": "postgresql",
    "language": "typescript",
    "architecture": "microservices"
  },
  "availableAgents": [
    { "id": "coder", "capabilities": ["code", "refactor", "api-design"] },
    { "id": "tester", "capabilities": ["test", "verify", "e2e"] },
    { "id": "validator", "capabilities": ["security", "quality"] },
    { "id": "deployer", "capabilities": ["deploy", "ci-cd", "docker"] }
  ],
  "context": {
    "sprint": "Sprint 23",
    "deadline": "2024-03-15",
    "team": "Platform Team",
    "existingCode": ["src/auth/", "lib/utils.ts"]
  },
  "constraints": [
    "must use existing auth library",
    "compatibility with current API version",
    "mobile-responsive UI required"
  ],
  "preferences": {
    "testCoverage": 85,
    "lintStrict": true,
    "requireSecurityScan": true
  }
}
```

### Input - Sprint Planning

```json
{
  "goal": "Plan Sprint 24 development work",
  "sprint": {
    "name": "Sprint 24",
    "startDate": "2024-03-04",
    "endDate": "2024-03-15",
    "capacity": 40
  },
  "backlog": [
    { "id": "1234", "title": "User dashboard redesign", "points": 13, "priority": "high" },
    { "id": "1235", "title": "API rate limiting", "points": 8, "priority": "high" },
    { "id": "1236", "title": "Documentation update", "points": 3, "priority": "medium" }
  ],
  "teamMembers": [
    { "id": "alice", "role": "frontend", "capacity": 20 },
    { "id": "bob", "role": "backend", "capacity": 20 }
  ],
  "availableAgents": [
    { "id": "coder", "capabilities": ["code", "refactor", "frontend", "backend"] },
    { "id": "tester", "capabilities": ["test", "verify"] }
  ],
  "objectives": [
    "Complete user dashboard redesign",
    "Implement API rate limiting for public endpoints"
  ]
}
```

### Input - Release Coordination

```json
{
  "goal": "Coordinate v2.5.0 release",
  "release": {
    "version": "2.5.0",
    "type": "minor",
    "releaseDate": "2024-03-20",
    "channels": ["beta", "stable"]
  },
  "components": [
    { "name": "api", "version": "2.5.0", "status": "ready" },
    { "name": "webapp", "version": "2.5.0", "status": "ready" },
    { "name": "mobile", "version": "2.4.0", "status": "delayed" }
  ],
  "milestones": [
    { "name": "Code Freeze", "date": "2024-03-15", "status": "completed" },
    { "name": "QA Sign-off", "date": "2024-03-18", "status": "in-progress" },
    { "name": "Release Deploy", "date": "2024-03-20", "status": "pending" }
  ],
  "availableAgents": [
    { "id": "validator", "capabilities": ["security", "quality"] },
    { "id": "deployer", "capabilities": ["deploy", "ci-cd"] },
    { "id": "tester", "capabilities": ["test", "verify"] }
  ],
  "checks": [
    "all tests passing",
    "security scan clean",
    "documentation updated",
    "changelog generated"
  ]
}
```

### Input - Parallel Development

```json
{
  "goal": "Implement multiple features in parallel",
  "tasks": [
    { "id": "1", "description": "Implement user registration API", "agent": "coder", "estimatedHours": 4 },
    { "id": "2", "description": "Create registration form UI", "agent": "coder", "estimatedHours": 3 },
    { "id": "3", "description": "Write unit tests for registration", "agent": "tester", "estimatedHours": 2 },
    { "id": "4", "description": "Set up database migration", "agent": "coder", "estimatedHours": 1 }
  ],
  "parallelGroups": [
    ["1", "2", "4"],
    ["3"]
  ],
  "availableAgents": [
    { "id": "coder", "count": 3, "capabilities": ["code", "api", "frontend", "database"] },
    { "id": "tester", "count": 2, "capabilities": ["test", "unit", "integration"] }
  ],
  "coordination": {
    "executeInParallel": true,
    "mergeStrategy": "auto-conflict-resolution",
    "failFast": false
  }
}
```

### Output - Project Plan

```json
{
  "plan": {
    "name": "User Authentication System",
    "estimatedDuration": "2 weeks",
    "tasks": [
      {
        "id": "auth-1",
        "description": "Design OAuth2 flow and database schema",
        "agent": "coder",
        "capabilities": ["api-design", "database"],
        "dependencies": [],
        "priority": "critical",
        "estimatedComplexity": "moderate",
        "estimatedHours": 8,
        "milestone": "Design Complete"
      },
      {
        "id": "auth-2",
        "description": "Implement OAuth2 provider integration (Google, GitHub)",
        "agent": "coder",
        "capabilities": ["backend", "security"],
        "dependencies": ["auth-1"],
        "priority": "critical",
        "estimatedComplexity": "high",
        "estimatedHours": 16,
        "milestone": "Core Implementation"
      },
      {
        "id": "auth-3",
        "description": "Create login/logout UI components",
        "agent": "coder",
        "capabilities": ["frontend", "ui"],
        "dependencies": ["auth-1"],
        "priority": "high",
        "estimatedComplexity": "moderate",
        "estimatedHours": 12,
        "milestone": "Core Implementation"
      },
      {
        "id": "auth-4",
        "description": "Security audit and vulnerability scanning",
        "agent": "validator",
        "capabilities": ["security", "penetration-testing"],
        "dependencies": ["auth-2", "auth-3"],
        "priority": "critical",
        "estimatedComplexity": "high",
        "estimatedHours": 8,
        "milestone": "Security Review"
      },
      {
        "id": "auth-5",
        "description": "Write unit and integration tests",
        "agent": "tester",
        "capabilities": ["test", "unit", "integration"],
        "dependencies": ["auth-2", "auth-3"],
        "priority": "high",
        "estimatedComplexity": "moderate",
        "estimatedHours": 12,
        "milestone": "Testing Complete"
      },
      {
        "id": "auth-6",
        "description": "Deploy to staging environment",
        "agent": "deployer",
        "capabilities": ["deploy", "docker", "kubernetes"],
        "dependencies": ["auth-4", "auth-5"],
        "priority": "medium",
        "estimatedComplexity": "simple",
        "estimatedHours": 4,
        "milestone": "Deployment"
      }
    ],
    "executionStrategy": "sequential-with-validation",
    "parallelGroups": [
      ["auth-2", "auth-3"]
    ],
    "criticalPath": ["auth-1", "auth-2", "auth-4", "auth-6"],
    "risks": [
      {
        "task": "auth-2",
        "risk": "OAuth provider API changes",
        "mitigation": "Use abstraction layer, version-pin providers"
      }
    ],
    "milestones": [
      { "name": "Design Complete", "date": "2024-03-05", "tasks": ["auth-1"] },
      { "name": "Core Implementation", "date": "2024-03-10", "tasks": ["auth-2", "auth-3"] },
      { "name": "Security Review", "date": "2024-03-12", "tasks": ["auth-4"] },
      { "name": "Testing Complete", "date": "2024-03-14", "tasks": ["auth-5"] },
      { "name": "Deployment", "date": "2024-03-15", "tasks": ["auth-6"] }
    ]
  },
  "reasoning": "Decomposed authentication into design, implementation, security, testing, and deployment phases. Parallelized frontend/backend work after design complete. Security validation gates before deployment.",
  "fallbackPlan": "If OAuth provider integration fails, implement email/password auth as fallback",
  "resourceAllocation": {
    "coder": "36 hours",
    "validator": "8 hours",
    "tester": "12 hours",
    "deployer": "4 hours"
  }
}
```

### Output - Sprint Plan

```json
{
  "plan": {
    "sprint": "Sprint 24",
    "capacity": 40,
    "allocated": 38,
    "buffer": 2,
    "tasks": [
      {
        "id": "sp-1",
        "issueId": "1234",
        "title": "User dashboard redesign",
        "points": 13,
        "assignee": "alice",
        "dependencies": [],
        "parallelTasks": ["sp-2"],
        "acceptanceCriteria": [
          "Responsive layout for mobile/tablet/desktop",
          "New chart library integration",
          "Loading states implemented"
        ]
      },
      {
        "id": "sp-2",
        "issueId": "1235",
        "title": "API rate limiting",
        "points": 8,
        "assignee": "bob",
        "dependencies": [],
        "parallelTasks": ["sp-1"],
        "acceptanceCriteria": [
          "Implement token bucket algorithm",
          "Configurable limits per endpoint",
          "Rate limit headers in responses"
        ]
      },
      {
        "id": "sp-3",
        "issueId": "1236",
        "title": "Documentation update",
        "points": 3,
        "assignee": "bob",
        "dependencies": ["sp-2"],
        "acceptanceCriteria": [
          "API docs updated with rate limits",
          "README updated"
        ]
      },
      {
        "id": "sp-4",
        "title": "Bug fixes - allocated buffer",
        "points": 2,
        "assignee": "any",
        "dependencies": []
      }
    ],
    "parallelGroups": [
      ["sp-1", "sp-2"]
    ],
    "dailyBreakdown": [
      { "day": 1, "tasks": ["sp-1", "sp-2"] },
      { "day": 2, "tasks": ["sp-1", "sp-2"] },
      { "day": 3, "tasks": ["sp-1:complete", "sp-2:complete", "sp-3"] },
      { "day": 4, "tasks": ["sp-3", "sp-4"] },
      { "day": 5, "tasks": ["sp-4", "testing"] }
    ]
  },
  "objectives": [
    { "objective": "Complete user dashboard redesign", "progress": "50%", "tasks": ["sp-1"] },
    { "objective": "Implement API rate limiting", "progress": "50%", "tasks": ["sp-2"] }
  ],
  "risks": [
    { "risk": "Dashboard may need design review", "impact": "medium", "mitigation": "Schedule review early in sprint" }
  ]
}
```

### Output - Execution Status

```json
{
  "execution": {
    "status": "in-progress",
    "startedAt": "2024-03-04T09:00:00Z",
    "progress": {
      "completed": 3,
      "inProgress": 2,
      "pending": 1,
      "failed": 0
    },
    "currentTasks": [
      {
        "id": "auth-2",
        "status": "in-progress",
        "agent": "coder",
        "startedAt": "2024-03-04T10:30:00Z",
        "progress": 65
      },
      {
        "id": "auth-3",
        "status": "in-progress",
        "agent": "coder",
        "startedAt": "2024-03-04T10:30:00Z",
        "progress": 40
      }
    ],
    "completedTasks": [
      {
        "id": "auth-1",
        "status": "completed",
        "agent": "coder",
        "completedAt": "2024-03-04T10:15:00Z",
        "output": "Design document and database schema created"
      }
    ]
  },
  "blockers": [],
  "nextActions": [
    {
      "task": "auth-4",
      "dependsOn": ["auth-2", "auth-3"],
      "scheduledFor": "2024-03-04T14:00:00Z"
    }
  ]
}
```

### Output - Release Status

```json
{
  "release": {
    "version": "2.5.0",
    "status": "ready-for-deployment",
    "channels": ["beta", "stable"],
    "checks": {
      "allTestsPassing": { "status": "passed", "coverage": 87 },
      "securityScan": { "status": "passed", "critical": 0, "high": 0 },
      "documentation": { "status": "passed", "updatedFiles": 5 },
      "changelog": { "status": "passed", "entries": 12 },
      "signOff": { "status": "approved", "by": "QA Lead" }
    },
    "artifacts": [
      { "name": "api", "version": "2.5.0", "digest": "sha256:abc123" },
      { "name": "webapp", "version": "2.5.0", "digest": "sha256:def456" }
    ],
    "deployment": {
      "strategy": "canary",
      "steps": [
        { "name": "Deploy to beta (10%)", "status": "pending" },
        { "name": "Monitor beta (30 min)", "status": "pending" },
        { "name": "Promote to stable (50%)", "status": "pending" },
        { "name": "Full rollout", "status": "pending" }
      ]
    },
    "rollbackPlan": {
      "trigger": "Error rate > 1% or p99 latency > 500ms",
      "action": "Revert to v2.4.3",
      "estimatedTime": "5 minutes"
    }
  }
}
```

## Configuration

```yaml
orchestrator:
  # Planning settings
  planning:
    maxTasks: 50
    includeReasoning: true
    defaultPriority: medium
    complexityEstimation: true
    riskAnalysis: true
    milestonePlanning: true
    
  # Task decomposition
  decomposition:
    minTaskSize: "1 hour"
    maxTaskSize: "16 hours"
    decomposeByAgent: true
    identifyParallelTasks: true
    analyzeDependencies: true
    
  # Coordination settings
  coordination:
    maxAgents: 10
    timeoutMs: 300000
    retryFailedAgents: true
    maxRetries: 3
    retryDelayMs: 5000
    aggregateStrategy: merge
    parallelByDefault: true
    maxParallelTasks: 5
    failFast: false
    
  # Agent selection
  agentSelection:
    matchByCapability: true
    considerWorkload: true
    preferSpecialized: true
    fallbackEnabled: true
    
  # Software development settings
  development:
    branchStrategy: "feature-branch"
    requireCodeReview: true
    requireTests: true
    requireSecurityScan: false
    minTestCoverage: 80
    ciIntegration: true
    
  # Sprint planning
  sprint:
    defaultSprintLength: "2 weeks"
    capacityBuffer: 10
    planningMeeting: "sprint-planning"
    dailyStandup: "standup"
    retroEnabled: true
    
  # Release management
  release:
    versioningScheme: "semver"
    channels: ["alpha", "beta", "stable"]
    deploymentStrategy: "canary"
    requireSignOff: true
    rollbackEnabled: true
    changelogRequired: true
    
  # Integration settings
  integrations:
    jira:
      enabled: true
      autoCreateIssues: true
      syncStatus: true
    github:
      enabled: true
      autoCreatePR: true
      requireApprovals: 1
    slack:
      enabled: true
      notifyOnComplete: true
      notifyOnBlocker: true
    
  # Notifications
  notifications:
    onTaskStart: false
    onTaskComplete: true
    onBlocker: true
    onMilestoneComplete: true
    onFailure: true
    summaryFrequency: "daily"
```

## States

- `idle` - Waiting for goal assignment
- `planning` - Decomposing goal into tasks
- `coordinating` - Managing agent execution
- `aggregating` - Combining results from multiple agents
- `deploying` - Managing release/deployment workflow
- `monitoring` - Tracking progress, checking for blockers
- `completed` - Orchestration complete
- `failed` - Orchestration failed
- `blocked` - Waiting on dependencies

## Usage Examples

### Project Kickoff

```javascript
const orchestrator = await skill.load('orchestrator');

// Plan and execute a new feature
const result = await orchestrator.execute({
  goal: "Implement user authentication system with OAuth2",
  project: {
    name: "my-webapp",
    type: "web-application",
    framework: "react",
    backend: "node-express",
    language: "typescript"
  },
  availableAgents: agents,
  constraints: ["must use existing auth library"],
  preferences: {
    testCoverage: 85,
    requireSecurityScan: true
  }
});

console.log(`Plan created: ${result.plan.tasks.length} tasks`);
console.log(`Estimated duration: ${result.plan.estimatedDuration}`);
```

### Sprint Planning

```javascript
const sprintPlan = await orchestrator.plan({
  goal: "Plan Sprint 24 development work",
  sprint: {
    name: "Sprint 24",
    capacity: 40
  },
  backlog: backlogItems,
  teamMembers: team,
  availableAgents: agents,
  objectives: ["Complete dashboard redesign", "Implement rate limiting"]
});

// Create tasks in project management tool
for (const task of sprintPlan.plan.tasks) {
  await jira.createIssue({
    summary: task.title,
    points: task.points,
    assignee: task.assignee,
    sprint: "Sprint 24"
  });
}
```

### Parallel Feature Development

```javascript
const result = await orchestrator.execute({
  goal: "Implement multiple features in parallel",
  tasks: [
    { description: "User registration API", agent: "coder", estimatedHours: 4 },
    { description: "Registration form UI", agent: "coder", estimatedHours: 3 },
    { description: "Registration tests", agent: "tester", estimatedHours: 2 }
  ],
  availableAgents: agents,
  coordination: {
    executeInParallel: true,
    mergeStrategy: "auto-conflict-resolution"
  }
});

// Monitor parallel execution
orchestrator.on('taskProgress', (task) => {
  console.log(`Task ${task.id}: ${task.progress}%`);
});
```

### Release Coordination

```javascript
const releaseResult = await orchestrator.execute({
  goal: "Coordinate v2.5.0 release",
  release: {
    version: "2.5.0",
    type: "minor",
    releaseDate: "2024-03-20"
  },
  components: [
    { name: "api", version: "2.5.0", status: "ready" },
    { name: "webapp", version: "2.5.0", status: "ready" }
  ],
  availableAgents: agents,
  checks: ["all tests passing", "security scan clean"]
});

// Execute deployment steps
for (const step of releaseResult.release.deployment.steps) {
  await deployer.execute(step);
  await monitor.waitForStability(30 * 60 * 1000); // 30 minutes
}
```

### CI/CD Pipeline Integration

```javascript
// In CI/CD pipeline
const orchestrator = await skill.load('orchestrator');

// Run validation on PR
const validationResult = await orchestrator.execute({
  goal: "Validate pull request changes",
  context: {
    event: "pull_request",
    branch: "feature/new-auth",
    baseBranch: "main"
  },
  availableAgents: [
    validator,
    tester
  ],
  checks: [
    "code-quality",
    "security-scan",
    "unit-tests",
    "integration-tests"
  ]
});

// Set pipeline status
await github.setCommitStatus({
  state: validationResult.verdict === 'approved' ? 'success' : 'failure',
  context: 'orchestrator/validation'
});
```

## Related

- [Coder Skill](../coder/SKILL.md) - Execute code implementation tasks
- [Validator Skill](../validator/SKILL.md) - Validate code quality and security
- [Worker Skill](../worker/SKILL.md) - Execute general tasks
- [Deployer Skill](../deployer/SKILL.md) - Handle deployments
- [Agent Architecture](../../docs/agent-architecture.md)
- [Development Guide](../../docs/development-guide.md)
- [CI/CD Patterns](../../docs/patterns.md)

---

*This skill was created by combining planner and coordinator skills to eliminate redundancy and specialize for software development workflows.*

## Subagent Optimization

The Orchestrator skill excels at breaking complex planning tasks into subtasks and delegating them to specialized subagents. This section documents the patterns for effective subagent optimization.

### 1. Subagent Delegation Patterns

The orchestrator breaks planning into distinct phases, each delegated to specialized subagents:

#### Pattern: Research → Architecture → Estimation

When given a complex goal, the orchestrator decomposes into three delegation phases:

**Input - Delegation Task:**
```json
{
  "goal": "Design and implement a microservices-based e-commerce platform",
  "project": {
    "name": "ecommerce-platform",
    "type": "distributed-system",
    "scale": "high"
  },
  "availableAgents": [
    { "id": "researcher", "capabilities": ["investigation", "analysis", "tech-research"] },
    { "id": "architect", "capabilities": ["system-design", "pattern-selection", " tradeoff-analysis"] },
    { "id": "estimator", "capabilities": ["effort-estimation", "risk-assessment"] }
  ]
}
```

**Phase 1 - Research Delegation:**
```json
{
  "type": "delegate",
  "agent": "researcher",
  "task": {
    "taskId": "phase-1-research",
    "subtask": "Research best practices for e-commerce microservices architecture",
    "context": {
      "researchAreas": [
        "Domain-driven design patterns for e-commerce",
        "Event-driven architecture patterns",
        "Payment processing microservice patterns",
        "Inventory management distributed systems"
      ],
      "outputFormat": "structured-report",
      "sourcesToAnalyze": ["github/trending", "docs/aws-gcp-azure", "stackoverflow"]
    },
    "priority": "high"
  },
  "resultSchema": {
    "findings": "array",
    "recommendations": "array",
    "risks": "array"
  }
}
```

**Phase 2 - Architecture Delegation:**
```json
{
  "type": "delegate",
  "agent": "architect",
  "task": {
    "taskId": "phase-2-architecture",
    "subtask": "Design microservices architecture based on research findings",
    "context": {
      "systemRequirements": {
        "users": "10M monthly active",
        "orders": "100K daily",
        "availability": "99.9%",
        "p99Latency": "200ms"
      },
      "boundedContexts": ["catalog", "order", "payment", "inventory", "user", "shipping"],
      "patternsToApply": ["event-sourcing", "cqrs", " saga"],
      "techStack": {
        "api": "GraphQL + REST",
        "messaging": "Kafka",
        "database": "PostgreSQL + Redis"
      }
    },
    "priority": "high"
  },
  "resultSchema": {
    "serviceDefinitions": "object",
    "dataModels": "object",
    "communicationContracts": "object"
  }
}
```

**Phase 3 - Estimation Delegation:**
```json
{
  "type": "delegate",
  "agent": "estimator",
  "task": {
    "taskId": "phase-3-estimation",
    "subtask": "Estimate effort and timeline for the architecture",
    "context": {
      "architectureOutput": "${phase-2-architecture.result}",
      "teamVelocity": {
        "backend": 40,
        "frontend": 30,
        "devops": 20
      },
      "constraints": {
        "budget": "6 months",
        "maxTeamSize": 8
      }
    },
    "priority": "medium"
  },
  "resultSchema": {
    "taskBreakdown": "array",
    "timelineWeeks": "number",
    "resourceAllocation": "object"
  }
}
```

### 2. Parallel Subagent Execution

Run research and architecture phases in parallel when they don't depend on each other:

**Parallel Execution Input:**
```json
{
  "goal": "Analyze competitor platforms and design authentication system",
  "parallelTasks": [
    {
      "id": "task-1",
      "agent": "researcher",
      "subtask": "Research authentication patterns in top 5 e-commerce platforms",
      "context": {
        "platforms": ["shopify", "magento", "woocommerce", "bigcommerce", "salesforce"],
        "focusAreas": ["oauth-flows", "mfa", "session-management", "sso"]
      }
    },
    {
      "id": "task-2",
      "agent": "architect",
      "subtask": "Design authentication architecture with multiple provider options",
      "context": {
        "requirements": {
          "providers": ["google", "github", "email-password", "saml"],
          "mfaRequired": true,
          "sessionTimeout": 3600
        },
        "patterns": ["oauth2", "jwt", "refresh-tokens"]
      }
    }
  ],
  "coordination": {
    "executeInParallel": true,
    "waitForAll": true,
    "mergeStrategy": "combine-insights"
  }
}
```

**Parallel Execution Result:**
```json
{
  "execution": {
    "status": "completed",
    "parallelGroups": [
      {
        "groupId": "group-1",
        "tasks": ["task-1", "task-2"],
        "startedAt": "2024-03-04T09:00:00Z",
        "completedAt": "2024-03-04T09:45:00Z",
        "totalDurationMs": 2700000
      }
    ],
    "results": {
      "task-1": {
        "status": "success",
        "findings": {
          "shopify": "OAuth2 with ShopifyQL",
          "magento": "JWT-based authentication",
          "commonPattern": "OAuth2 + refresh tokens"
        }
      },
      "task-2": {
        "status": "success",
        "architecture": {
          "primaryFlow": "OAuth2 with PKCE",
          "tokenStrategy": "JWT + refresh",
          "providers": ["google", "github", "email"]
        }
      }
    }
  },
  "mergedInsights": {
    "recommendedPattern": "OAuth2 with PKCE + JWT",
    "rationale": "Matches industry standards from competitor analysis"
  }
}
```

### 3. Coordinating Multiple Subagents

Effective coordination requires clear protocols, result aggregation, and conflict resolution:

#### Multi-Agent Coordination Protocol
```json
{
  "type": "coordinate",
  "goal": "Implement full-stack feature with multiple specialized agents",
  "agents": [
    { "id": "backend-coder", "role": "API development", "capabilities": ["api", "database"] },
    { "id": "frontend-coder", "role": "UI development", "capabilities": ["react", "typescript"] },
    { "id": "tester", "role": "Quality assurance", "capabilities": ["unit", "integration"] }
  ],
  "coordination": {
    "protocol": "sequential-dependencies",
    "stages": [
      {
        "stage": 1,
        "name": "Backend Implementation",
        "agents": ["backend-coder"],
        "outputs": {
          "apiEndpoints": "OpenAPI spec",
          "databaseSchema": "SQL migrations"
        },
        "dependsOn": []
      },
      {
        "stage": 2,
        "name": "Frontend Implementation",
        "agents": ["frontend-coder"],
        "outputs": {
          "components": "React components",
          "apiIntegration": "TypeScript client"
        },
        "dependsOn": ["backend-coder"]
      },
      {
        "stage": 3,
        "name": "Testing",
        "agents": ["tester"],
        "outputs": {
          "unitTests": "Jest coverage report",
          "integrationTests": "Playwright report"
        },
        "dependsOn": ["frontend-coder"]
      }
    ],
    "mergeStrategy": {
      "code": "auto-merge-with-conflict-resolution",
      "tests": "additive-combination",
      "docs": "unified-documentation"
    },
    "conflictResolution": {
      "strategy": "architect-review",
      "escalation": "orchestrator-decides"
    }
  }
}
```

#### Result Aggregation Pattern
```json
{
  "type": "aggregate",
  "sources": [
    {
      "agentId": "backend-coder",
      "output": {
        "files": ["/src/api/users/routes.ts", "/src/db/migrations/001.sql"],
        "apiSpec": "OpenAPI 3.0",
        "tests": {"coverage": 85}
      }
    },
    {
      "agentId": "frontend-coder",
      "output": {
        "files": ["/src/components/UserList.tsx", "/src/hooks/useUsers.ts"],
        "coverage": 78
      }
    }
  ],
  "aggregation": {
    "code": {
      "strategy": "merge-paths",
      "combinedFiles": [
        "/src/api/users/routes.ts",
        "/src/components/UserList.tsx",
        "/src/db/migrations/001.sql"
      ]
    },
    "tests": {
      "strategy": "combine-reports",
      "totalCoverage": 81.5
    },
    "documentation": {
      "strategy": "unified",
      "sections": ["API Reference", "Component Library", "Database Schema"]
    }
  }
}
```

#### Error Recovery with Subagents
```json
{
  "type": "coordinate",
  "goal": "Handle subagent failure and recovery",
  "agents": ["agent-1", "agent-2", "agent-3"],
  "errorHandling": {
    "failurePolicy": "graceful-degradation",
    "strategies": [
      {
        "onAgentFailure": "agent-2",
        "action": "retry",
        "maxAttempts": 2,
        "fallback": {
          "agent": "agent-3",
          "contextFrom": "agent-2"
        }
      }
    ],
    "aggregatedResult": {
      "partialSuccess": true,
      "completedAgents": ["agent-1", "agent-3"],
      "failedAgents": ["agent-2"],
      "recommendation": "Retry agent-2 with simplified scope"
    }
  }
}
```

### Best Practices for Subagent Optimization

1. **Clear Agent Selection**: Match agent capabilities to task requirements
2. **Minimal Context Transfer**: Only share necessary information between phases
3. **Parallel When Possible**: Identify independent tasks for concurrent execution
4. **Structured Results**: Define expected output schema for each subagent
5. **Failure Handling**: Plan fallback strategies for each delegation
6. **Result Validation**: Verify subagent outputs before proceeding
7. **Efficient Merging**: Use additive or merge strategies based on output types

---

*Subagent optimization patterns enable orchestrators to scale complex planning across multiple specialized agents with minimal overhead.*
