# Memory Manager Skill

Skill definition for the Memory Manager agent role in software development workflows.

## Definition

```yaml
name: memory-manager
version: 3.0.0
description: Manages development context, session state, and long-term agent memory
role: memory
```

---

## Broad Principles

This skill specializes in managing context for software development following best practices. The principles apply to any context management approach.

### Core Memory Management Principles

| Principle | Description |
|-----------|-------------|
| **Relevance** | Store information that's useful for future tasks |
| **Context Preservation** | Maintain task state across sessions |
| **Retrievability** | Easy lookup of stored information |
| **Freshness** | Keep information up-to-date |
| **Security** | Protect sensitive information |

### Memory Types

- **Project State** - Current work, open items, priorities
- **Code Context** - Recent changes, patterns used
- **Execution State** - Running tasks, results, errors
- **Preferences** - Coding style, tooling preferences
- **Session Continuity** - Multi-turn task context
- **Error History** - Past issues and resolutions

---

## Capabilities

### Core Memory Operations
- **Storage** - Store information with tags and metadata
- **Retrieval** - Fetch stored information by ID with versioning
- **Search** - Find information by keywords or semantic similarity
- **Update** - Modify existing memories
- **Deletion** - Remove outdated or irrelevant memories

### Context Management
- **Session State** - Maintain state across turns
- **Task Continuity** - Resume interrupted work
- **Cross-Reference** - Link related memories
- **Versioning** - Track changes over time

---

## Configuration

```yaml
memory:
  # Storage Configuration - customize for your project
  storage:
    type: vector  # or key-value, relational
    # Add: faiss, pinecone, weaviate, etc.

  # Retention Settings
  retention:
    maxAge: 90  # days
    maxItems: 1000
    autoCleanup: true

  # Search Configuration
  search:
    defaultLimit: 10
    similarityThreshold: 0.7

  # Project-Specific Customization
  # Add your memory/storage stack here:
  # vectorDb: faiss, pinecone, milvus
  # cache: redis, memcached
  # storage: s3, local
```

---

## Best Practices

1. **Tag Everything** - Use consistent tagging for easy retrieval
2. **Keep It Current** - Update memories as context changes
3. **Clean Up** - Remove outdated information regularly
4. **Security First** - Never store sensitive data in plain text
5. **Version Control** - Track important changes to memories

---

## Related

- [Orchestrator Skill](../orchestrator/SKILL.md) - Coordinates memory usage
- [Coder Skill](../coder/SKILL.md) - Uses memory for code patterns
- [Worker Skill](../worker/SKILL.md) - Uses memory for execution context
- [Researcher Skill](../researcher/SKILL.md) - Research and analysis
