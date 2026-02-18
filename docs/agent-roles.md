# Agent Roles & Specifications

This document defines the standard roles that agents can play in an orchestration system.

---

## Core Roles

### 1. Planner

**Purpose**: Break down high-level goals into executable steps

**Responsibilities**:
- Understand user intent
- Decompose into atomic tasks
- Identify dependencies between tasks
- Estimate task complexity

**Tools typically needed**:
- LLM for reasoning
- Task decomposition templates

**Input**: User goal or parent task
**Output**: Task list with dependencies

---

### 2. Executor

**Purpose**: Run tool calls and actions to accomplish tasks

**Responsibilities**:
- Execute specific actions (search, code, API calls)
- Handle tool errors gracefully
- Return structured results
- Report progress

**Tools typically needed**:
- File operations
- Web search/fetch
- Code execution
- API clients

**Input**: Specific task + context
**Output**: Task result or error

---

### 3. Critic

**Purpose**: Evaluate outputs and suggest improvements

**Responsibilities**:
- Validate outputs against requirements
- Check for hallucinations or errors
- Suggest corrections
- Approve or reject outputs

**Tools typically needed**:
- LLM for evaluation
- Validation schemas

**Input**: Output to evaluate + criteria
**Output**: Approval/rejection + feedback

---

### 4. Memory Manager

**Purpose**: Handle short-term and long-term memory

**Responsibilities**:
- Store working context
- Retrieve relevant past context
- Manage vector store (if used)
- Handle memory eviction

**Tools typically needed**:
- Vector store (optional)
- Short-term context buffer

**Input**: Information to store/retrieve
**Output**: Retrieved context

---

### 5. Guardrail Agent

**Purpose**: Enforce safety and policy

**Responsibilities**:
- Validate inputs for safety
- Check outputs for policy violations
- Enforce rate limits
- Sandbox dangerous operations

**Tools typically needed**:
- Content filtering
- Rate limiting
- Execution sandbox

**Input**: Action or output to validate
**Output**: Approved/rejected + reason

---

### 6. Coordinator (Orchestrator)

**Purpose**: Orchestrate multiple agents

**Responsibilities**:
- Select appropriate agents for tasks
- Manage task flow and dependencies
- Aggregate results
- Handle errors across agents

**Tools typically needed**:
- Agent spawning/management
- Result aggregation

**Input**: Complex goal
**Output**: Coordinated result

---

## Role Composition

Most agent systems combine multiple roles:

| System Type | Roles Combined |
|-------------|----------------|
| Simple tool-use | Planner + Executor |
| With validation | Planner + Executor + Critic |
| Full system | All 6 roles |

---

## Future Work

- Define skill interfaces for each role
- Create prompt templates per role
- Develop evaluation benchmarks per role
