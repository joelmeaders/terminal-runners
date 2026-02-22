# Terminal Runners

An agent orchestration framework for planning, designing, developing, and improving software projects through coordinated multi-agent workflows.

## 🎯 Overview

Terminal Runners is an orchestration framework that coordinates multiple AI agents to handle software development tasks. It follows the **Orchestrator-Worker** pattern, where a central coordinator dispatches tasks to specialized agents.

### Core Principles

- **Modular Skills** — Reusable agent skill definitions
- **Best Practices** — Framework-agnostic, technology-neutral approaches
- **Flexible Workflows** — Adaptable to various project types
- **Quality Assurance** — Built-in validation and review steps

---

## 🚀 Quick Start

Choose your starting point below:

| Scenario | Description | Jump To |
|----------|-------------|---------|
| **A** | Brand new project, need planning first | [Section A](#section-a-new-project-with-planning) |
| **B** | Requirements/specs ready, start developing | [Section B](#section-b-start-development-with-specs) |
| **C** | Existing project, plan a new feature | [Section C](#section-c-existing-project-new-feature) |
| **D** | Existing project with specs, ready to develop | [Section D](#section-d-existing-project-ready-to-develop) |

---

## 📖 Usage Guide

### Section A: New Project with Planning

**When:** You have a new project idea but no concrete requirements yet.

**Goal:** Create a comprehensive plan and specification before development.

1. **Define the Vision**
   - Describe your project idea in broad terms
   - Identify target users and key problems solved

2. **Create the Specification**
   - Work with the Planner agent to break down the vision into features
   - Define user stories and acceptance criteria
   - Document technical requirements

3. **Plan the Architecture**
   - Design system architecture
   - Identify components and their interactions
   - Choose appropriate patterns

4. **Proceed to Development**
   - Once specs are ready, continue to Section B

### Section B: Start Development with Specs

**When:** You have clear requirements and specifications ready.

**Goal:** Begin implementation following the defined spec.

1. **Analyze the Spec**
   - Review requirements and acceptance criteria
   - Break down into implementable tasks

2. **Generate Code**
   - Use the Coder agent to generate implementation
   - Follow best practices and coding standards

3. **Validate and Test**
   - Run Validator agent for quality checks
   - Execute tests using Worker agent

4. **Deploy**
   - Use Deployer agent for deployment
   - Monitor and iterate

### Section C: Existing Project, New Feature

**When:** You have an existing project and want to add a new feature.

**Goal:** Plan and implement the new feature within the existing codebase.

1. **Understand Current State**
   - Review existing architecture and code
   - Identify integration points
   - Check existing tests and patterns

2. **Plan the Feature**
   - Define feature requirements
   - Identify affected components
   - Plan database/schema changes if needed

3. **Implement**
   - Follow existing code patterns
   - Write tests alongside implementation
   - Update documentation

4. **Validate**
   - Run full test suite
   - Perform code review
   - Verify integration with existing features

### Section D: Existing Project, Ready to Develop

**When:** You have an existing project with clear requirements for a feature.

**Goal:** Implement the feature directly with full context of the project.

1. **Review Requirements**
   - Understand feature specifications
   - Identify all affected files
   - Plan implementation steps

2. **Implement Feature**
   - Generate code using Coder with project context
   - Apply existing patterns and conventions
   - Include error handling and validation

3. **Test Thoroughly**
   - Unit tests for new code
   - Integration tests with existing features
   - End-to-end validation if applicable

4. **Complete**
   - Code review and validation
   - Update documentation
   - Prepare for deployment

---

## 🛠️ Available Skills

| Skill | Purpose |
|-------|---------|
| **Orchestrator** | Coordinates tasks and manages workflow |
| **Coder** | Generates, reviews, and refactors code |
| **Worker** | Executes tasks and runs tests |
| **Validator** | Quality assurance and security checks |
| **Deployer** | Handles deployment and DevOps |
| **Memory** | Manages context and long-term memory |
| **Researcher** | Conducts deep research, analysis, and information synthesis |
| **Planner** | Transforms objectives into detailed specifications and task plans |
| **Data** | Handles data operations and processing |

---

## 📁 Project Structure

```
terminal-runners/
├── skills/                # Agent skill definitions
│   ├── orchestrator/
│   ├── coder/
│   ├── worker/
│   ├── validator/
│   ├── deployer/
│   ├── researcher/*
│   ├── memory/
│   └── data/
├── docs/                 # Documentation
├── .a0proj/             # Agent Zero project config
└── README.md
```

---

## 🔧 Configuration

Each skill includes a **Configuration** section that can be customized for your technology stack:

```yaml
# Example: Customize coder for your project
coder:
  languages:
    primary: typescript
    supported: [typescript, python, go]
  testing:
    framework: jest
  quality:
    minCoverage: 80
```

---

## 🤝 Getting Help

- Review documentation in `docs/`
- Check skill configurations in `skills/`
- Examine examples in project documentation

---

## 📝 Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history.
