# Worker Agent Skill

Skill definition for specialized worker agents in an orchestrator-worker pattern.

## Definition

```yaml
name: worker
version: 1.0.0
description: Executes discrete subtasks delegated by an orchestrator agent
```

## Role Specification

**Primary responsibility**: Execute assigned subtasks and return structured results

### Capabilities
- Receive and understand subtask descriptions
- Execute specific domain tasks
- Return structured results with status
- Report errors clearly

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
  "subtask": "Search for recent papers on LLM agents",
  "context": {
    "format": "markdown",
    "maxResults": 5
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
    "summary": "Found 5 papers...",
    "sources": [...]
  },
  "tokensUsed": 1500
}
```

### Error Reporting
```json
{
  "type": "error",
  "taskId": "uuid",
  "error": "Search API unavailable",
  " recoverable": true,
  " retryable": true
}
```

## Configuration

```yaml
worker:
  type: specialist  # generalist | specialist
  capabilities:
    - search
    - analysis
  maxRetries: 3
  timeoutMs: 60000
  outputFormat: json  # json | text | markdown
```

## Example Workers

### Search Worker
- Specializes in web searches, document retrieval
- Tools: search, fetch, scrape

### Code Worker
- Specializes in code generation, review, refactoring
- Tools: read, write, exec, git

### Analysis Worker
- Specializes in data analysis, summarization
- Tools: query, compute, summarize

### Writer Worker
- Specializes in content creation, editing
- Tools: draft, edit, format
