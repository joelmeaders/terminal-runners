# Validator Skill

Skill definition for the Validator agent role - combining quality review, safety enforcement, and security analysis for software development workflows.

## Definition

```yaml
name: validator
version: 2.0.0
description: Unified validation - quality assessment, safety enforcement, and security analysis for software development
role: validator
domain: software_development
```

## Software Development Context

The Validator skill is specifically designed for software development workflows, handling:

### Code Quality Validation
- **Static Analysis** - Linting, code style enforcement, complexity analysis
- **Code Review** - Pull request validation, peer review assistance
- **Test Coverage** - Unit test validation, coverage threshold checking
- **Documentation** - API docs validation, README completeness
- **Type Checking** - TypeScript, Python type hints, Go types

### Security Validation
- **Vulnerability Scanning** - SAST/DAST, dependency scanning
- **Secret Detection** - API keys, tokens, credentials in code
- **OWASP Compliance** - Top 10 vulnerability checks
- **License Compliance** - Dependency license validation
- **Container Security** - Docker image scanning

### Safety & Policy Enforcement
- **Code Safety** - Prevent dangerous code patterns
- **Input Validation** - Sanitize user inputs, prevent injection
- **Rate Limiting** - API abuse prevention
- **Compliance** - GDPR, SOC2, HIPAA policy checks

## Capabilities

### Quality Assessment (from Critic)
- **Validation** - Check outputs against requirements and specifications
- **Quality Scoring** - Score code on multiple dimensions (maintainability, readability, efficiency)
- **Error Detection** - Identify bugs, anti-patterns, code smells
- **Feedback Generation** - Provide actionable improvement suggestions with line numbers
- **Diff Analysis** - Analyze changes between code versions

### Safety Enforcement (from Guardrail)
- **Content Filtering** - Check for harmful/inappropriate code patterns
- **Policy Enforcement** - Validate against defined coding policies
- **Rate Limiting** - Control request frequency for API endpoints
- **Sandboxing** - Isolate dangerous operations in test environments
- **Output Sanitization** - Clean sensitive data from logs/outputs

### Security Analysis (from Security)
- **Vulnerability Scanning** - Find security issues in code (SQL injection, XSS, CSRF)
- **Dependency Audit** - Check for vulnerable dependencies (CVE scanning)
- **Secret Detection** - Find exposed API keys, passwords, tokens in code
- **Compliance Check** - Verify security policies (OWASP, CWE, CERT)
- **Infrastructure Security** - Validate config files, Dockerfile, cloud configs

## Software-Specific Tools & Integrations

### Linting & Static Analysis
- ESLint, Pylint, ESLint, ShellCheck, golangci-lint
- SonarQube, CodeClimate, CodeMagic
- Prettier (formatting), EditorConfig

### Security Scanning
- Semgrep, Bandit (Python), FindSecBugs (Java)
- npm audit, pip-audit, Dependabot
- OWASP ZAP, Burp Suite (DAST)
- Trivy, Grype (container scanning)
- Gitleaks, TruffleHog (secrets detection)

### Testing & Coverage
- Jest, pytest, JUnit, Go test
- Coverage.py, Istanbul, kcov
- Mutation testing (Stryker, PIT)

### CI/CD Integration
- GitHub Actions, GitLab CI, Jenkins, CircleCI
- ArgoCD, Flux (GitOps)
- Docker, Kubernetes security policies

## Interface

### Input - Code Quality Assessment

```json
{
  "task": "quality",
  "output": {
    "type": "code",
    "language": "typescript",
    "content": "export function processUserData(input: string) {\n  return query(`SELECT * FROM users WHERE name = '` + input + `'`);\n}",
    "filePath": "src/userService.ts",
    "diff": "+export function processUserData..."
  },
  "criteria": [
    { "name": "correctness", "weight": 0.4 },
    { "name": "maintainability", "weight": 0.3 },
    { "name": "performance", "weight": 0.2 },
    { "name": "security", "weight": 0.1 }
  ],
  "context": {
    "projectType": "webapp",
    "framework": "react",
    "languageVersion": "typescript 5.0",
    "testCoverage": 85,
    "lintConfig": ".eslintrc.json"
  },
  "rules": [
    "no-var-requires",
    "prefer-const",
    "no-sql-injection"
  ]
}
```

### Input - Security Scan

```json
{
  "task": "security",
  "scope": {
    "paths": ["src/", "tests/", "config/"],
    "files": ["*.ts", "*.js", "*.py", "Dockerfile"],
    "exclude": ["node_modules/", "dist/", "*.test.ts"]
  },
  "language": "typescript",
  "checks": [
    "owasp-top-10",
    "secrets-detection",
    "dependency-vulnerabilities",
    "insecure-code-patterns",
    "container-security"
  ],
  "severityThreshold": "medium",
  "compliance": ["OWASP", "SOC2"],
  "tools": ["semgrep", "npm-audit", "trivy"]
}
```

### Input - Pull Request Validation

```json
{
  "task": "pr-validation",
  "pr": {
    "id": 123,
    "title": "Add user authentication",
    "description": "Implements OAuth2 login flow",
    "author": "developer@example.com",
    "baseBranch": "main",
    "headBranch": "feature/oauth",
    "files": ["auth/login.ts", "auth/oauth.ts", "tests/auth.test.ts"]
  },
  "checks": [
    "code-quality",
    "security-scan",
    "test-coverage",
    "documentation",
    "breaking-changes"
  ],
  "thresholds": {
    "minCoverage": 80,
    "maxComplexity": 15,
    "maxCriticalVulnerabilities": 0
  }
}
```

### Input - Dependency Audit

```json
{
  "task": "dependency-audit",
  "lockFiles": ["package-lock.json", "yarn.lock", "Gemfile.lock"],
  "allowlist": ["mit", "apache-2.0", "bsd-3-clause"],
  "blocklist": ["gpl-3.0", "agpl-3.0"],
  "maxAge": "30d",
  "severityThreshold": "high",
  "autoUpdate": true
}
```

### Output - Quality Result

```json
{
  "verdict": "approved",
  "score": 82,
  "dimensions": {
    "correctness": 95,
    "maintainability": 78,
    "performance": 85,
    "security": 70
  },
  "issues": [
    {
      "severity": "warning",
      "type": "code-smell",
      "file": "src/userService.ts",
      "line": 5,
      "message": "Function is too complex (cyclomatic complexity: 18)",
      "suggestion": "Extract into smaller functions",
      "rule": "complexity-max"
    },
    {
      "severity": "info",
      "type": "style",
      "file": "src/userService.ts",
      "line": 12,
      "message": "Prefer const over let",
      "suggestion": "Change 'let' to 'const'",
      "rule": "prefer-const"
    }
  ],
  "strengths": [
    "Good error handling with try-catch",
    "Proper TypeScript typing",
    "Consistent naming conventions"
  ],
  "metrics": {
    "linesOfCode": 245,
    "cyclomaticComplexity": 12,
    "cognitiveComplexity": 8,
    "maintainabilityIndex": 78
  },
  "summary": "Code meets quality standards with minor improvements suggested"
}
```

### Output - Security Result

```json
{
  "status": "completed",
  "findings": [
    {
      "severity": "critical",
      "type": "sql-injection",
      "file": "src/userService.ts",
      "line": 5,
      "message": "User input directly concatenated into SQL query",
      "description": "The 'input' parameter is interpolated directly into a SQL string, allowing SQL injection attacks",
      "cwe": "CWE-89",
      "recommendation": "Use parameterized queries or an ORM",
      "fix": "const result = await db.query('SELECT * FROM users WHERE name = $1', [input])",
      "tool": "semgrep"
    },
    {
      "severity": "high",
      "type": "hardcoded-secret",
      "file": "src/config.ts",
      "line": 10,
      "message": "Hardcoded API key detected",
      "cwe": "CWE-798",
      "recommendation": "Use environment variables or secrets management"
    },
    {
      "severity": "medium",
      "type": "xss",
      "file": "src/renderer.ts",
      "line": 45,
      "message": "Potential XSS: innerHTML used with user input",
      "cwe": "CWE-79",
      "recommendation": "Use textContent or sanitize input"
    }
  ],
  "summary": {
    "critical": 1,
    "high": 1,
    "medium": 3,
    "low": 5,
    "info": 12
  },
  "remediation": {
    "canAutoFix": true,
    "autoFixable": ["xss-1", "hardcoded-secret-1"],
    "requiresManual": ["sql-injection-1"]
  },
  "compliance": {
    "owasp": "FAIL - 1 critical, 2 medium",
    "soc2": "FAIL - Secret handling violations"
  }
}
```

### Output - PR Validation Result

```json
{
  "verdict": "needs-changes",
  "approved": false,
  "checks": {
    "security": {
      "status": "failed",
      "blocking": true,
      "findings": 3
    },
    "quality": {
      "status": "passed",
      "blocking": false,
      "score": 85
    },
    "coverage": {
      "status": "failed",
      "blocking": true,
      "current": 72,
      "required": 80,
      "delta": -8
    },
    "documentation": {
      "status": "warning",
      "blocking": false,
      "missing": ["API docs for new endpoints"]
    },
    "breaking-changes": {
      "status": "passed",
      "blocking": false,
      "changes": []
    }
  },
  "blockingIssues": [
    "Critical SQL injection vulnerability in src/userService.ts:5",
    "Test coverage below threshold: 72% < 80%"
  ],
  "suggestions": [
    "Consider adding integration tests for OAuth flow",
    "Update README with new authentication instructions"
  ],
  "reviewers": ["security-team", "code-owners"]
}
```

### Output - Dependency Audit Result

```json
{
  "status": "completed",
  "vulnerabilities": {
    "critical": [
      {
        "package": "lodash",
        "version": "4.17.15",
        "cve": "CVE-2021-23337",
        "severity": "critical",
        "fix": "upgrade to 4.17.21"
      }
    ],
    "high": [
      {
        "package": "axios",
        "version": "0.21.0",
        "cve": "CVE-2021-3749",
        "severity": "high",
        "fix": "upgrade to 0.21.2"
      }
    ]
  },
  "licenses": {
    "violations": [
      {
        "package": "fsevents",
        "license": "GPL-3.0",
        "severity": "warning",
        "reason": "Copyleft license may require source disclosure"
      }
    ]
  },
  "outdated": [
    { "package": "react", "current": "17.0.2", "latest": "18.2.0" },
    { "package": "typescript", "current": "4.5.0", "latest": "5.0.0" }
  ],
  "recommendations": [
    "Upgrade lodash to 4.17.21 immediately (critical CVE)",
    "Consider upgrading to React 18 for performance benefits"
  ]
}
```

## Configuration

```yaml
validator:
  # Quality settings
  quality:
    minScore: 70
    requireAllCriteria: false
    maxComplexity: 15
    maxLinesPerFunction: 50
    enforceTypeChecking: true
    formatter: prettier
    linters:
      - eslint
      - typescript
      - import
    tools:
      - sonarqube
      - codeclimate
    failOnWarning: false
    
  # Safety settings
  safety:
    policies:
      - no-harmful-content
      - no-pii
      - no-private-info
      - no-unsafe-code
    rateLimit:
      requestsPerMinute: 60
      burstLimit: 100
    strictMode: true
    logViolations: true
    sandboxEnabled: true
    outputSanitization:
      enabled: true
      removeSecrets: true
      maskPatterns:
        - "\\b[A-Za-z0-9]{20,}\\b"  # API keys
        - "password\\s*[=:]\\s*\\S+"   # Passwords

  # Security settings
  security:
    severityLevels:
      - critical
      - high
      - medium
      - low
      - info
    scanTypes:
      - static
      - dependency
      - secrets
      - container
    complianceStandards:
      - owasp
      - cwe
      - cert
      - SOC2
      - PCI-DSS
    tools:
      semgrep:
        rules:
          - auto-detect
          - custom-rules
      npmAudit:
        severityThreshold: moderate
      trivy:
        scanContainers: true
        severityThreshold: HIGH
    secretDetection:
      enabled: true
      patterns:
        - aws-access-key
        - aws-secret-key
        - github-token
        - private-key
        - jwt
    dependencyAudit:
      autoCheck: true
      allowlist:
        - mit
        - apache-2.0
        - bsd-3-clause
        - isc
      blocklist:
        - gpl-3.0
        - agpl-3.0

  # CI/CD Integration
  cicd:
    enabled: true
    failOnBlocking: true
    commentOnPR: true
    assignReviewers: true
    blockMergeOnFailure: true
    autoFixPR: true
    thresholds:
      minCoverage: 80
      maxCriticalVulns: 0
      maxHighVulns: 0

  # File patterns
  filePatterns:
    code:
      - "*.ts"
      - "*.js"
      - "*.py"
      - "*.java"
      - "*.go"
      - "*.rs"
    config:
      - "Dockerfile"
      - "*.yaml"
      - "*.yml"
      - "*.json"
    exclude:
      - "node_modules/**"
      - "dist/**"
      - "build/**"
      - "*.test.ts"
      - "__pycache__/**"
```

## States

- `idle` - Waiting for validation request
- `validating` - Running quality checks
- `scanning` - Running security scans
- `enforcing` - Checking safety policies
- `auditing` - Checking dependencies
- `completed` - Validation complete
- `failed` - Validation failed with errors

## Usage Examples

### Basic Code Quality Check

```javascript
const validator = await skill.load('validator');

const result = await validator.execute({
  task: 'quality',
  output: {
    type: 'code',
    language: 'typescript',
    content: fs.readFileSync('src/userService.ts', 'utf-8'),
    filePath: 'src/userService.ts'
  },
  criteria: [
    { name: 'correctness', weight: 0.4 },
    { name: 'maintainability', weight: 0.3 },
    { name: 'security', weight: 0.3 }
  ]
});

console.log(`Quality Score: ${result.score}/100`);
if (result.verdict === 'approved') {
  console.log('Code passes quality gates');
}
```

### Security Scan with CI Integration

```javascript
const securityResult = await validator.execute({
  task: 'security',
  scope: {
    paths: ['src/', 'config/'],
    exclude: ['node_modules/', 'dist/']
  },
  language: 'typescript',
  checks: ['owasp-top-10', 'secrets-detection', 'dependency-vulnerabilities'],
  compliance: ['OWASP', 'SOC2'],
  tools: ['semgrep', 'npm-audit', 'trivy']
});

// Block merge if critical vulnerabilities found
if (securityResult.summary.critical > 0) {
  await github.setCommitStatus({
    state: 'failure',
    context: 'security scan',
    description: `${securityResult.summary.critical} critical vulnerabilities found`
  });
  throw new Error('Blocking: Critical security vulnerabilities');
}
```

### Pull Request Validation Pipeline

```javascript
const prResult = await validator.execute({
  task: 'pr-validation',
  pr: {
    id: prNumber,
    files: changedFiles,
    baseBranch: 'main',
    headBranch: branchName
  },
  checks: ['security', 'quality', 'coverage', 'documentation'],
  thresholds: {
    minCoverage: 80,
    maxComplexity: 15,
    maxCriticalVulnerabilities: 0
  }
});

// Add review comments
for (const issue of prResult.issues) {
  await github.addPullRequestReviewComment({
    body: issue.suggestion,
    path: issue.file,
    line: issue.line
  });
}

// Set status check
await github.setCommitStatus({
  state: prResult.approved ? 'success' : 'failure',
  context: 'validator/pr-checks'
});
```

### Pre-commit Hook Integration

```javascript
// In pre-commit hook or CI
const validator = await skill.load('validator');

const stagedFiles = await git.getStagedFiles();
for (const file of stagedFiles) {
  const result = await validator.execute({
    task: 'quality',
    output: {
      type: 'code',
      language: detectLanguage(file),
      content: await git.getStagedContent(file),
      filePath: file
    },
    context: { staged: true }
  });
  
  if (result.score < 70) {
    console.error(`Quality gate failed for ${file}`);
    process.exit(1);
  }
}
```

## Related

- [Coder Skill](../coder/SKILL.md) - Generate code to validate
- [Orchestrator Skill](../orchestrator/SKILL.md) - Coordinate validation tasks
- [Worker Skill](../worker/SKILL.md) - Execute validation tasks
- [Deployer Skill](../deployer/SKILL.md) - Validate deployment configs
- [Agent Architecture](../../docs/agent-architecture.md)
- [Development Guide](../../docs/development-guide.md)

---

*This skill was created by combining critic, guardrail, and security skills to eliminate redundancy and specialize for software development workflows.*
