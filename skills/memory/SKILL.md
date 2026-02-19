# Memory Manager Skill

Skill definition for the Memory Manager agent role.

## Definition

```yaml
name: memory-manager
version: 1.0.0
description: Manages short-term and long-term agent memory
role: memory
```

## Capabilities

- **Storage** - Store information in memory with tags
- **Retrieval** - Fetch stored information by ID
- **Search** - Semantic and keyword search across memories
- **Eviction** - Manage memory limits, remove old entries

## Interface

### Input (Store)

```json
{
  "operation": "store",
  "data": {
    "content": "User prefers concise responses",
    "type": "preference"
  },
  "tags": ["user", "preferences", "communication"]
}
```

### Input (Retrieve)

```json
{
  "operation": "retrieve",
  "memoryId": "mem:uuid"
}
```

### Input (Search)

```json
{
  "operation": "search",
  "query": "user communication preferences",
  "limit": 5
}
```

### Output

```json
{
  "status": "success",
  "memoryId": "mem:uuid",
  "results": [
    {
      "memoryId": "mem:123",
      "content": "User prefers concise responses",
      "relevance": 0.95,
      "timestamp": "2026-02-19T08:00:00Z"
    }
  ]
}
```

## Configuration

```yaml
memory:
  type: hybrid           # short-term | long-term | hybrid
  maxShortTerm: 50       # Max short-term memories
  maxLongTerm: 1000      # Max long-term memories
  ttl: 3600000          # Time-to-live for short-term (ms)
  embeddingModel: default
```

## Usage

```javascript
const memory = await skill.load('memory-manager');
await memory.store({
  data: { content: "..." },
  tags: ["important"]
});
const results = await memory.search({ query: "..." });
```

## Related

- [Planner Skill](../planner/SKILL.md)
- [Coordinator Skill](../coordinator/SKILL.md)
- [AgentMessage Protocol](../../docs/agent-message-protocol.md)
