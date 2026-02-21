# Agent Architecture

Unified documentation for agent roles, message protocols, and skill schemas in the orchestration system.

---

## Table of Contents

1. [Agent Roles](#agent-roles)
2. [Message Protocol](#message-protocol)
3. [Skill Schema](#skill-schema)

---

## Agent Roles

This section defines the standard roles that agents can play in an orchestration system.

### Core Roles

#### 1. Planner

**Purpose**: Break down high-level goals into executable steps

**Responsibilities**:
- Understand user intent
- Decompose into atomic tasks
- Identify dependencies between tasks
- Estimate task complexity

**Tools typically needed**:
- LLM for reasoning
- Task decomposition templates

**Input**: User goal or parent task
**Output**: Task list with dependencies

---

#### 2. Worker

**Purpose**: Run tool calls and actions to accomplish tasks

**Responsibilities**:
- Execute specific actions (search, code, API calls)
- Handle tool errors gracefully
- Return structured results
- Report progress

**Tools typically needed**:
- File operations
- Web search/fetch
- Code execution
- API clients

**Input**: Specific task + context
**Output**: Task result or error

---

#### 3. Critic

**Purpose**: Evaluate outputs and suggest improvements

**Responsibilities**:
- Validate outputs against requirements
- Check for hallucinations or errors
- Suggest corrections
- Approve or reject outputs

**Tools typically needed**:
- LLM for evaluation
- Validation schemas

**Input**: Output to evaluate + criteria
**Output**: Approval/rejection + feedback

---

#### 4. Memory Manager

**Purpose**: Handle short-term and long-term memory

**Responsibilities**:
- Store working context
- Retrieve relevant past context
- Manage vector store (if used)
- Handle memory eviction

**Tools typically needed**:
- Vector store (optional)
- Short-term context buffer

**Input**: Information to store/retrieve
**Output**: Retrieved context

---

#### 5. Guardrail Agent

**Purpose**: Enforce safety and policy

**Responsibilities**:
- Validate inputs for safety
- Check outputs for policy violations
- Enforce rate limits
- Sandbox dangerous operations

**Tools typically needed**:
- Content filtering
- Rate limiting
- Execution sandbox

**Input**: Action or output to validate
**Output**: Approved/rejected + reason

---

#### 6. Coordinator (Orchestrator)

**Purpose**: Orchestrate multiple agents

**Responsibilities**:
- Select appropriate agents for tasks
- Manage task flow and dependencies
- Aggregate results
- Handle errors across agents

**Tools typically needed**:
- Agent spawning/management
- Result aggregation

**Input**: Complex goal
**Output**: Coordinated result

---

### Role Composition

Most agent systems combine multiple roles:

| System Type | Roles Combined |
|-------------|----------------|
| Simple tool-use | Planner + Worker |
| With validation | Planner + Worker + Critic |
| Full system | All 6 roles |

---

## Message Protocol

Unified message protocol for agent-to-agent communication across all roles.

### Overview

All agents communicate using a standardized JSON message format. This ensures interoperability between different agent implementations.

### Message Envelope

All messages wrap with a common envelope:

```json
{
  "version": "1.0",
  "messageId": "uuid",
  "timestamp": "ISO-8601",
  "sender": {
    "role": "planner|worker|critic|memory|guardrail|coordinator",
    "agentId": "agent:uuid"
  },
  "receiver": {
    "role": "planner|worker|critic|memory|guardrail|coordinator",
    "agentId": "agent:uuid"
  },
  "payload": { }
}
```

### Message Types

#### 1. Task Message

Used to assign work to an agent.

```json
{
  "type": "task",
  "taskId": "uuid",
  "priority": "high|medium|low",
  "deadline": "ISO-8601",
  "content": {
    "description": "Clear task description",
    "input": { },
    "context": { },
    "constraints": { }
  },
  "replyTo": "message:uuid"
}
```

#### 2. Result Message

Used to return task results.

```json
{
  "type": "result",
  "taskId": "uuid",
  "status": "success|partial|failure",
  "output": { },
  "artifacts": [
    { "type": "file", "path": "...", "mime": "..." }
  ],
  "metrics": {
    "tokensUsed": 1500,
    "durationMs": 5000
  }
}
```

#### 3. Error Message

Used to report failures.

```json
{
  "type": "error",
  "taskId": "uuid",
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable error",
    "recoverable": true,
    "retryable": true
  },
  "attempted": ["steps tried"]
}
```

#### 4. Query Message

Used to request information (e.g., memory retrieval).

```json
{
  "type": "query",
  "queryId": "uuid",
  "query": {
    "operation": "search|retrieve|store|clear",
    "data": { },
    "filters": { }
  }
}
```

#### 5. Response Message

Used to answer queries.

```json
{
  "type": "response",
  "queryId": "uuid",
  "status": "success|not_found|error",
  "results": [ ]
}
```

#### 6. Approval Message

Used by Critic/Guardrail for validation results.

```json
{
  "type": "approval",
  "refId": "uuid",
  "verdict": "approved|needs_revision|rejected",
  "reason": "Explanation",
  "suggestions": [ ]
}
```

#### 7. Heartbeat/Status Message

Used for health checks and status updates.

```json
{
  "type": "status",
  "agentId": "agent:uuid",
  "state": "idle|working|completed|failed",
  "load": 0.75
}
```

### Role-Specific Payloads

| Role | Task Input | Result Output |
|------|------------|---------------|
| Planner | goal, context, constraints | tasks[], reasoning |
| Worker | subtask, context | output, artifacts, metrics |
| Critic | output, criteria | verdict, issues, strengths |
| Memory | operation, data, filters | results |
| Guardrail | content, type, policy | verdict, reason |
| Coordinator | goal, availableAgents | plan, executionStrategy |

---

## Skill Schema

Unified skill definition format for all agent roles.

### Schema

```yaml
skill:
  name: string          # Unique skill identifier (kebab-case)
  version: semver        # Version in format major.minor.patch
  description: string   # Human-readable description
  
  role: enum            # Agent role this skill implements
                        # planner | worker | critic | memory | guardrail | coordinator
  
  # Capabilities
  capabilities:
    - string            # List of capabilities this skill provides
  
  # Input/Output Contract
  interface:
    input:
      format: json-schema
      required: [field1, field2]
    output:
      format: json-schema
  
  # Configuration Options
  config:
    defaults:           # Default configuration
      maxRetries: 3
      timeoutMs: 60000
    schema:             # Configuration schema
      type: object
      properties: { }
  
  # Dependencies
  dependsOn:
    - skill:name        # Other skills required
  
  # Example Usage
  examples:
    - description: string
      input: { }
      output: { }
```

### Role Skill Templates

#### Planner Skill Template

```yaml
skill:
  name: planner
  version: 1.0.0
  description: Decomposes high-level goals into executable task lists
  
  role: planner
  capabilities:
    - task-decomposition
    - dependency-analysis
    - complexity-estimation
  
  interface:
    input:
      type: object
      required: [goal]
      properties:
        goal: { type: string }
        context: { type: object }
        constraints: { type: array, items: { type: string } }
    output:
      type: object
      properties:
        tasks: { type: array }
        reasoning: { type: string }
```

#### Worker Skill Template

```yaml
skill:
  name: worker
  version: 1.0.0
  description: Executes discrete subtasks and returns structured results
  
  role: worker
  capabilities:
    - task-execution
    - tool-invocation
    - error-handling
  
  interface:
    input:
      type: object
      required: [task, context]
      properties:
        task: { type: string }
        context: { type: object }
        tools: { type: array }
    output:
      type: object
      properties:
        status: { enum: [success, failure, partial] }
        output: { type: object }
        artifacts: { type: array }
```

#### Critic Skill Template

```yaml
skill:
  name: critic
  version: 1.0.0
  description: Evaluates outputs against criteria and suggests improvements
  
  role: critic
  capabilities:
    - validation
    - quality-assessment
    - feedback-generation
  
  interface:
    input:
      type: object
      required: [output, criteria]
      properties:
        output: { type: object }
        criteria: { type: array }
    output:
      type: object
      properties:
        verdict: { enum: [approved, needs_revision, rejected] }
        score: { type: number }
        issues: { type: array }
        suggestions: { type: array }
```

#### Memory Manager Skill Template

```yaml
skill:
  name: memory-manager
  version: 1.0.0
  description: Manages short-term and long-term agent memory
  
  role: memory
  capabilities:
    - storage
    - retrieval
    - search
    - eviction
  
  interface:
    input:
      type: object
      required: [operation]
      properties:
        operation: { enum: [store, retrieve, search, clear] }
        data: { type: object }
        filters: { type: object }
    output:
      type: object
      properties:
        status: { type: string }
        results: { type: array }
```

#### Guardrail Skill Template

```yaml
skill:
  name: guardrail
  version: 1.0.0
  description: Enforces safety, policy, and rate limiting
  
  role: guardrail
  capabilities:
    - content-filtering
    - policy-enforcement
    - rate-limiting
    - sandboxing
  
  interface:
    input:
      type: object
      required: [content, policy]
      properties:
        content: { type: object }
        type: { enum: [input, output, action] }
        policy: { type: array }
    output:
      type: object
      properties:
        verdict: { enum: [allowed, blocked, transformed] }
        reason: { type: string }
        transformations: { type: array }
```

#### Coordinator Skill Template

```yaml
skill:
  name: coordinator
  version: 1.0.0
  description: Orchestrates multiple agents to accomplish complex goals
  
  role: coordinator
  capabilities:
    - agent-selection
    - task-routing
    - result-aggregation
    - error-recovery
  
  interface:
    input:
      type: object
      required: [goal]
      properties:
        goal: { type: string }
        availableAgents: { type: array }
    output:
      type: object
      properties:
        plan: { type: object }
        executionStrategy: { enum: [sequential, parallel, mixed] }
        fallbackPlan: { type: object }
```

### Validation

Skills should be validated against the schema before use:

```bash
# Validate skill definition
$ cat skill.yaml | yq -v
$ jsonschema -i skill.json skill-schema.json
```

---

*This document was created by combining agent-roles.md, agent-message-protocol.md, and skill-schema.md to eliminate redundancy.*
