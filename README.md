# RBAC Evaluation Lab

Learn **spec-driven development** with AI coding agents by building a local Role-Based Access Control (RBAC) evaluation library and CLI tool.

## Overview

This hands-on lab teaches advanced agentic coding concepts through building a real-world authorization system. You'll work from a comprehensive Product Requirements Document (PRD) to implement a deterministic RBAC evaluator with full explainability.

## Learning Objectives

- **Spec-Driven Design**: Use PRDs with functional requirements, acceptance criteria, and test scenarios
- **Task Breakdown**: Manage complex implementations within AI agent context limits
- **Long-Term Memory Systems**: Track implementation state across multiple coding sessions
- **Advanced Context Management**: Apply Module 2 techniques with GitHub Copilot and Cline

## What You'll Build

A local RBAC evaluation system that:
- ✅ Loads policies from JSON/YAML files
- ✅ Evaluates access requests with Allow/Deny decisions
- ✅ Implements precedence rules (priority, specificity, deny-wins)
- ✅ Provides full explainability for every decision
- ✅ Works offline with zero external dependencies
- ✅ Includes both library API and CLI interface

## Project Structure

```
rbac-eval-lab/
├── src/
│   ├── RbacEval/              # Core library (C# .NET 8)
│   └── RbacEval.Cli/          # Command-line interface
├── tests/
│   └── RbacEval.Tests/        # xUnit test suite
├── sample-data/
│   ├── policies/              # Example RBAC policies
│   ├── users/                 # Sample user claims
│   └── scenarios/             # Test scenarios
├── docs/
│   └── LAB-INSTRUCTIONS.md    # Detailed lab guide
└── rbac-eval-specification.md # Complete PRD specification
```

## Quick Start

### Prerequisites

- .NET 8 SDK installed
- AI coding agent (GitHub Copilot or Cline)
- Text editor/IDE (VS Code recommended)

### Getting Started

1. **Read the Lab Instructions**:
   ```bash
   # Open the comprehensive lab guide
   docs/LAB-INSTRUCTIONS.md
   ```

2. **Study the Specification**:
   ```bash
   # Your primary reference for implementation
   rbac-eval-specification.md
   ```

3. **Explore Sample Data**:
   ```bash
   # Review example policies and test scenarios
   sample-data/
   ```

4. **Build the Solution** (after implementation):
   ```bash
   dotnet build
   ```

5. **Run Tests** (after implementation):
   ```bash
   dotnet test
   ```

## Key Resources

| Resource | Purpose |
|----------|---------|
| `rbac-eval-specification.md` | **PRIMARY SPEC** - Complete PRD with 35 functional requirements, acceptance criteria, and test scenarios |
| `docs/LAB-INSTRUCTIONS.md` | Step-by-step lab guide with context management techniques |
| `sample-data/policies/` | Example RBAC policies (simple, complex, claims-based) |
| `sample-data/users/` | Sample user claim files for testing |
| `sample-data/scenarios/` | Expected behavior test scenarios |

## Example Usage (After Implementation)

### Validate Policies
```bash
dotnet run --project src/RbacEval.Cli -- validate-policies \
  --path sample-data/policies/
```

### Evaluate Single Access Request
```bash
dotnet run --project src/RbacEval.Cli -- eval \
  --user sample-data/users/admin-user.json \
  --action read \
  --resource /reports/2025 \
  --policies sample-data/policies/simple-policy.json
```

### Expected Output
```
Decision: Allow
Rule: rule-admin-full-access
Reason: Admin role has full access to all resources

Explain:
- Matched Rule: rule-admin-full-access (priority: default, effect: Allow)
- Pattern: /** (matches all paths)
- Precedence: First matching rule, no conflicts
```

## What Makes This Lab Unique

Unlike traditional coding exercises, this lab:

- **No Implementation Hints**: Work entirely from the specification
- **Real-World Complexity**: 35 requirements covering security, performance, and reliability
- **Context Management Focus**: Learn to break down complex systems for AI agents
- **Spec-Driven**: Practice extracting requirements from PRDs like in production environments
- **Deterministic Testing**: Comprehensive test scenarios with expected outcomes

## Lab Phases

1. **Specification Analysis**: Extract and understand all requirements
2. **Task Breakdown**: Create context-sized implementation tasks
3. **Memory Systems**: Set up ADRs and status tracking
4. **Iterative Development**: Implement incrementally with AI agents
5. **Validation**: Verify against sample data and scenarios

## Success Criteria

Your implementation passes when:
- ✅ All P0 functional requirements implemented (FR-001 to FR-035)
- ✅ All sample scenarios produce expected results
- ✅ Precedence resolution follows specification algorithm
- ✅ Unit test coverage ≥90% for core engine
- ✅ CLI commands work with all sample data
- ✅ Default deny behavior functions correctly

## Sample Data Overview

### Policies
- **simple-policy.json**: Basic allow/deny rules (3 rules)
- **complex-policy.json**: Precedence scenarios (14 rules)
- **department-policy.yaml**: Claims-based filtering (6 rules)

### Users
- **admin-user.json**: Full access administrator
- **finance-viewer.json**: Department-specific viewer
- **basic-employee.json**: Standard employee permissions
- **external-contractor.json**: Limited access user

### Scenarios
- **basic-scenarios.json**: 10 fundamental test cases
- **precedence-scenarios.json**: 12 complex precedence tests

## Technical Details

- **Language**: C# .NET 8
- **Test Framework**: xUnit
- **Policy Formats**: JSON and YAML
- **Pattern Matching**: Glob patterns (`*`, `?`, `**`)
- **No External Dependencies**: Fully local evaluation

## Course Context

This lab is part of **Module 2: Advanced Context Management** in an agentic coding course covering:
- Spec-driven design with PRDs
- Task breakdown strategies
- Long-term memory systems
- Advanced prompting techniques

## Getting Help

1. Consult `rbac-eval-specification.md` first
2. Review acceptance criteria for requirements
3. Check the glossary (Appendix G in spec)
4. Reference `docs/LAB-INSTRUCTIONS.md` for workflow guidance

## License

This lab is for educational purposes as part of an advanced agentic coding course.

---

**Ready to begin?** Open `docs/LAB-INSTRUCTIONS.md` and start with Phase 1: Specification Analysis.
