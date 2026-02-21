# Data Agent Skill

Skill definition for data processing and analysis agents in software development workflows.

## Definition

```yaml
name: data
version: 2.0.0
description: Processes, transforms, and analyzes data for software projects
role: worker
```

## Software Development Context

This skill specializes in handling data operations commonly required in software development:

- **Database Operations** - ORM queries, migrations, schema management
- **API Data Handling** - REST/GraphQL response parsing, transformation
- **Configuration Management** - Environment configs, feature flags, feature toggles
- **Log Aggregation** - Parse, filter, and analyze application logs
- **Metrics & Analytics** - Application performance metrics, user analytics
- **State Management** - Session data, cache invalidation, distributed state

## Capabilities

### Core Data Operations
- **ETL Pipelines** - Extract, transform, load data between systems
- **Data Cleaning** - Handle missing values, outliers, data normalization
- **Aggregation** - Summarize and group data for reporting
- **Query Optimization** - Improve database queries, suggest indexes
- **Data Validation** - Verify data quality, schema compliance

### Software Development Specific
- **Database Migrations** - Schema versioning, rollback support
- **API Integration** - REST, GraphQL, gRPC data handling
- **Serialization** - JSON, XML, Protobuf, Avro transformations
- **Cache Management** - Redis, Memcached data operations
- **Event Streaming** - Kafka, RabbitMQ message handling
- **Data Masking** - PII detection, anonymization for dev/test

## Interface

### Input - Database Query

```json
{
  "task": "Fetch user analytics for dashboard",
  "source": {
    "type": "postgresql",
    "connection": "prod-db",
    "query": "SELECT user_id, COUNT(*) as events, SUM(duration) as total_time FROM user_events WHERE created_at > now() - interval '7 days' GROUP BY user_id ORDER BY total_time DESC LIMIT 100"
  },
  "transformations": [
    { "type": "enrich", "fields": ["user_id"] },
    { "type": "format", "output": "json" }
  ],
  "output": {
    "destination": "memory://analytics/recent"
  }
}
```

### Input - API Data Processing

```json
{
  "task": "Sync external API data to local database",
  "source": {
    "type": "rest-api",
    "url": "https://api.example.com/v1/products",
    "headers": { "Authorization": "Bearer ${API_TOKEN}" },
    "pagination": true
  },
  "transformations": [
    { "type": "filter", "condition": "status == 'active'" },
    { "type": "map", "fieldMapping": { "id": "product_id", "name": "title" } },
    { "type": "validate", "schema": "product.schema.json" }
  ],
  "output": {
    "type": "postgresql",
    "table": "products",
    "upsert": true
  }
}
```

### Input - Configuration Management

```json
{
  "task": "Merge feature flags from multiple sources",
  "sources": [
    { "type": "env-file", "path": ".env.production" },
    { "type": "remote-config", "provider": "launchdarkly", "environment": "prod" }
  ],
  "transformations": [
    { "type": "merge", "strategy": "remote-wins" },
    { "type": "validate", "schema": "feature-flags.schema.json" }
  ],
  "output": {
    "type": "json",
    "path": "config/feature-flags.merged.json"
  }
}
```

### Output

```json
{
  "status": "success",
  "output": {
    "recordsProcessed": 15420,
    "duration": "2.3s",
    "operation": "upsert",
    "outputDetails": {
      "inserted": 15000,
      "updated": 420,
      "skipped": 0
    }
  },
  "quality": {
    "validationPassed": true,
    "missingValues": 0,
    "duplicates": 3,
    "outliers": 5
  },
  "metadata": {
    "sourceType": "rest-api",
    "schemaVersion": "1.2.0",
    "checksum": "sha256:abc123..."
  }
}
```

## Configuration

```yaml
data:
  # Supported databases
  databases:
    - postgresql
    - mysql
    - mongodb
    - snowflake
    - redis
    - sqlite

  # Supported file formats
  fileFormats:
    - json
    - csv
    - parquet
    - avro
    - yaml
    - toml
    - protobuf

  # Software development settings
  devSettings:
    connectionPooling: true
    maxConnections: 20
    queryTimeout: 30000
    retryAttempts: 3
    retryDelay: 1000

  # Data processing limits
  maxRecords: 1000000
  timeout: 300000
  batchSize: 1000

  # Validation rules
  validation:
    strictMode: true
    nullHandling: "reject"
    typeCoercion: false

  # Cache settings
  cache:
    enabled: true
    ttl: 3600
    maxSize: 100MB
```

## States

- `idle` - Waiting for assignment
- `connecting` - Establishing database/API connection
- `extracting` - Reading from source
- `transforming` - Processing data
- `validating` - Checking data quality
- `loading` - Writing to destination
- `completed` - Pipeline finished successfully
- `failed` - Pipeline failed with error
- `rolled_back` - Changes reverted on failure

## Example Tasks

### Database Migration
```
Task: Migrate user data from MySQL to PostgreSQL with schema conversion
Source: mysql, table=users, connection=legacy-db
Destination: postgresql, table=users, connection=new-db
Transform: auto-map schema, convert types
Options: create-backup=true, validate-after=true
```

### API Data Sync
```
Task: Sync GitHub issues to internal tracker
Source: github-api, repo=org/repo, filter=state:open
Transform: map fields, add labels, enrich with metadata
Output: jira-api, project=DEV
```

### Generate Analytics Report
```
Task: Create weekly active users report
Source: postgresql, query=user_activity_log
Transform: group by day, calculate DAU/WAU/MAU
Output: json, path=reports/wau-report.json, notify=slack:#analytics
```

### Configuration Merge
```
Task: Merge environment configurations for deployment
Sources: .env.base, .env.${ENVIRONMENT}, remote-config
Transform: precedence order, validate schema
Output: config/env.merged.json
```

### Log Analysis
```
Task: Find error patterns in application logs
Source: cloudwatch, logGroup=/aws/lambda/my-app, filter=level:error
Transform: group by error_type, count occurrences
Output: json, path=reports/error-analysis.json
```

## Software Development Workflows

### CI/CD Data Pipeline
This skill integrates with CI/CD workflows for:
- Database setup/teardown for tests
- Test data generation and seeding
- Migration verification
- Data masking for staging environments
- Pre-deployment data validation

### Version Control Integration
- Track data changes in version control
- Generate database change scripts
- Support rollback procedures
- Audit data modifications

### Monitoring Integration
- Emit metrics to Prometheus, Datadog
- Log data operations for debugging
- Alert on data quality issues
- Track data lineage

## Related

- [Worker Skill](./worker/SKILL.md)
- [Coder Skill](./coder/SKILL.md)
- [Deployer Skill](./deployer/SKILL.md)
