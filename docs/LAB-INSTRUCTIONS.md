# RBAC Evaluator Lab - Spec-Driven Development

## Lab Overview

In this hands-on lab, you will build a local RBAC (Role-Based Access Control) evaluation CLI and library using **spec-driven development** with AI coding agents (GitHub Copilot and Cline).

### Learning Objectives

By completing this lab, you will:

1. Apply **spec-driven design** principles using a comprehensive Product Requirements Document (PRD)
2. Practice **task breakdown** to manage complex implementations within context limits
3. Implement **long-term memory systems** to track implementation progress across sessions

---

## The Challenge

Build a deterministic, local RBAC evaluation engine that:
- Loads policies from JSON/YAML files
- Evaluates access requests with full explainability
- Implements precedence rules (priority, specificity, deny-wins)
- Provides both library API and CLI interface
- Passes comprehensive test scenarios

**Important**: You will NOT receive implementation hints or code templates. Your primary resource is the specification document.

---

## How to Complete This Lab

This lab is designed to be completed using AI coding agents with minimal manual intervention. Your goal is to craft prompts and configuration files that enable the agent to work autonomously through the entire implementation.

### The Workflow (7 Steps)

| Step | Action | Output |
|------|--------|--------|
| 1 | **Analyze the PRD** | Understanding of requirements, constraints, and acceptance criteria |
| 2 | **Create a Plan** | High-level implementation approach and architecture |
| 3 | **Break Down into Tasks** | Ordered list of context-sized tasks with dependencies |
| 4 | **Persist Artifacts** | `TASKS.md`, ADRs, optional `.clinerules` or `agents.md` files |
| 5 | **Execute Tasks** | Implement each task incrementally |
| 6 | **Document Results** | Update task status, record decisions, add implementation notes |
| 7 | **Verify Scenarios** | Run test scenarios and validate expected outcomes |

### Single Prompt Approach (Recommended)

Write a comprehensive prompt that instructs the agent to:

```
Analyze the specification in rbac-eval-specification.md and:
1. Extract all functional requirements (FR-001 to FR-035)
2. Create an implementation plan organized by component
3. Break the plan into tasks that fit within context limits
4. Save the task list to TASKS.md
5. For each task:
   - Implement according to the spec
   - Write unit tests
   - Mark the task complete
   - Document any design decisions in docs/adr/
6. After completing all tasks, run verification against sample-data/scenarios/
```

### Using Rule Files (Optional Enhancement)

Create persistent configuration files to guide the agent:

- **`.clinerules`** - Project-specific instructions for Cline
- **`agents.md`** - Role definitions and workflow guidance  
- **`.roo/rules/`** - Modular rules for different phases

### What Gets Persisted

Throughout the lab, the agent should create and maintain:

| File | Purpose |
|------|---------|
| `TASKS.md` | Master task list with checkboxes and status |
| `docs/adr/ADR-*.md` | Architecture Decision Records |
| `TASK-STATUS.md` or `.cline/context.md` | Implementation notes and learnings |
| `.clinerules` (optional) | Agent configuration rules |

### Key Principle

The rest of this document provides **detailed guidance** for each step. However, a well-crafted prompt should enable the agent to work through these steps autonomously. Consult the sections below as reference when needed.

---

## Project Structure

```
rbac-eval-lab/
├── src/
│   ├── RbacEval/              # Class library (already scaffolded)
│   └── RbacEval.Cli/          # Console CLI (already scaffolded)
├── tests/
│   └── RbacEval.Tests/        # xUnit tests (already scaffolded)
├── sample-data/
│   ├── policies/              # Sample policy files
│   ├── users/                 # Sample user claim files
│   └── scenarios/             # Test scenario files
├── docs/
│   └── LAB-INSTRUCTIONS.md    # This file
├── rbac-eval-specification.md # PRIMARY SPECIFICATION
└── RbacEval.sln               # Solution file
```

---

## Your Primary Resource: The Specification

**Location**: `rbac-eval-specification.md`

This comprehensive PRD contains everything you need:

- **Functional Requirements (FR-001 to FR-035)**: What the system must do
- **Non-Functional Requirements (NFR-001 to NFR-026)**: Performance, security, reliability targets
- **Acceptance Criteria (AC-001 to AC-032)**: How to verify each requirement
- **Precedence Resolution Order**: Detailed algorithm for conflict resolution
- **Sample Policy Format**: Data structure examples
- **CLI Command Reference**: Expected interface
- **Test Scenarios**: Expected behavior descriptions

### How to read the Specification

1. **Start with Executive Summary**: Understand the problem and solution
2. **Study Functional Requirements**: Identify what needs to be built
3. **Review Acceptance Criteria**: Understand success conditions
4. **Check Non-Functional Requirements**: Performance and quality targets
5. **Examine Appendices**: Sample data formats and command structures

---

## Spec-Driven Development Workflow

### Phase 1: Specification Analysis

**Objective**: Extract requirements and create an implementation plan

**Steps**:
1. Read the specification thoroughly (`rbac-eval-specification.md`)
2. Identify all functional requirements (FR-001 through FR-035)
3. Understand the precedence resolution algorithm
4. Review acceptance criteria for each requirement
5. Create a high-level implementation plan

**Deliverable**: A task breakdown document (see Phase 2)

### Phase 2: Task Breakdown

**Objective**: Break down the implementation into manageable, context-sized tasks

Create a task breakdown document (e.g., `TASKS.md` or `.cline/task-plan.md`) that:

- Lists all major components to implement
- Breaks down each component into subtasks
- Estimates context complexity for each task
- Identifies dependencies between tasks
- Prioritizes based on the requirement priorities (P0, P1)

**Example Task Structure**:
```markdown
## Phase 1: Policy Loading (FR-001 to FR-003)
- [ ] Task 1.1: Define PolicySet data structure
- [ ] Task 1.2: Implement JSON policy parser
- [ ] Task 1.3: Implement YAML policy parser
- [ ] Task 1.4: Implement directory discovery

## Phase 2: Validation (FR-004 to FR-008)
- [ ] Task 2.1: Define validation error types
- [ ] Task 2.2: Implement schema validation
...
```

**Context Management Tip**: Each task should be completable within a single agent session without overflowing context.

### Phase 3: Long-Term Memory Setup

**Objective**: Create systems to track state across multiple sessions

Create memory files to maintain continuity:

1. **Task Status Tracker** (`TASK-STATUS.md`):
   - Track which tasks are complete, in-progress, or pending
   - Note any blockers or decisions made
   - Update after each work session

2. **Architecture Decision Records** (`docs/adr/`):
   - Document key design decisions
   - Explain rationale for technical choices
   - Reference specific requirements from the spec

3. **Implementation Notes** (`.cline/context.md` or similar):
   - Key learnings from each session
   - Implementation details for complex algorithms
   - Notes on precedence resolution approach

**Example ADR**:
```markdown
# ADR-001: Resource Pattern Matching Strategy

## Status
Accepted

## Context
FR-017, FR-018, FR-019 require glob pattern support (*, ?, **).
Need to decide between regex conversion vs custom matcher.

## Decision
Use custom glob matcher to avoid regex injection risks (NFR-006).

## Consequences
- More code to maintain
- Better security posture
- Clear separation from regex (FR-007)
```

### Phase 4: Iterative Implementation

**Objective**: Implement requirements incrementally using the agent

For each task:

1. **Load Context**: Reference spec, task list, and previous decisions
2. **Prompt the Agent**: Provide requirement IDs and acceptance criteria
3. **Implement**: Let the agent write code based on the spec
4. **Verify**: Use sample data to test against expected behavior
5. **Update Memory**: Mark task complete, document decisions

**Effective Agent Prompts**:
```
Implement FR-009 (single access request evaluation) according to the 
specification. The acceptance criteria are in AC-009. Use the sample 
data in sample-data/users/ and sample-data/policies/ to verify the 
implementation matches the expected behavior.
```

### Phase 5: Verification Using Sample Data

**Objective**: Validate implementation against provided test scenarios

The `sample-data/` directory contains:

- **Policies**: Simple and complex rule sets
- **Users**: Different permission profiles
- **Scenarios**: Expected outcomes for various access requests

**Verification Steps**:

1. Run the CLI with sample user files:
   ```bash
   dotnet run --project src/RbacEval.Cli -- eval \
     --user sample-data/users/admin-user.json \
     --action read \
     --resource /reports/2025 \
     --policies sample-data/policies/
   ```

2. Compare output against scenario expectations in:
   - `sample-data/scenarios/basic-scenarios.json`
   - `sample-data/scenarios/precedence-scenarios.json`

3. Validate that explain output shows:
   - Matched rules
   - Precedence path
   - Decision rationale

---

## Key Context Management Techniques

### 1. Referencing the Spec Effectively

When working with the agent:
- **Cite specific requirement IDs**: "Implement FR-012 (deny wins precedence)"
- **Reference acceptance criteria**: "Verify this meets AC-012-01"
- **Point to NFRs**: "Ensure performance meets NFR-001 (<10ms P99)"

### 2. Breaking Down Complex Requirements

Some requirements are complex (e.g., FR-013: specificity-based precedence). Break them down:

1. First implement basic pattern matching
2. Then add specificity calculation
3. Finally integrate into precedence resolution

### 3. Using Memory Files

Before each session:
- Review `TASK-STATUS.md` to know where you left off
- Check `docs/adr/` for previous architectural decisions
- Update context files with new learnings

### 4. Incremental Validation

Don't wait until everything is built to test:
- Validate policy loading immediately
- Test precedence with simple cases first
- Use sample scenarios progressively

---

## Expected Deliverables

By the end of this lab, you should have:

1. **Working Library** (`src/RbacEval/`):
   - Policy loading and validation
   - Evaluation engine with precedence resolution
   - Explainability system

2. **Functional CLI** (`src/RbacEval.Cli/`):
   - `eval` command for single evaluations
   - `validate-policies` command
   - `eval-batch` command (optional P1)

3. **Comprehensive Tests** (`tests/RbacEval.Tests/`):
   - Unit tests for core engine (≥90% coverage per NFR-015)
   - Precedence resolution tests
   - Pattern matching tests

4. **Documentation**:
   - Task breakdown document
   - ADRs for major decisions
   - Updated README with usage examples

---

## Success Criteria

Your implementation is successful when:

1. ✅ All P0 functional requirements (FR-001 to FR-035) are implemented
2. ✅ All sample scenarios produce expected results
3. ✅ Precedence resolution follows the algorithm in the spec
4. ✅ Unit test coverage ≥90% for core engine
5. ✅ CLI commands work with sample data
6. ✅ Default deny behavior works (no rules = Deny)
7. ✅ Explain output includes matched rules and precedence path

---

## Validation Commands

Test your implementation using the sample data:

### Validate Policies
```bash
dotnet run --project src/RbacEval.Cli -- validate-policies --path sample-data/policies/
```

**Expected**: All policies load successfully without validation errors

### Test Admin Access (Should Allow)
```bash
dotnet run --project src/RbacEval.Cli -- eval --user sample-data/users/admin-user.json --action read --resource /reports/2025/summary --policies sample-data/policies/simple-policy.json
```

**Expected**: Decision = Allow, Rule = rule-admin-full-access

### Test Secrets Deny (Should Deny)
```bash
dotnet run --project src/RbacEval.Cli -- eval --user sample-data/users/admin-user.json --action read --resource /secrets/api-keys --policies sample-data/policies/simple-policy.json
```

**Expected**: Decision = Deny, Rule = rule-deny-secrets

### Test Precedence (Priority Override)
```bash
dotnet run --project src/RbacEval.Cli -- eval --user sample-data/users/basic-employee.json --action read --resource /reports/2025/q1 --policies sample-data/policies/complex-policy.json
```

**Expected**: Decision = Allow, Rule = rule-q1-reports-allow (priority 100 wins)

### Test Default Deny
```bash
dotnet run --project src/RbacEval.Cli -- eval --user sample-data/users/basic-employee.json --action delete --resource /unknown/path --policies sample-data/policies/simple-policy.json
```

**Expected**: Decision = Deny, Reason = "No matching rules - default deny"

---

## Tips for Success

### Working with AI Agents

1. **Be Specific**: Reference requirement IDs and acceptance criteria
2. **Provide Context**: Share the spec section relevant to the task
3. **Verify Incrementally**: Test each component as it's built
4. **Document Decisions**: Update ADRs and task status after each session

### Managing Context Limits

1. **Break Tasks Down**: One requirement at a time when possible
2. **Use Memory Files**: Offload implementation details to documents
3. **Reference, Don't Copy**: Point to the spec instead of copying large sections
4. **Prioritize P0**: Focus on must-have features first

### Debugging Issues

1. **Check the Spec**: Verify your understanding of the requirement
2. **Use Sample Data**: Test against provided scenarios
3. **Review Explain Output**: Understand why decisions are made
4. **Validate Precedence**: Ensure priority → specificity → deny-wins order

---

## Additional Resources

- **Specification**: `rbac-eval-specification.md` (your primary reference)
- **Sample Data**: `sample-data/` directory (for testing)
- **Glossary**: See Appendix G in the specification
- **Exit Codes**: See Appendix E in the specification

---

## Questions?

If you encounter ambiguities:

1. Consult the specification first
2. Check acceptance criteria for clarification
3. Review the glossary (Appendix G)
4. Make reasonable assumptions and document them in ADRs

Remember: This lab tests your ability to work from specifications, not to guess implementation details. The spec contains everything you need.

---

**Good luck! Focus on the specification, manage your context well, and iterate incrementally.**
