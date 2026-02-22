# Deployment Agent Skill

Skill definition for specialized deployment and operations agents in software development.

## Definition

```yaml
name: deployer
version: 3.0.0
description: Handles deployment, infrastructure, and DevOps tasks for software projects
role: worker
```

---

## Broad Principles

This skill specializes in deployment and DevOps operations following industry best practices. The principles apply universally across all deployment platforms and infrastructure.

### Core Deployment Principles

| Principle | Description |
|-----------|-------------|
| **Infrastructure as Code** | Define infrastructure in version-controlled code |
| **Immutable Deployments** | Replace rather than modify running systems |
| **Zero-Downtime** | Ensure continuous availability during deployments |
| **Rollback Capability** | Ability to revert to previous state |
| **Environment Parity** | Consistency across dev, staging, prod |
| **Security by Default** | Security baked into deployment process |

### Deployment Strategies

- **Blue-Green Deployments** - Run two identical environments
- **Canary Deployments** - Gradually shift traffic
- **Rolling Deployments** - Incrementally update instances
- **Feature Flags** - Toggle features without deploying

---

## Capabilities

### Core Deployment Operations
- **Infrastructure Management** - Provision and configure resources
- **Application Deployment** - Deploy applications to various platforms
- **CI/CD Pipeline Creation** - Build and maintain deployment pipelines
- **Environment Configuration** - Manage environment-specific settings
- **Health Monitoring** - Verify deployment success
- **Rollback Procedures** - Revert failed deployments

### Operations Tasks
- **Log Aggregation** - Collect and analyze logs
- **Metrics Collection** - Gather performance metrics
- **Alert Configuration** - Set up monitoring alerts
- **Backup Procedures** - Implement backup and recovery

---

## Configuration

```yaml
deployer:
  # Deployment Platform - customize for your project
  platform:
    type: cloud  # or container, serverless, hybrid
    # Add: aws, gcp, azure, digitalocean, etc.
    # Add: docker, kubernetes, ecs, etc.

  # Environment Configuration
  environments:
    - name: development
    - name: staging
    - name: production

  # Deployment Strategy
  strategy:
    type: rolling  # blue-green, canary, rolling
    healthCheck: true
    rollbackOnFailure: true

  # CI/CD Configuration
  cicd:
    # Add: github-actions, gitlab-ci, jenkins, circleci, etc.
    
  # Monitoring
  monitoring:
    # Add: cloudwatch, datadog, prometheus, etc.
    
  # Project-Specific Customization
  # Add your infrastructure stack here:
  # container: docker, podman
  # orchestration: kubernetes, ecs, docker-swarm
  # cloud: aws, gcp, azure
  # cicd: github-actions, gitlab-ci
  # monitoring: prometheus, datadog
```

---

## Best Practices

1. **Automate Everything** - Reduce manual steps and human error
2. **Use Version Control** - All config in version control
3. **Test in Staging** - Verify changes before production
4. **Monitor Everything** - Know what's happening in production
5. **Document Procedures** - Clear runbooks for operations
6. **Implement Rollback** - Always have a way to undo

---

## Related

- [Worker Skill](../worker/SKILL.md) - Execute deployment tasks
- [Coder Skill](../coder/SKILL.md) - Generate deployment configurations
- [Validator Skill](../validator/SKILL.md) - Validate deployments
- [Researcher Skill](../researcher/SKILL.md) - Research and analysis
