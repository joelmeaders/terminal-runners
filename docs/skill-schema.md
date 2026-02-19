# Agent Skill Schema

Unified skill definition format for all agent roles in the orchestration system.

## Schema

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

## Role Skill Templates

### Planner Skill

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

### Worker Skill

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

### Critic Skill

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

### Memory Manager Skill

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

### Guardrail Skill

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

### Coordinator Skill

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

## Validation

Skills should be validated against this schema before use:

```bash
# Validate skill definition
$ cat skill.yaml | yq -v
$ jsonschema -i skill.json skill-schema.json
```

## Future Work

- Add skill versioning and migration guides
- Define skill registry format
- Create skill composition rules
