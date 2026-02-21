# Memory Manager Skill

Skill definition for the Memory Manager agent role in software development workflows.

## Definition

```yaml
name: memory-manager
version: 2.0.0
description: Manages development context, session state, and long-term agent memory
role: memory
```

## Software Development Context

This skill specializes in managing context essential for software development:

- **Project State** - Current file being edited, open PRs, active branches
- **Code Context** - Recent changes, refactoring history, code review comments
- **Execution State** - Running tests, build status, deployment progress
- **Developer Preferences** - Code style, preferred patterns, tooling preferences
- **Session Continuity** - Multi-turn task context, interrupted work recovery
- **Stack Traces & Errors** - Error history, debugging context, fix patterns

## Capabilities

### Core Memory Operations
- **Storage** - Store information in memory with tags and metadata
- **Retrieval** - Fetch stored information by ID with versioning
- **Search** - Semantic and keyword search across memories
- **Eviction** - Manage memory limits, automatic cleanup of old entries

### Development Context Management
- **Project Context** - Track active project, current branch, open files
- **Task Context** - Maintain state across multi-step development tasks
- **Code Context** - Remember recent edits, refactoring decisions
- **Error Context** - Store error patterns, stack traces, solutions found
- **Tool Context** - Track CLI state, terminal sessions, running processes
- **Test Context** - Remember test failures, coverage gaps, test patterns

### Session Management
- **Short-term Memory** - Active development session state
- **Long-term Memory** - Cross-session project knowledge
- **Context Switching** - Save/restore development context between tasks
- **State Persistence** - Recover from interrupted sessions

## Interface

### Input - Store Development Context

```json
{
  "operation": "store",
  "context": "development",
  "data": {
    "type": "file-edit",
    "file": "src/api/users.ts",
    "changes": ["Added validation middleware", "Refactored error handling"],
    "project": "agent-orchestration",
    "branch": "feature/user-api"
  },
  "tags": ["api", "users", "refactoring", "active"],
  "ttl": 7200000
}
```

### Input - Store Error Context

```json
{
  "operation": "store",
  "context": "development",
  "data": {
    "type": "error",
    "errorType": "TypeError",
    "message": "Cannot read property 'map' of undefined",
    "stackTrace": "at UserService.getUsers (users.ts:42)\n  at...",
    "file": "src/services/UserService.ts",
    "solution": "Added null check before mapping",
    "project": "agent-orchestration"
  },
  "tags": ["bug", "typescript", "null-handling", "userservice"]
}
```

### Input - Retrieve Session Context

```json
{
  "operation": "retrieve",
  "memoryId": "dev:session:abc123"
}
```

### Input - Search Development Context

```json
{
  "operation": "search",
  "context": "development",
  "query": "UserService error handling refactoring",
  "filters": {
    "project": "agent-orchestration",
    "type": ["file-edit", "error"]
  },
  "limit": 10
}
```

### Input - Save Session State

```json
{
  "operation": "checkpoint",
  "session": {
    "id": "dev-session-001",
    "project": "agent-orchestration",
    "currentTask": "Implement user authentication",
    "currentFile": "src/auth/auth.service.ts",
    "openFiles": ["src/auth/auth.service.ts", "src/auth/jwt.strategy.ts"],
    "recentChanges": 5,
    "testStatus": "passing",
    "branch": "feature/auth"
  }
}
```

### Output

```json
{
  "status": "success",
  "memoryId": "dev:file-edit:uuid",
  "results": [
    {
      "memoryId": "dev:error:abc123",
      "type": "error",
      "content": "TypeError in UserService: Cannot read property 'map' of undefined",
      "solution": "Added null check before mapping",
      "relevance": 0.95,
      "timestamp": "2026-02-19T08:00:00Z",
      "project": "agent-orchestration",
      "file": "src/services/UserService.ts"
    }
  ],
  "session": {
    "id": "dev-session-001",
    "restored": true,
    "contextLoaded": {
      "currentFile": "src/auth/auth.service.ts",
      "branch": "feature/auth"
    }
  }
}
```

## Configuration

```yaml
memory:
  type: hybrid           # short-term | long-term | hybrid
  
  # Development-specific settings
  devSettings:
    autoCheckpoint: true
    checkpointInterval: 300000    # 5 minutes
    maxSessionHistory: 20
    preserveOpenFiles: true
    trackTestStatus: true
    
  # Memory limits
  maxShortTerm: 50       # Max short-term memories
  maxLongTerm: 1000      # Max long-term memories
  maxErrorHistory: 100   # Track last 100 errors per project
  maxFileHistory: 50     # Track edits to last 50 files
  
  # Time-to-live settings (ms)
  ttl: 3600000           # Default TTL for short-term
  sessionTtl: 7200000    # Development session TTL (2 hours)
  errorTtl: 86400000     # Error context TTL (24 hours)
  
  # Context tracking
  contextTracking:
    enabled: true
    trackGit: true
    trackFiles: true
    trackErrors: true
    trackTests: true
    
  # Search settings
  search:
    semanticSearch: true
    embeddingModel: default
    maxResults: 20
    relevanceThreshold: 0.7
```

## States

- `idle` - Waiting for memory operations
- `storing` - Writing to memory storage
- `retrieving` - Fetching from memory
- `searching` - Performing semantic/keyword search
- `checkpointing` - Saving session state
- `restoring` - Recovering session context
- `cleaning` - Evicting old entries
- `completed` - Operation successful
- `failed` - Operation failed

## Example Tasks

### Resume Development Session
```
Task: Restore my previous development context
Context: project=agent-orchestration
Retrieve: last session state
Restore: open files, current task, branch
```

### Track Error Pattern
```
Task: Remember this TypeError solution for future reference
Context: error in src/auth/auth.service.ts
Store: error type, message, stack trace, solution
Tags: [auth, typescript, null-safety]
```

### Find Related Changes
```
Task: Find all recent changes to the user service
Context: project=agent-orchestration
Search: type=file-edit, file contains "UserService"
Limit: 10
```

### Save Work Checkpoint
```
Task: Save current development state before switching tasks
Context: currentFile=src/api/users.ts, branch=feature/users
Checkpoint: session with all open files, recent edits, test status
```

## Software Development Workflows

### Multi-Task Development
- Save context before switching between tasks
- Restore full context when returning to interrupted work
- Track dependencies between ongoing tasks

### Bug Fixing
- Store error context with stack traces
- Remember solutions for similar errors
- Track which errors are resolved vs pending

### Code Review
- Maintain list of files under review
- Track review comments and decisions
- Remember refactoring suggestions

### Testing
- Track test failures across sessions
- Remember coverage gaps
- Store test patterns and fixtures

## Usage

```javascript
const memory = await skill.load('memory-manager');

// Store development context
await memory.store({
  context: 'development',
  data: { type: 'file-edit', file: 'src/auth/auth.service.ts', changes: [...] },
  tags: ['auth', 'active']
});

// Search for related errors
const results = await memory.search({
  context: 'development',
  query: 'auth service TypeError null check',
  filters: { type: ['error'], project: 'agent-orchestration' }
});

// Save session checkpoint
await memory.checkpoint({
  session: { id: 'dev-001', currentFile: 'src/main.ts', branch: 'develop' }
});
```

## Related

- [Planner Skill](../planner/SKILL.md)
- [Coordinator Skill](../coordinator/SKILL.md)
- [Coder Skill](../coder/SKILL.md)
- [Worker Skill](../worker/SKILL.md)
- [AgentMessage Protocol](../../docs/agent-message-protocol.md)
