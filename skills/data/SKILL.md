# Data Agent Skill

Skill definition for data processing and analysis agents.

## Definition

```yaml
name: data
version: 1.0.0
description: Processes, transforms, and analyzes data
role: worker
```

## Capabilities

- **ETL Pipelines** - Extract, transform, load data
- **Data Cleaning** - Handle missing values, outliers
- **Aggregation** - Summarize and group data
- **Visualization** - Generate charts and reports
- **Query Optimization** - Improve database queries
- **Data Validation** - Verify data quality

## Interface

### Input

```json
{
  "task": "Analyze sales data and create weekly report",
  "source": {
    "type": "postgresql",
    "query": "SELECT * FROM sales WHERE date > now() - interval '7 days'"
  },
  "transformations": [
    { "type": "aggregate", "groupBy": ["product_id"], "metrics": ["sum(quantity)", "sum(amount)"] }
  ],
  "output": {
    "format": "json",
    "destination": "s3://reports/sales-weekly.json"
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
    "outputFile": "s3://reports/sales-weekly.json",
    "summary": {
      "totalSales": 154200,
      "topProduct": "Widget Pro",
      "trend": "+12%"
    }
  },
  "quality": {
    "missingValues": 0,
    "duplicates": 3,
    "outliers": 5
  }
}
```

## Configuration

```yaml
data:
  databases:
    - postgresql
    - mysql
    - mongodb
    - snowflake
  fileFormats:
    - json
    - csv
    - parquet
    - avro
  maxRecords: 1000000
  timeout: 300000
```

## States

- `idle` - Waiting for assignment
- `extracting` - Reading from source
- `transforming` - Processing data
- `loading` - Writing to destination
- `validating` - Checking output quality
- `completed` - Pipeline finished
- `failed` - Pipeline failed

## Example Tasks

### Data Migration
```
Task: Migrate user data from MySQL to PostgreSQL
Source: mysql, table=users
Destination: postgresql, table=users
```

### Generate Report
```
Task: Create monthly revenue report
Source: postgresql, query=orders
Transform: group by month, calculate revenue
Output: pdf, email to team
```

## Related

- [Worker Skill](./worker/SKILL.md)
- [Coder Skill](./coder/SKILL.md)
