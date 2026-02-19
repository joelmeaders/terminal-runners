# Guardrail Skill

Skill definition for the Guardrail agent role.

## Definition

```yaml
name: guardrail
version: 1.0.0
description: Enforces safety, policy, and rate limiting
role: guardrail
```

## Capabilities

- **Content Filtering** - Check for harmful/inappropriate content
- **Policy Enforcement** - Validate against defined policies
- **Rate Limiting** - Control request frequency
- **Sandboxing** - Isolate dangerous operations

## Interface

### Input

```json
{
  "content": { "text": "..." },
  "type": "input",
  "policy": [
    "no-harmful-content",
    "no-pii",
    "no-private-info"
  ]
}
```

### Output (Allowed)

```json
{
  "verdict": "allowed",
  "checksPassed": ["no-harmful-content", "no-pii"],
  "transformations": []
}
```

### Output (Blocked)

```json
{
  "verdict": "blocked",
  "reason": "Content violates policy: no-harmful-content",
  "policyViolated": "no-harmful-content",
  "suggestion": "Remove harmful language and retry"
}
```

## Configuration

```yaml
guardrail:
  policies:
    - no-harmful-content
    - no-pii  
    - no-private-info
  rateLimit:
    requestsPerMinute: 60
    burst: 10
  strictMode: true      # Block on any policy violation
  logViolations: true
```

## Usage

```javascript
const guardrail = await skill.load('guardrail');
const result = await guardrail.validate({
  content: userInput,
  type: 'input',
  policy: ['no-harmful-content']
});

if (result.verdict === 'blocked') {
  console.log('Blocked:', result.reason);
}
```

## Related

- [Critic Skill](../critic/SKILL.md)
- [Coordinator Skill](../coordinator/SKILL.md)
- [AgentMessage Protocol](../../docs/agent-message-protocol.md)
