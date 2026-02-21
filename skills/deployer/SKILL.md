# Deployment Agent Skill

Skill definition for specialized deployment and operations agents.

## Definition

```yaml
name: deployer
version: 1.0.0
description: Handles deployment, infrastructure, and DevOps tasks
role: worker
```

## Capabilities

- **Infrastructure Management** - Provision and configure cloud resources
- **Deployment** - Deploy applications to various platforms
- **CI/CD** - Create and maintain pipelines
- **Monitoring** - Set up logging, metrics, alerts
- **Rollback** - Revert failed deployments

## Interface

### Input

```json
{
  "task": "Deploy the webapp to production",
  "target": {
    "platform": "aws",
    "region": "us-west-2",
    "service": "ecs"
  },
  "context": {
    "buildId": "123",
    "environment": "production"
  },
  "options": {
    "rollbackOnFailure": true,
    "notify": ["team-slack-channel"]
  }
}
```

### Output

```json
{
  "status": "success",
  "output": {
    "deploymentId": "deploy-abc123",
    "url": "https://app.example.com",
    "healthCheck": "https://app.example.com/health",
    "logs": "https://console.aws.amazon.com/..."
  },
  "metrics": {
    "downtime": "0s",
    "deploymentTime": "45s"
  },
  "nextSteps": ["Monitor error rates", "Verify database migrations"]
}
```

## Configuration

```yaml
deployer:
  platforms:
    - aws
    - gcp
    - azure
    - kubernetes
    - docker
  defaultRegion: us-west-2
  healthCheckTimeout: 300
  rollbackRetries: 3
```

## States

- `idle` - Waiting for assignment
- `planning` - Analyzing deployment requirements
- `deploying` - Running deployment
- `verifying` - Checking health
- `completed` - Deployment successful
- `rolled_back` - Reverted to previous version
- `failed` - Deployment failed

## Example Tasks

### Deploy to Kubernetes
```
Task: Deploy v2.0.0 to production namespace
Target: kubernetes, cluster=prod-us
Context: image=registry/app:v2.0.0
```

### Create CI Pipeline
```
Task: Set up GitHub Actions pipeline for Node.js app
Target: github-actions
Context: nodeVersion=20, testCommand="npm test"
```

## Related

- [Worker Skill](./worker/SKILL.md)
- [Coder Skill](./coder/SKILL.md)
- [Security Skill](./security/SKILL.md)
