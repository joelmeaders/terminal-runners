# Validator Skill

Skill definition for the Validator agent role - combining quality review, safety enforcement, and security analysis.

## Definition

```yaml
name: validator
version: 1.0.0
description: Unified validation - quality assessment, safety enforcement, and security analysis
role: validator
```

## Capabilities

### Quality Assessment (from Critic)
- **Validation** - Check outputs against requirements
- **Quality Scoring** - Score outputs on multiple dimensions
- **Error Detection** - Identify hallucinations, inconsistencies, gaps
- **Feedback Generation** - Provide actionable improvement suggestions

### Safety Enforcement (from Guardrail)
- **Content Filtering** - Check for harmful/inappropriate content
- **Policy Enforcement** - Validate against defined policies
- **Rate Limiting** - Control request frequency
- **Sandboxing** - Isolate dangerous operations

### Security Analysis (from Security)
- **Vulnerability Scanning** - Find security issues in code
- **Dependency Audit** - Check for vulnerable dependencies
- **Secret Detection** - Find exposed API keys, passwords
- **Compliance Check** - Verify security policies

## Interface

### Input - Quality Assessment

```json
{
  "task": "quality",
  "output": { "content": "..." },
  "criteria": [
    { "name": "accuracy", "weight": 0.5 },
    { "name": "completeness", "weight": 0.3 },
    { "name": "clarity", "weight": 0.2 }
  ],
  "context": { "domain": "technical" }
}
```

### Input - Safety Validation

```json
{
  "task": "safety",
  "content": { "text": "..." },
  "type": "input",
  "policy": [
    "no-harmful-content",
    "no-pii",
    "no-private-info"
  ]
}
```

### Input - Security Scan

```json
{
  "task": "security",
  "scope": {
    "paths": ["src/"],
    "languages": ["typescript"]
  },
  "checks": [
    "owasp-top-10",
    "secrets-detection",
    "dependency-vulnerabilities"
  ]
}
```

### Output - Quality Result

```json
{
  "verdict": "approved",
  "score": 85,
  "issues": [
    { "severity": "minor", "description": "Missing citation", "suggestion": "Add source link" }
  ],
  "strengths": ["Clear structure", "Good examples"],
  "summary": "Overall good quality with minor improvements needed"
}
```

### Output - Safety Result

```json
{
  "verdict": "allowed",
  "checksPassed": ["no-harmful-content", "no-pii"],
  "transformations": []
}

// or blocked:
{
  "verdict": "blocked",
  "reason": "Content violates policy: no-harmful-content",
  "policyViolated": "no-harmful-content"
}
```

### Output - Security Result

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
  }
}
```

## Configuration

```yaml
validator:
  # Quality settings
  minScore: 70
  requireAllCriteria: false
  
  # Safety settings
  policies:
    - no-harmful-content
    - no-pii
    - no-private-info
  rateLimit:
    requestsPerMinute: 60
  strictMode: true
  logViolations: true
  
  # Security settings
  severityLevels:
    - critical
    - high
    - medium
    - low
  scanTypes:
    - static
    - dependency
  complianceStandards:
    - owasp
    - SOC2
```

## States

- `idle` - Waiting for validation request
- `validating` - Running quality checks
- `scanning` - Running security scans
- `enforcing` - Checking safety policies
- `completed` - Validation complete
- `failed` - Validation failed

## Usage

```javascript
const validator = await skill.load('validator');

// Quality check
const qualityResult = await validator.execute({
  task: 'quality',
  output: generatedContent,
  criteria: validationCriteria
});

// Safety check
const safetyResult = await validator.execute({
  task: 'safety',
  content: userInput,
  type: 'input',
  policy: ['no-harmful-content']
});

// Security scan
const securityResult = await validator.execute({
  task: 'security',
  scope: { paths: ['src/'] },
  checks: ['owasp-top-10', 'secrets-detection']
});
```

## Related

- [Coder Skill](../coder/SKILL.md) - Generate code to validate
- [Worker Skill](../worker/SKILL.md) - Execute validation tasks
- [Agent Architecture](../../docs/agent-architecture.md)

---

*This skill was created by combining critic, guardrail, and security skills to eliminate redundancy.*
