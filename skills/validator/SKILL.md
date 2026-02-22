# Validator Skill

Skill definition for the Validator agent role - combining quality review, safety enforcement, and security analysis for software development workflows.

## Definition

```yaml
name: validator
version: 3.0.0
description: Unified validation - quality assessment, safety enforcement, and security analysis for software development
role: validator
domain: software_development
```

---

## Broad Principles

This skill specializes in validation and quality assurance for software development following best practices. The principles apply to any validation approach.

### Core Validation Principles

| Principle | Description |
|-----------|-------------|
| **Automated Checks** | Automate repetitive validation tasks |
| **Early Detection** | Find issues as early as possible |
| **Comprehensive Coverage** | Validate multiple aspects of quality |
| **Clear Reporting** | Provide actionable feedback |
| **Standards Compliance** | Ensure adherence to best practices |

### Validation Areas

- **Code Quality** - Static analysis, complexity, maintainability
- **Security** - Vulnerability detection, compliance
- **Testing** - Coverage, test quality
- **Documentation** - Completeness, accuracy
- **Performance** - Bottlenecks, optimization opportunities

---

## Capabilities

### Code Quality Validation
- **Static Analysis** - Linting, code style enforcement
- **Complexity Analysis** - Measure cyclomatic complexity
- **Code Review** - Pull request validation
- **Test Coverage** - Validate coverage thresholds
- **Documentation** - API docs, README validation

### Security Validation
- **Vulnerability Scanning** - Detect known vulnerabilities
- **Secret Detection** - Find credentials in code
- **Security Best Practices** - OWASP compliance checks
- **Dependency Scanning** - Check for vulnerable dependencies
- **License Compliance** - Validate dependency licenses

### Quality Gates
- **Automated Checks** - Run validation automatically
- **Threshold Enforcement** - Block below quality bar
- **Reporting** - Generate validation reports
- **Remediation Guidance** - Suggest fixes for issues

---

## Configuration

```yaml
validator:
  # Quality Thresholds
  quality:
    minCoverage: 80
    maxComplexity: 10
    maxLineLength: 120

  # Security Configuration
  security:
    scanDependencies: true
    checkSecrets: true
    # Add: snyk, dependabot, trivy, etc.

  # Linting Configuration
  linting:
    # Add: eslint, pylint, rubocop, golangci-lint, etc.

  # Testing Configuration
  testing:
    # Add: <your-test-framework>

  # Project-Specific Customization
  # Customize validation tools for your project:
  # staticAnalysis: eslint, pylint, rubocop
  # security: snyk, dependabot, trivy
  # coverage: <your-coverage-tool>
```

---

## Best Practices

1. **Automate Everything** - Run validation in CI/CD
2. **Fail Fast** - Catch issues early in the pipeline
3. **Provide Context** - Explain why something failed
4. **Be Actionable** - Suggest fixes, not just problems
5. **Maintain Standards** - Keep validation rules updated

---

## Related

- [Coder Skill](../coder/SKILL.md) - Generates code to validate
- [Worker Skill](../worker/SKILL.md) - Executes validation
- [Researcher Skill](../researcher/SKILL.md) - Research and analysis
- [Deployer Skill](../deployer/SKILL.md) - Deploys with validation gates
