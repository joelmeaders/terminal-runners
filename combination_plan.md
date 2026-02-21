# Combination Plan: Docs and Skills

## Part A: Documentation Combinations

### Doc Merge 1: Unified Agent Roles & Contracts
- **Source Files:**
  - `docs/agent-roles.md` (full role definitions)
  - `docs/agent-message-protocol.md` (role enum and payloads)
  - `docs/skill-schema.md` (YAML templates per role)
- **Target:** `docs/agent-architecture.md`
- **Rationale:** Role definitions duplicated in 4 places, causing maintenance burden
- **Content:**
  - Introduction to agent roles
  - Role definitions with responsibilities (from agent-roles.md)
  - Role enum and message payloads (from agent-message-protocol.md)
  - YAML skill templates (from skill-schema.md)

### Doc Merge 2: Unified Development Guide
- **Source Files:**
  - `docs/evaluation.md` (metrics, guardrails)
  - `docs/patterns.md` (architectural patterns)
- **Target:** `docs/development-guide.md`
- **Rationale:** Both contain safety/quality content that overlaps
- **Content:**
  - Evaluation criteria and metrics
  - Guardrails and safety patterns
  - Architectural patterns for agent systems
  - Best practices

### Keep Separate:
- `docs/vscode-testing.md` - Specific to VS Code testing workflow

---

## Part B: Skill Combinations

### Skill Merge 1: Validator (Critic + Guardrail + Security)
- **Source Skills:**
  - `skills/critic/SKILL.md` (quality review)
  - `skills/guardrail/SKILL.md` (safety enforcement)
  - `skills/security/SKILL.md` (vulnerability scanning)
- **Target:** `skills/validator/SKILL.md`
- **Rationale:** All 3 perform validation/review functions with similar patterns
- **Content:**
  - Input validation
  - Output validation
  - Security scanning
  - Policy enforcement
  - Quality assessment

### Skill Merge 2: Orchestrator (Planner + Coordinator)
- **Source Skills:**
  - `skills/planner/SKILL.md` (task decomposition)
  - `skills/coordinator/SKILL.md` (multi-agent orchestration)
- **Target:** `skills/orchestrator/SKILL.md`
- **Rationale:** Planner creates tasks → Coordinator distributes; tightly coupled
- **Content:**
  - Task decomposition and planning
  - Dependency analysis
  - Multi-agent workflow orchestration
  - Task distribution and tracking

### Keep Separate:
- `skills/coder/SKILL.md` - Specialized code generation
- `skills/worker/SKILL.md` - General task execution
- `skills/data/SKILL.md` - Data domain (different focus)
- `skills/deployer/SKILL.md` - Deployment specific
- `skills/memory/SKILL.md` - Memory specific

---

## Implementation Order

1. Create unified docs first (lower risk)
2. Then merge skills
3. Update references in remaining docs/skills
4. Remove old files

---

## Reduction Summary

| Before | After | Reduction |
|--------|-------|----------|
| 6 docs | 4 docs | 2 merged |
| 10 skills | 8 skills | 2 merged |
| **Total** | **12** | **4** |

