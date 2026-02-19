# AgentMessage Protocol

Unified message protocol for agent-to-agent communication across all roles.

## Overview

All agents communicate using a standardized JSON message format. This ensures interoperability between different agent implementations.

## Message Envelope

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

## Message Types

### 1. Task Message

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

### 2. Result Message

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

### 3. Error Message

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

### 4. Query Message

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

### 5. Response Message

Used to answer queries.

```json
{
  "type": "response",
  "queryId": "uuid",
  "status": "success|not_found|error",
  "results": [ ]
}
```

### 6. Approval Message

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

### 7. Heartbeat/Status Message

Used for health checks and status updates.

```json
{
  "type": "status",
  "agentId": "agent:uuid",
  "state": "idle|working|completed|failed",
  "load": 0.75
}
```

## Role-Specific Payloads

### Planner

| Message | Payload Keys |
|---------|--------------|
| task | goal, context, constraints |
| result | tasks[], reasoning |
| query | decompose request |

### Worker

| Message | Payload Keys |
|---------|--------------|
| task | subtask, context |
| result | output, artifacts, metrics |
| error | error details |

### Critic

| Message | Payload Keys |
|---------|--------------|
| task | output, criteria |
| approval | verdict, issues, strengths |

### Memory Manager

| Message | Payload Keys |
|---------|--------------|
| query | operation, data, filters |
| response | results |

### Guardrail

| Message | Payload Keys |
|---------|--------------|
| task | content, type, policy |
| approval | verdict, reason |

### Coordinator

| Message | Payload Keys |
|---------|--------------|
| task | goal, availableAgents |
| result | plan, executionStrategy |
| query | agent capabilities |

## Usage

```javascript
// Create a task message
const msg = {
  version: "1.0",
  messageId: crypto.randomUUID(),
  timestamp: new Date().toISOString(),
  sender: { role: "coordinator", agentId: "agent:1" },
  receiver: { role: "worker", agentId: "agent:2" },
  payload: {
    type: "task",
    taskId: "task:123",
    content: {
      description: "Search for...",
      input: { query: "..." }
    }
  }
};
```

## Versioning

- Protocol version is in the `version` field
- Minor version increments are backward compatible
- Major version increments break compatibility
