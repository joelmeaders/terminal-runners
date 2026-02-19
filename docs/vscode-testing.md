# VS Code Copilot Skills Test Checklist

This document tracks testing of Agent Skills in VS Code/Copilot.

## Test Environment

- VS Code version: 
- Copilot extension version:
- OS: 

## Skills to Test

### Core Role Skills

- [ ] `skills/planner/SKILL.md` - Activation triggers, task decomposition
- [ ] `skills/worker/SKILL.md` - Task execution, state management  
- [ ] `skills/critic/SKILL.md` - Validation, feedback generation
- [ ] `skills/memory/SKILL.md` - Storage, retrieval, search
- [ ] `skills/guardrail/SKILL.md` - Content filtering, policy enforcement
- [ ] `skills/coordinator/SKILL.md` - Multi-agent orchestration

### Specialized Skills

- [ ] `skills/coder/SKILL.md` - Code generation, review, refactoring
- [ ] `skills/deployer/SKILL.md` - Deployment, infrastructure
- [ ] `skills/security/SKILL.md` - Vulnerability scanning, audit
- [ ] `skills/data/SKILL.md` - ETL, data processing

## Test Scenarios

### 1. Skill Activation
For each skill, test that it activates in the right context:
1. Open a new chat in Copilot
2. Send a prompt that should trigger the skill
3. Verify the skill's instructions are applied

### 2. Protocol Compliance
Verify each skill:
- Has valid YAML frontmatter (name, description)
- Has clear activation triggers
- Outputs structured JSON as specified

### 3. Cross-Skill Coordination
Test orchestrator coordinating workers:
1. Ask for a complex task
2. Verify planner decomposes it
3. Verify workers execute subtasks
4. Verify coordinator aggregates results

## Expected Results

Each skill should:
1. Load without errors
2. Activate on appropriate triggers
3. Produce outputs matching its interface spec

## Issues Found

| Date | Skill | Issue | Status |
|------|-------|-------|--------|
|      |       |       |        |

## Notes

- Test in a clean workspace to avoid context bleed
- Use different prompts to verify activation triggers work correctly
- Check both markdown rendering and functional behavior
