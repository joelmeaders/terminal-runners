# Data Agent Skill

Skill definition for data processing and analysis agents in software development workflows.

## Definition

```yaml
name: data
version: 3.0.0
description: Processes, transforms, and analyzes data for software projects
role: worker
```

---

## Broad Principles

This skill specializes in handling data operations following industry best practices. The principles apply universally across all data storage and processing technologies.

### Core Data Principles

| Principle | Description |
|-----------|-------------|
| **Data Integrity** | Maintain accuracy and consistency |
| **ACID Compliance** | Ensure Atomicity, Consistency, Isolation, Durability |
| **Normalization** | Organize data to reduce redundancy |
| **Indexing** | Optimize query performance |
| **Backup & Recovery** | Protect against data loss |

### Data Operations

- **Database Operations** - Queries, migrations, schema management
- **API Data Handling** - Response parsing, transformation
- **Configuration Management** - Environment configs, feature flags
- **Log Aggregation** - Parse, filter, and analyze logs
- **Metrics & Analytics** - Performance metrics, user analytics
- **State Management** - Session data, cache, distributed state

---

## Capabilities

### Core Data Operations
- **ETL Pipelines** - Extract, transform, load data between systems
- **Data Cleaning** - Handle missing values, outliers, normalization
- **Aggregation** - Summarize and group data for reporting
- **Validation** - Verify data integrity and constraints

### Query & Retrieval
- **Query Optimization** - Write efficient queries
- **Filtering & Sorting** - Process data conditionally
- **Pagination** - Handle large datasets in chunks
- **Caching Strategies** - Improve performance with caching

---

## Configuration

```yaml
data:
  # Database Configuration - customize for your project
  database:
    type: relational  # or document, key-value, etc.
    # Add your DB: postgresql, mysql, mongodb, redis, etc.

  # Query Configuration
  query:
    maxResults: 1000
    timeout: 30000
    retryAttempts: 3

  # Caching Configuration
  cache:
    enabled: true
    ttl: 3600
    # Add: redis, memcached, etc.

  # Logging Configuration
  logging:
    level: info
    # Add: format, destination, etc.

  # Project-Specific Customization
  # Add your data stack here:
  # storage: postgresql, mongodb, dynamodb, etc.
  # orm: prisma, sqlalchemy, hibernate, etc.
  # cache: redis, memcached
  # messageQueue: rabbitmq, kafka, sqs
```

---

## Best Practices

1. **Validate Input** - Always validate data before processing
2. **Handle Errors** - Implement proper error handling and rollback
3. **Optimize Queries** - Use indexes, avoid N+1 queries
4. **Secure Data** - Encrypt sensitive data, use parameterized queries
5. **Monitor Performance** - Track query times and resource usage

---

## Related

- [Coder Skill](../coder/SKILL.md) - Generate data models
- [Worker Skill](../worker/SKILL.md) - Execute data operations
- [Validator Skill](../validator/SKILL.md) - Validate data integrity
- [Researcher Skill](../researcher/SKILL.md) - Research and analysis
