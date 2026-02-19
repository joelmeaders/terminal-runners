# Critic Skill

Skill definition for the Critic agent role.

## Definition

```yaml
name: critic
version: 1.0.0
description: Evaluates outputs against criteria and suggests improvements
role: critic
```

## Capabilities

- **Validation** - Check outputs against requirements
- **Quality Assessment** - Score outputs on multiple dimensions
- **Error Detection** - Identify hallucinations, inconsistencies, gaps
- **Feedback Generation** - Provide actionable improvement suggestions

## Interface

### Input

```json
{
  "output": { "content": "..." },
  "criteria": [
    { "name": "accuracy", "weight": 0.5 },
    { "name": "completeness", "weight": 0.3 },
    { "name": "clarity", "weight": 0.2 }
  ],
  "context": { "domain": "technical" }
}
```

### Output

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

## Configuration

```yaml
critic:
  minScore: 70          # Minimum score to approve
  requireAllCriteria: false
  autoFix: false        # Attempt auto-fix for minor issues
```

## Usage

```javascript
const critic = await skill.load('critic');
const result = await critic.evaluate({
  output: generatedContent,
  criteria: validationCriteria
});
```

## Related

- [Planner Skill](../planner/SKILL.md)
- [Guardrail Skill](../guardrail/SKILL.md)
- [AgentMessage Protocol](../../docs/agent-message-protocol.md)
