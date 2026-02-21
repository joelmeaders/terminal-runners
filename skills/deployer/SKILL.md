# Deployment Agent Skill

Skill definition for specialized deployment and operations agents in software development.

## Definition

```yaml
name: deployer
version: 2.0.0
description: Handles deployment, infrastructure, and DevOps tasks for software projects
role: worker
```

## Software Development Context

This skill specializes in deployment and DevOps operations for software projects:

- **Container Orchestration** - Docker, Kubernetes, ECS, Docker Swarm
- **Cloud Platforms** - AWS, GCP, Azure, DigitalOcean
- **CI/CD Pipelines** - GitHub Actions, GitLab CI, Jenkins, CircleCI
- **Infrastructure as Code** - Terraform, CloudFormation, Pulumi
- **Serverless** - AWS Lambda, GCP Functions, Azure Functions
- **Application Hosting** - Vercel, Netlify, Heroku, Railway

## Capabilities

### Core Deployment Operations
- **Infrastructure Management** - Provision and configure cloud resources
- **Application Deployment** - Deploy applications to various platforms
- **CI/CD Pipeline Creation** - Build and maintain deployment pipelines
- **Monitoring Setup** - Configure logging, metrics, alerts
- **Rollback & Recovery** - Revert failed deployments, disaster recovery

### Software Development Specific
- **Multi-Environment Deploy** - Dev, staging, production environments
- **Blue-Green Deployments** - Zero-downtime release strategies
- **Canary Releases** - Gradual traffic shifting
- **Database Migrations** - Zero-downtime schema changes
- **Secret Management** - Environment variables, secrets rotation
- **Health Checks** - Liveness, readiness, startup probes
- **Auto-scaling** - Configure horizontal/vertical scaling

### Infrastructure as Code
- **Terraform Modules** - Reusable infrastructure components
- **Helm Charts** - Kubernetes package management
- **Docker Compose** - Multi-container development setup
- **CloudFormation Stacks** - AWS resource provisioning

## Interface

### Input - Deploy to Kubernetes

```json
{
  "task": "Deploy v2.0.0 of the API service to production",
  "target": {
    "platform": "kubernetes",
    "cluster": "prod-us-east-1",
    "namespace": "production",
    "context": "production"
  },
  "context": {
    "image": "registry.example.com/api:v2.0.0",
    "replicas": 3,
    "resources": {
      "cpu": "500m",
      "memory": "512Mi"
    },
    "environment": {
      "DATABASE_URL": "${DB_URL}",
      "LOG_LEVEL": "info"
    }
  },
  "strategy": {
    "type": "rolling",
    "maxSurge": 1,
    "maxUnavailable": 0
  },
  "options": {
    "rollbackOnFailure": true,
    "healthCheck": "/health",
    "readinessCheck": "/ready",
    "notify": ["slack:#deployments"]
  }
}
```

### Input - Create CI/CD Pipeline

```json
{
  "task": "Set up GitHub Actions pipeline for Node.js microservice",
  "target": {
    "platform": "github-actions",
    "repository": "org/api-service",
    "branch": "main"
  },
  "context": {
    "language": "nodejs",
    "nodeVersion": "20",
    "packageManager": "npm",
    "testCommand": "npm test -- --coverage",
    "buildCommand": "npm run build",
    "lintCommand": "npm run lint"
  },
  "pipeline": {
    "stages": [
      { "name": "test", "runsOn": "ubuntu-latest" },
      { "name": "build", "runsOn": "ubuntu-latest" },
      { "name": "docker", "runsOn": "ubuntu-latest" },
      { "name": "deploy-staging", "runsOn": "ubuntu-latest", "requires": ["test", "build"] },
      { "name": "deploy-production", "runsOn": "ubuntu-latest", "requires": ["deploy-staging"], "manualApproval": true }
    ],
    "triggers": [
      { "type": "push", "branches": ["main", "develop"] },
      { "type": "pull_request", "branches": ["main"] }
    ],
    "secrets": ["DOCKER_USERNAME", "DOCKER_PASSWORD", "AWS_ACCESS_KEY_ID"]
  }
}
```

### Input - Infrastructure Provisioning

```json
{
  "task": "Provision staging environment with Terraform",
  "target": {
    "platform": "terraform",
    "provider": "aws",
    "region": "us-west-2",
    "stateBackend": "s3",
    "bucket": "org-terraform-state"
  },
  "context": {
    "environment": "staging",
    "vpcCidr": "10.0.0.0/16",
    "instanceType": "t3.medium",
    "minInstances": 2,
    "maxInstances": 5,
    "database": {
      "instance": "db.t3.micro",
      "engine": "postgres",
      "version": "15.4"
    }
  },
  "modules": [
    "vpc",
    "ecs-cluster",
    "rds",
    "elb",
    "route53"
  ]
}
```

### Input - Serverless Deployment

```json
{
  "task": "Deploy function to AWS Lambda with API Gateway",
  "target": {
    "platform": "aws",
    "service": "lambda",
    "region": "us-east-1"
  },
  "context": {
    "functionName": "user-service-handler",
    "runtime": "nodejs20.x",
    "handler": "dist/handler.handler",
    "memorySize": 256,
    "timeout": 30,
    "layers": ["arn:aws:lambda:us-east-1:123456789:layer:common-utils:1"],
    "environment": {
      "LOG_LEVEL": "info",
      "DB_TABLE": "users"
    },
    "vpcConfig": {
      "subnetIds": ["subnet-1", "subnet-2"],
      "securityGroupIds": ["sg-lambda"]
    }
  },
  "api": {
    "path": "/users",
    "method": "ANY",
    "cors": true,
    "authorizer": "cognito"
  }
}
```

### Output

```json
{
  "status": "success",
  "output": {
    "deploymentId": "deploy-abc123",
    "platform": "kubernetes",
    "target": "production/api-v2.0.0",
    "url": "https://api.example.com",
    "healthCheck": "https://api.example.com/health",
    "endpoints": {
      "api": "https://api.example.com",
      "metrics": "https://api.example.com/metrics",
      "logs": "https://console.aws.amazon.com/cloudwatch"
    },
    "resources": {
      "pods": 3,
      "services": 2,
      "ingress": 1
    }
  },
  "metrics": {
    "downtime": "0s",
    "deploymentTime": "45s",
    "cpuUsage": "35%",
    "memoryUsage": "62%"
  },
  "nextSteps": [
    "Monitor error rates for 10 minutes",
    "Verify database migrations completed",
    "Check canary metrics"
  ]
}
```

## Configuration

```yaml
deployer:
  # Supported platforms
  platforms:
    - aws
    - gcp
    - azure
    - kubernetes
    - docker
    - heroku
    - vercel
    - railway

  # Container orchestration
  containers:
    registry: "registry.example.com"
    pullPolicy: IfNotPresent
    
  # Kubernetes settings
  kubernetes:
    defaultNamespace: default
    ingressClass: nginx
    certManager: letsencrypt
    
  # Deployment defaults
  defaults:
    region: us-west-2
    healthCheckTimeout: 300
    rollbackRetries: 3
    maxSurge: 1
    maxUnavailable: 0
    
  # CI/CD settings
  cicd:
    defaultProvider: github-actions
    artifactRetention: 30
    cacheDependencies: true
    
  # Infrastructure settings
  infrastructure:
    stateBackend: s3
    enableRollback: true
    
  # Monitoring
  monitoring:
    providers:
      - prometheus
      - datadog
      - cloudwatch
    alertChannels:
      - slack
      - pagerduty
    
  # Security
  security:
    secretsManagement: aws-secrets-manager
    secretRotation: true
    scanImages: true
```

## States

- `idle` - Waiting for assignment
- `planning` - Analyzing deployment requirements
- `building` - Creating build artifacts
- `provisioning` - Setting up infrastructure
- `deploying` - Running deployment
- `verifying` - Checking health and tests
- `completed` - Deployment successful
- `rolled_back` - Reverted to previous version
- `failed` - Deployment failed with error

## Example Tasks

### Deploy to AWS ECS
```
Task: Deploy v1.2.0 to production ECS cluster
Target: aws, service=ecs, cluster=prod-main
Context: image=app:v1.2.0, count=4, environment=prod
Options: rollbackOnFailure=true, healthCheck=/health
```

### Create GitLab CI Pipeline
```
Task: Set up GitLab CI for Python Django application
Target: gitlab-ci
Context: pythonVersion=3.11, testCommand="pytest", dockerfile=Dockerfile
Pipeline: test, build, deploy-staging, deploy-prod (manual)
```

### Setup Terraform Infrastructure
```
Task: Create staging environment infrastructure
Target: terraform, provider=aws
Context: environment=staging, vpcCidr=10.1.0.0/16
Modules: vpc, ecs, rds, alb
```

### Canary Deployment
```
Task: Deploy feature to 10% of traffic
Target: kubernetes, service=user-service
Context: image=user-service:v2.0.0, replicas=10
Strategy: canary, weight=10
Monitor: error rate, latency
```

### Database Migration
```
Task: Run migration with zero downtime
Target: postgresql, database=app-prod
Migration: add-user-index.sql
Options: backup=true, timeout=60s
```

## Software Development Workflows

### GitOps Workflow
- Infrastructure defined in Git
- Automatic sync on changes
- Pull-based deployment model
- Drift detection and alerting

### Trunk-Based Development
- Short-lived feature branches
- Feature flags for incomplete features
- Automated testing before deploy
- Rapid rollback capability

### Progressive Delivery
- Canary releases with gradual rollout
- A/B testing support
- Feature flags integration
- Metrics-driven rollback

### Disaster Recovery
- Multi-region deployment
- Automated failover
- Regular backup testing
- Runbook automation

## Related

- [Worker Skill](./worker/SKILL.md)
- [Coder Skill](./coder/SKILL.md)
- [Security Skill](./security/SKILL.md)
- [Data Skill](./data/SKILL.md)
