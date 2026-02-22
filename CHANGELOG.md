# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Common Changelog](https://commonform.github.io/changelog/).

---

## [2026-02-21] - Feature: Two New Agent Skills Added

### Added
- **Researcher Skill** - New skill for conducting deep research, analysis, and information synthesis
  - Located at `skills/researcher/`
  - Includes scripts for report generation, document analysis, and web search
  - Provides research methodology references and report templates
- **Planner Skill** - New skill for transforming objectives into detailed specifications and task plans
  - Located at `skills/planner/`
  - Includes templates and examples for task planning

### Updated
- README.md - Added Researcher and Planner to skills table
- README.md - Updated directory structure to include researcher/
- All existing SKILL.md files - Added cross-references to new Researcher skill

---

## [2026-02-21] - Task: Analyze docs and skills, find similarities and combine them

### Completed
- Analyzed all 6 docs and 10 skills for overlaps and redundancies
- Created docs_analysis.md documenting doc overlaps
- Created skills_analysis.md documenting skill overlaps
- Created combination_plan.md with merge strategy

### Doc Merges
- Combined agent-roles.md + agent-message-protocol.md + skill-schema.md → docs/agent-architecture.md
- Combined evaluation.md + patterns.md → docs/development-guide.md
- Removed 5 redundant doc files

### Skill Merges
- Combined critic + guardrail + security → skills/validator/SKILL.md
- Combined planner + coordinator → skills/orchestrator/SKILL.md
- Removed 5 redundant skill folders

### Results
- Docs: 6 → 4 (2 merged)
- Skills: 10 → 8 (2 merged)
- Total files reduced from 16 to 12 unified resources

### Notes
- All unified docs and skills maintain full functionality from source files
- References updated to point to new unified documents
- Ready for Task 2: Update all skills to be specialized for software planning and development

---

## [2026-02-21] - Initialize task management

### Completed
- Added .todo.md and CHANGELOG.md for project task tracking
- Configured git identity for commits
- Initialized task management system

---

*Previous entries from initial project setup*

---

## [2026-02-21] - Task: Update all skills to be specialized for software planning and development

### Completed
- Updated all 7 skills with software development context, tools, and configuration
- Added software-specific capabilities, input/output examples, and configuration options

### Skills Updated:
- **coder** (v2.0.0) - Added code generation, review, refactoring, test writing capabilities
- **worker** (v2.0.0) - Added build tasks, test execution, deployment tasks
- **data** (v2.0.0) - Added database ops, API integration, cache management
- **memory** (v2.0.0) - Added development context, session checkpoint/restore
- **deployer** (v2.0.0) - Added CI/CD, IaC, container orchestration
- **validator** (v2.0.0) - Added code quality, security scanning, safety enforcement
- **orchestrator** (v2.0.0) - Added sprint planning, release coordination, build pipelines

### Notes
- All skills now include software development-specific tools and workflows
- Ready for Task 3: Add subagent optimization patterns

---

## [2026-02-21] - Task: Add subagent optimization patterns to development skills

### Completed
- Added subagent delegation and parallel execution patterns to development-focused skills
- Created subagent optimization guidelines across codebase

### Skills Updated:
- **coder** - Added subagent delegation for code tasks, parallel execution for independent modules
- **orchestrator** - Added research/architecture parallel execution, multi-agent coordination
- **worker** - Added subagent delegation for subtasks, parallel execution patterns

### Patterns Added:
- Subagent delegation patterns for code development
- Parallel subagent execution for independent files/modules
- Multi-agent coordination protocols
- Result aggregation patterns
- Task distribution and chaining

### Notes
- All three main development skills now include comprehensive subagent optimization
- Ready for verification - all tasks in .todo.md are complete

---

## [2026-02-21] - Terminal Runners Framework Updates

### Completed
- Generalized all 7 skills to broad best practices (removed tech-specific content)
- Updated README with comprehensive 4-scenario usage guide (A, B, C, D)
- Renamed framework to Terminal Runners across project files
- Updated AgentZero project definition with description

### Skills Refactored
- coder, data, deployer, memory, orchestrator, validator, worker
- Added Configuration sections for project-specific customization

### Files Updated
- README.md - Comprehensive usage guide
- .a0proj/project.json - Terminal Runners title and description
- skills/*/SKILL.md - Technology-agnostic best practices
