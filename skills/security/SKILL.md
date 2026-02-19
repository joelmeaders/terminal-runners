# Security Agent Skill

Skill definition for security-focused agents.

## Definition

```yaml
name: security
version: 1.0.0
description: Performs security analysis, vulnerability scanning, and secure code review
role: critic
```

## Capabilities

- **Vulnerability Scanning** - Find security issues in code
- **Dependency Audit** - Check for vulnerable dependencies
- **Secret Detection** - Find exposed API keys, passwords
- **Compliance Check** - Verify security policies
- **Penetration Testing** - Basic security testing
- **Security Review** - Assess architecture for security

## Interface

### Input

```json
{
  "task": "Security audit of authentication module",
  "scope": {
    "paths": ["src/auth/"],
    "languages": ["typescript"]
  },
  "checks": [
    "owasp-top-10",
    "secrets-detection",
    "dependency-vulnerabilities"
  ],
  "context": {
    "framework": "express",
    "compliance": "SOC2"
  }
}
```

### Output

```json
{
  "status": "completed",
  "findings": [
    {
      "severity": "high",
      "type": "sql-injection",
      "file": "src/db/query.ts",
      "line": 45,
      "description": "User input directly in SQL query",
      "recommendation": "Use parameterized queries"
    }
  ],
  "summary": {
    "critical": 0,
    "high": 1,
    "medium": 3,
    "low": 5
  },
  "compliance": {
    "SOC2": "passed",
    "GDPR": "needs-review"
  }
}
```

## Configuration

```yaml
security:
  severityLevels:
    - critical
    - high
    - medium
    - low
    - info
  scanTypes:
    - static
    - dynamic
    - dependency
  complianceStandards:
    - owasp
    - SOC2
    - GDPR
    - HIPAA
  excludePaths:
    - node_modules
    - dist
    - "*.test.ts"
```

## States

- `idle` - Waiting for assignment
- `scanning` - Running security scans
- `analyzing` - Processing results
- `reporting` - Generating security report
- `completed` - Scan finished
- `failed` - Scan failed

## Example Tasks

### Scan for Secrets
```
Task: Check codebase for exposed secrets
Scope: entire repo
Checks: secrets-detection
```

### Dependency Audit
```
Task: Audit npm dependencies for vulnerabilities
Context: package-lock.json
```

## Related

- [Critic Skill](./critic/SKILL.md)
- [Coder Skill](./coder/SKILL.md)
- [Deployer Skill](./deployer/SKILL.md)
