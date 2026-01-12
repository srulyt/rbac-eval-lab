# Rules-Based RBAC Evaluator - Product Requirements Document

## Document Information

| Field | Value |
|-------|-------|
| **Author(s)** | Spec Orchestrator Team |
| **Created** | 2026-01-12 |
| **Last Updated** | 2026-01-12 |
| **Status** | Draft |
| **Version** | 1.1 |
| **Reviewers** | [Pending Assignment] |

---

## Executive Summary

### Problem Statement

Organizations building internal tools, admin consoles, and microservices face a fundamental challenge: implementing correct, consistent, and auditable access control without the overhead of cloud-based identity infrastructure. While enterprise Identity and Access Management (IAM) solutions excel in cloud-connected environments, they introduce significant friction for scenarios requiring offline operation, local development, or air-gapped deployments.

The absence of lightweight, deterministic authorization tooling creates three critical pain points:

1. **Security correctness suffers** when teams implement ad-hoc permission checks
2. **Auditability gaps emerge** because most custom implementations lack explainability
3. **Debugging complexity increases** when authorization logic is scattered throughout application code

### Solution Overview

The Rules-Based RBAC Evaluator is a lightweight local library and CLI that evaluates access requests against versioned, human-readable policy files. Given local policy files (roles, permissions, resource patterns) and user claims, the system produces deterministic `Allow` or `Deny` decisions with comprehensive explainability reports.

Key capabilities include:
- **Zero external dependencies**: No network, database, or identity provider required
- **First-class explainability**: Every decision includes policy ID, matched rules, and precedence path
- **Deterministic evaluation**: Identical inputs always produce identical outputs, suitable for unit testing
- **Simple policy format**: YAML/JSON policies with no proprietary language or dynamic scripts

### Key Benefits

| Benefit | Description |
|---------|-------------|
| **Security Correctness** | Consistent, transparent access decisions for internal tools and microservices |
| **Auditability** | Explain output clarifies why decisions were made, aiding compliance and support |
| **Testability** | Deterministic behavior enables comprehensive unit testing of access rules |
| **Extensibility** | Clear API contracts enable future integration with cloud identity providers |
| **Developer Productivity** | Simple policy authoring with immediate validation feedback |

---

## Background & Market Analysis

### Market Context

The Identity and Access Management market is valued at **$16.16 billion in 2023** with projections reaching **$39.26 billion by 2030** at a 13.4% CAGR. Key market trends:

| Trend | Impact |
|-------|--------|
| Policy-as-Code | Security policies treated like application code |
| Shift-Left Security | Authorization testing moves earlier in development |
| Zero Trust Architecture | Fine-grained access control at every layer |
| Explainability Requirements | Regulations require demonstrable reasoning |
| DevSecOps Integration | Security tooling must fit developer workflows |

### Competitive Landscape

| Solution | Strengths | Limitations |
|----------|-----------|-------------|
| Open Policy Agent (OPA) | CNCF Graduated; extensive integrations | Steep learning curve; operational overhead |
| Casbin | Multi-language; flexible models | Limited explainability; complex model theory |
| Cloud IAM | Comprehensive logging; managed scalability | Requires network; vendor lock-in |
| Custom Implementations | Tailored to needs | Role explosion; no standardized explainability |

### Strategic Fit

The RBAC Evaluator occupies a strategic position addressing gaps in current solutions:

- **Zero external dependencies**: Works in air-gapped environments
- **First-class explainability**: Policy ID, rule match, and precedence path in every decision
- **Deterministic evaluation**: Suitable for unit testing and reproducible debugging
- **Simple policy format**: YAML/JSON with no proprietary language

### Target Audience

| Persona | Primary Needs |
|---------|---------------|
| Developer/SRE | Validate access rules offline; integrate library into internal tools |
| Auditor/Compliance | Understand decisions; generate compliance reports |
| Student/Learner | Practice RBAC concepts; immediate feedback |
| Support Engineer | Troubleshoot access issues; reproduce decisions |

---

## Goals & Success Metrics

### Product Goals

#### Primary Goals

| Goal ID | Goal | Success Criteria | Business Value |
|---------|------|------------------|----------------|
| PG-001 | Correct, deterministic access decisions | 100% reproducibility: identical inputs produce identical outputs across all platforms | Security correctness; trustworthy access control |
| PG-002 | Full explainability for every decision | Every decision includes matched rules, precedence path, policy version, and rationale | Audit compliance; support efficiency |
| PG-003 | Simple, maintainable policy authoring | Policies validatable via single CLI command; <5 min to create a new rule | Developer productivity; reduced policy errors |
| PG-004 | High testability | ≥90% unit test coverage; all precedence paths covered | Quality assurance; regression prevention |

#### Anti-Goals (Explicit Non-Objectives)

| Anti-Goal ID | What We Will NOT Do | Rationale |
|--------------|---------------------|-----------|
| AG-001 | Integration with external identity providers | Out of scope for v1; local-only operation by design |
| AG-002 | Persistent state or database storage | Stateless design ensures simplicity and reliability |
| AG-003 | Network calls or remote policy fetching | Offline operation is a core feature |
| AG-004 | Complex regex pattern matching | Glob patterns only; regex adds complexity and security risks |
| AG-005 | Dynamic scripting in policies | Data-only policies prevent injection attacks |

### Key Performance Indicators

#### Quality KPIs

| KPI ID | Name | Target | Measurement |
|--------|------|--------|-------------|
| KPI-Q01 | Policy validation error detection rate | ≥95% | Errors detected / Total errors |
| KPI-Q02 | Unit test coverage | ≥90% | Line coverage of core engine |
| KPI-Q03 | Precedence path test coverage | 100% | Covered paths / Documented paths |
| KPI-Q04 | Determinism rate | 100% | Matching outputs / Total test runs |
| KPI-Q05 | Critical bug count | 0 | Post-release critical bugs |

#### Performance KPIs

| KPI ID | Name | Target | Measurement |
|--------|------|--------|-------------|
| KPI-P01 | Single evaluation time | <10ms P99 | Benchmark suite |
| KPI-P02 | Batch throughput (1000 scenarios) | <1 second | End-to-end timing |
| KPI-P03 | Memory efficiency | <100MB peak | Memory profiler |
| KPI-P04 | Cold start time | <500ms | Process start to ready |
| KPI-P05 | Policy load time (10,000 rules) | <5 seconds | Parsing + validation |

### Success Metrics Summary

| Metric ID | Metric Name | Target | Priority |
|-----------|-------------|--------|----------|
| SM-001 | Evaluation correctness rate | 100% | P0 |
| SM-002 | Determinism pass rate | 100% (1000 runs, 3 platforms) | P0 |
| SM-003 | Unit test coverage (core engine) | ≥90% | P0 |
| SM-004 | Precedence test coverage | 100% of paths | P0 |
| SM-005 | Single eval P99 latency | <10ms | P0 |
| SM-006 | Batch throughput | <1 second for 1000 scenarios | P0 |
| SM-007 | Peak memory usage | <100MB | P0 |
| SM-013 | Cross-platform test pass rate | 100% (Windows/Linux/macOS) | P0 |
| SM-014 | Explain output completeness | 100% decisions include full trace | P0 |

---

## Functional Requirements

### Scope Boundaries

#### In Scope

- **Policy Management**: Loading, parsing, validating JSON/YAML policy files
- **Evaluation Engine**: Processing access requests with deterministic outcomes
- **Explainability**: Decision reports with rule matching and precedence
- **CLI Interface**: Commands for `eval`, `eval-batch`, `validate-policies`
- **Library API**: `Evaluate`, `Explain`, `Validate` functions
- **Resource Patterns**: Glob-like matching (`*`, `?`, `**`)

#### Out of Scope

- External Identity Provider integration
- Database/Persistence layer
- Network/HTTP calls
- Regex pattern matching
- Dynamic script policies
- Policy editor UI

### Requirements Summary

| Category | Count | P0 | P1 |
|----------|------:|---:|---:|
| Policy Management | 3 | 3 | 0 |
| Validation | 5 | 4 | 1 |
| Evaluation Engine | 11 | 8 | 3 |
| Explainability | 6 | 4 | 2 |
| CLI Interface | 5 | 3 | 2 |
| Library API | 5 | 5 | 0 |
| **Total** | **35** | **27** | **8** |

### Policy Management Requirements

| Req ID | Priority | Description |
|--------|----------|-------------|
| FR-001 | P0 | System shall load and parse policy definitions from JSON files |
| FR-002 | P0 | System shall load and parse policy definitions from YAML files |
| FR-003 | P0 | System shall automatically discover all policy files in a specified directory |

### Validation Requirements

| Req ID | Priority | Description |
|--------|----------|-------------|
| FR-004 | P0 | System shall validate policy files against defined schema |
| FR-005 | P0 | System shall detect and report duplicate rule IDs |
| FR-006 | P1 | System shall detect and warn about potentially conflicting rules |
| FR-007 | P0 | System shall reject unsupported resource patterns (regex) |
| FR-008 | P0 | System shall provide clear, actionable validation error reports |

### Evaluation Engine Requirements

| Req ID | Priority | Description |
|--------|----------|-------------|
| FR-009 | P0 | System shall evaluate a single access request and return Allow/Deny decision |
| FR-010 | P1 | System shall evaluate multiple access requests in a single batch operation |
| FR-011 | P0 | System shall deny access when no rules match (default deny) |
| FR-012 | P0 | When both Allow and Deny rules match, Deny shall prevail |
| FR-013 | P0 | More specific resource patterns shall take precedence over general patterns |
| FR-014 | P0 | Rules with explicit priority shall be evaluated in priority order |
| FR-015 | P0 | Rules shall only apply when user has matching role |
| FR-016 | P0 | Rules shall support filtering by user claims (key-value attributes) |
| FR-017 | P0 | System shall support `*` to match any characters within a single path segment |
| FR-018 | P1 | System shall support `?` to match exactly one character |
| FR-019 | P1 | System shall support `**` to match zero or more path segments |

### Precedence Resolution Order

When multiple rules match an access request, the system resolves conflicts using this deterministic order:

1. **Explicit Priority** ([FR-014](#evaluation-engine-requirements)): Rules with higher priority values are evaluated first
1. **Specificity** ([FR-013](#evaluation-engine-requirements)): Among rules at same priority, more specific patterns win
   - `/reports/2025/q1` > `/reports/2025/*` > `/reports/*` > `/**`
1. **Deny Wins** ([FR-012](#evaluation-engine-requirements)): If still tied after specificity, Deny overrides Allow
1. **Default Deny** ([FR-011](#evaluation-engine-requirements)): If no rules match at all, result is Deny

**Example Resolution**:

```text
Given:
  Rule A: Allow, priority=100, pattern=/reports/*
  Rule B: Deny, priority=100, pattern=/reports/2025/*
  Rule C: Allow, priority=200, pattern=/reports/2025/q1

Request: /reports/2025/q1

Resolution:
  1. Priority: Rule C (200) > Rules A,B (100) → Rule C applies first
  2. Rule C matches → Decision: Allow (from Rule C)

If Rule C didn't exist:
  1. Priority: Rules A,B both at 100
  2. Specificity: Rule B (/reports/2025/*) > Rule A (/reports/*)
  3. Rule B matches → Decision: Deny (from Rule B)
```

### Explainability Requirements

| Req ID | Priority | Description |
|--------|----------|-------------|
| FR-020 | P0 | System shall generate an explain report for every access decision |
| FR-021 | P0 | Explain report shall identify which rule(s) matched the request |
| FR-022 | P1 | Explain report shall include policy version for auditability |
| FR-023 | P0 | Explain report shall show the precedence evaluation path |
| FR-024 | P1 | When rules conflict, explain shall detail the conflict resolution |
| FR-025 | P0 | Explain output shall be deterministic and stable for same inputs |

### CLI Interface Requirements

| Req ID | Priority | Description |
|--------|----------|-------------|
| FR-026 | P0 | CLI shall support single access request evaluation (`eval`) |
| FR-027 | P1 | CLI shall support batch evaluation from scenario files (`eval-batch`) |
| FR-028 | P0 | CLI shall support policy file validation (`validate-policies`) |
| FR-029 | P1 | CLI shall export results in Markdown format |
| FR-030 | P0 | CLI shall format console output for readability (colors, plain text modes) |

### Library API Requirements

| Req ID | Priority | Description |
|--------|----------|-------------|
| FR-031 | P0 | Library shall expose `Evaluate` function returning decision |
| FR-032 | P0 | Library shall expose `Explain` function for decision details |
| FR-033 | P0 | Library shall expose `Validate` function for policy validation |
| FR-034 | P0 | Library shall define `PolicySet` data structure |
| FR-035 | P0 | Library shall define `AccessRequest` data structure |

---

## Non-Functional Requirements

### NFR Summary

| ID | Category | Title | Priority | Target |
|----|----------|-------|----------|--------|
| NFR-001 | Performance | Single evaluation response time | P0 | <10ms P99 |
| NFR-002 | Performance | Batch evaluation throughput | P0 | 1000 scenarios <1 second |
| NFR-003 | Performance | Memory consumption | P0 | <100MB peak |
| NFR-004 | Performance | Startup/initialization time | P1 | <500ms cold start |
| NFR-005 | Capacity | Policy file size limits | P0 | Up to 10MB / 10,000 rules |
| NFR-006 | Security | Input validation | P0 | All inputs validated; no injection |
| NFR-007 | Security | Policy file integrity | P0 | Detect malformed structures |
| NFR-008 | Security | Path traversal prevention | P0 | Block traversal attempts |
| NFR-009 | Security | No credential storage | P0 | Zero secrets stored or logged |
| NFR-010 | Reliability | Determinism guarantee | P0 | Identical inputs → identical outputs |
| NFR-011 | Reliability | Error handling | P0 | Graceful degradation with actionable errors |
| NFR-015 | Testability | Unit test coverage | P0 | ≥90% line coverage for core engine |
| NFR-016 | Testability | Precedence test cases | P0 | All precedence paths covered |
| NFR-018 | Usability | CLI exit codes | P0 | Standard codes (0=success, 1=error, 2=validation) |
| NFR-019 | Usability | Error message quality | P0 | Context, location, and remediation |
| NFR-021 | Portability | Cross-platform support | P0 | Windows, Linux, macOS |
| NFR-022 | Portability | Policy format support | P0 | JSON and YAML equivalent |
| NFR-024 | Compliance | No PII in logs | P0 | No user claims at Info level |
| NFR-025 | Constraints | Zero external dependencies | P0 | No network, database, or IdP calls |
| NFR-026 | Accessibility | CLI accessibility | P1 | Screen reader and high-contrast support |

### Performance Requirements

#### NFR-001: Single Evaluation Response Time

- **Requirement**: System shall complete single access request evaluation in <10ms (P99) on a typical development machine (4-core, 16GB RAM)
- **Rationale**: Developers integrating the library expect near-instantaneous response for interactive use
- **Measurement**: Benchmark tests measuring evaluation time excluding file I/O; 10,000 requests against 1,000-rule policy set

#### NFR-002: Batch Evaluation Throughput

- **Requirement**: System shall evaluate 1,000 batch scenarios in <1 second total (including file I/O)
- **Rationale**: CI/CD pipelines require fast feedback; source document explicitly mandates this target
- **Measurement**: End-to-end timing of `eval-batch` command with 1,000 scenario JSON file

#### NFR-003: Memory Consumption

- **Requirement**: System shall consume <100MB peak memory when processing typical workloads (up to 5,000 rules, 1,000 batch scenarios)
- **Rationale**: Developer machines may run multiple tools simultaneously
- **Measurement**: Memory profiling during batch evaluation; monitor peak working set

### Security Requirements

#### NFR-006: Input Validation and Sanitization

- **Requirement**: System shall validate all inputs (policy files, user claims, action strings, resource paths) against defined schemas; reject malformed inputs with descriptive errors
- **Rationale**: Defense in depth; prevent injection attacks and unexpected behavior
- **Measurement**: Schema validation tests, fuzzing tests, injection attempt tests

#### NFR-008: Path Traversal Prevention

- **Requirement**: System shall block resource patterns containing path traversal sequences (`..`, encoded variants)
- **Rationale**: Prevent potential security bypass through malicious patterns
- **Measurement**: Test cases with path traversal attempts; verify rejection

#### NFR-009: No Credential Storage

- **Requirement**: System shall not store, cache, or log any credentials, secrets, or sensitive authentication tokens
- **Rationale**: Policy evaluation tool should never handle or persist credentials
- **Measurement**: Code review and log output review

### Reliability Requirements

#### NFR-010: Determinism Guarantee

- **Requirement**: System shall produce identical evaluation results for identical inputs across all invocations, regardless of execution order, timing, or platform
- **Rationale**: Core requirement for RBAC correctness; auditors must reproduce decisions exactly
- **Measurement**: Run identical scenarios 1,000 times; verify byte-identical outputs; cross-platform comparison

#### NFR-011: Error Handling and Graceful Degradation

- **Requirement**: System shall handle all error conditions gracefully without crashing; return structured error responses with codes, descriptions, and remediation hints
- **Rationale**: CLI tools must not leave users confused; library consumers need predictable errors
- **Measurement**: Error injection tests; verify non-zero exit codes and structured output

### Portability Requirements

#### NFR-021: Cross-Platform Support

- **Requirement**: System shall run on Windows 10+, Linux (Ubuntu 20.04+, RHEL 8+), and macOS 12+
- **Rationale**: Development teams use diverse environments
- **Measurement**: CI/CD matrix testing; binary distribution testing on clean VMs

#### NFR-022: Policy Format Support

- **Requirement**: System shall support policy files in both JSON and YAML formats with equivalent functionality
- **Rationale**: Teams have different preferences; both formats common in DevOps
- **Measurement**: Equivalent test suites for both formats

### NFR-026: CLI Accessibility (P1)

- **Requirement**: CLI shall support accessibility standards for terminal-based applications
- **Rationale**: Microsoft accessibility standards apply to all products including CLI tools. Users with visual impairments should be able to use the tool with screen readers or high-contrast terminals.

**Acceptance Criteria**:

- System shall support standard terminal screen readers
- System shall provide `--no-color` flag for accessibility (see [FR-030](#cli-interface-requirements))
- Error messages shall be descriptive without relying on color coding alone
- JSON/structured output shall be available for programmatic consumption
- System shall support high-contrast terminal configurations
- Exit codes shall be machine-readable for automation

### Security Threat Model

The following threats have been identified and mitigated:

| Threat | Attack Vector | Severity | Mitigation | Related Requirement |
|--------|---------------|----------|------------|---------------------|
| Policy Injection | Malformed YAML/JSON with embedded scripts | High | Schema validation rejects non-data content | FR-004, NFR-006 |
| Privilege Escalation | Overly permissive patterns like `/**` | Medium | Validation warns on broad patterns | FR-006 |
| Path Traversal | `../` sequences in resource paths | High | Block traversal sequences in patterns | NFR-008 |
| Denial of Service | Extremely large policy files | Medium | Limit to 10MB/10,000 rules | NFR-005 |
| Information Disclosure | Verbose errors revealing system paths | Low | Redact absolute paths in error messages | NFR-019 |
| Rule Shadowing | Hidden conflicting rules | Medium | Conflict detection with warnings | FR-006 |

**Security Principles Applied**:

- **Defense in depth**: Multiple validation layers
- **Fail-secure**: Default deny when no rules match ([FR-011](#evaluation-engine-requirements))
- **Least privilege**: Rules only grant explicit permissions
- **Input validation**: All inputs validated before processing (NFR-006)

### Privacy Considerations

#### Data Processed

- User claims (roles, attributes) are processed as evaluation inputs
- No personal data is persisted to disk
- No telemetry or usage data is collected

#### Privacy by Design

- **Stateless operation**: No data retained between invocations
- **No network calls**: Data cannot be exfiltrated
- **Log level controls**: Claims only appear in Debug logs, not Info ([NFR-024](#nfr-summary))
- **Local execution**: All processing happens on user's machine

#### GDPR Alignment

- No consent required (no personal data storage)
- No data subject rights applicable (no data retained)
- No cross-border data transfer (local processing only)

#### Privacy Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Claims in log files | Debug-level only; user controls log destination |
| Policy files with sensitive patterns | User responsibility; no PII in patterns recommended |
| Explain output with user context | Output to stdout; user controls retention |

---

## Acceptance Criteria

### Policy Management Acceptance Criteria

#### AC-001: Valid JSON Policy Loading

- **Given** a valid JSON policy file at path `./policies/access.json`
- **When** the engine loads policies from that path
- **Then** all rules are parsed into memory
- **And** each rule has `id`, `effect`, `roles`, `resources`, and `actions` fields accessible

#### AC-002: Valid YAML Policy Loading

- **Given** a valid YAML policy file at path `./policies/access.yaml`
- **When** the engine loads policies from that path
- **Then** all rules are parsed into memory
- **And** rules are equivalent to JSON representation

#### AC-003: Directory Discovery

- **Given** a directory `./policies/` containing policy files in subdirectories
- **When** the engine loads policies from `./policies/`
- **Then** all `.json` and `.yaml`/`.yml` files are discovered and loaded
- **And** rules from all files are merged into single PolicySet

### Evaluation Engine Acceptance Criteria

#### AC-009: Allow Decision

- **Given** user with role `admin` requesting `read` on `/reports/2025/summary`
- **And** policy allows `admin` to `read` on `/reports/*`
- **When** evaluation runs
- **Then** decision is `Allow`

#### AC-011: Default Deny Behavior

- **Given** a request for resource `/secret/keys`
- **And** no policy rules match this resource
- **When** evaluation runs
- **Then** decision is `Deny`
- **And** explain cites "default-deny: no matching rules"

#### AC-012: Deny Wins Precedence

- **Given** Rule A: `Allow` role `editor` on `/docs/*`
- **And** Rule B: `Deny` role `editor` on `/docs/*`
- **And** user with role `editor` requests `/docs/readme`
- **When** evaluation runs
- **Then** decision is `Deny`
- **And** explain shows "Deny wins: Rule B overrides Rule A"

#### AC-013: Specificity-Based Precedence

- **Given** Rule A: `Deny` on `/reports/*`
- **And** Rule B: `Allow` on `/reports/2025/*`
- **When** user requests `/reports/2025/q1`
- **Then** decision is `Allow` because `/reports/2025/*` is more specific

### Explainability Acceptance Criteria

#### AC-020: Explain Report Structure

- **Given** any evaluation decision
- **When** explain is requested
- **Then** report includes: decision, matched rules, policy version, precedence path, and timestamp

#### AC-023: Precedence Path Display

- **Given** evaluation considered rules A, B, C
- **And** rule B won due to higher specificity
- **When** explain is generated
- **Then** report shows precedence path with each rule's match status and the applied rule

### CLI Acceptance Criteria

#### AC-026: Single Evaluation Command

- **Given** valid policy files and user claims file
- **When** running: `rbac-eval eval --user user.json --action "read" --resource "/reports/2025"`
- **Then** CLI outputs decision: `Allow` or `Deny`
- **And** exit code is 0 for Allow, 1 for Deny

#### AC-028: Policy Validation Command

- **Given** valid policy files in `./policies/`
- **When** running: `rbac-eval validate-policies --path ./policies`
- **Then** CLI outputs: "Validation passed. N rules loaded from M files."
- **And** exit code is 0

### Validation Acceptance Criteria

#### AC-004: Schema Validation

- **Given** a policy file with missing required field `effect`
- **When** validation runs
- **Then** error message specifies: "Missing required field 'effect' in rule 'rule-id' at line N"
- **And** validation fails with exit code 2

#### AC-005: Duplicate Rule Detection

- **Given** two policy files each containing a rule with ID `rule-admin-read`
- **When** policies are loaded from both files
- **Then** validation error reports: "Duplicate rule ID 'rule-admin-read' found in files A.yaml (line X) and B.yaml (line Y)"

#### AC-006: Conflicting Rule Warning

- **Given** Rule A with Allow on `/reports/*` and Rule B with Deny on `/reports/*` at same priority
- **When** validation runs
- **Then** validation warns: "Potential conflict: rules 'A' and 'B' have opposing effects for pattern '/reports/*'"
- **And** validation completes successfully (warning, not error)

#### AC-007: Regex Pattern Rejection

- **Given** a policy with resource pattern `/reports/[0-9]+/.*`
- **When** validation runs
- **Then** error specifies: "Unsupported regex pattern in rule 'rule-id'. Use glob patterns: *, ?, **"
- **And** validation fails with exit code 2

#### AC-008: Validation Error Report

- **Given** a policy file with three distinct validation errors
- **When** validation completes
- **Then** all three errors are reported with file path, line number, and remediation hint
- **And** errors are sorted by file path, then line number

### Library API Acceptance Criteria

#### AC-031: Evaluate Function

```csharp
Decision Evaluate(AccessRequest request, PolicySet policies)
```

- **Given** valid `AccessRequest` and `PolicySet`
- **When** `Evaluate` is called
- **Then** returns `Decision.Allow` or `Decision.Deny`

#### AC-032: Explain Function

```csharp
ExplainReport Explain(Decision decision)
```

- **Given** a `Decision` from `Evaluate`
- **When** `Explain` is called
- **Then** returns `ExplainReport` with matched rules, precedence path, and policy version

---

## Dependencies & Assumptions

### Technical Constraints

| Constraint | Description | Rationale |
|------------|-------------|-----------|
| No network calls | System shall not make any HTTP, DNS, or socket connections | Local-only operation; works in air-gapped environments |
| No database | System shall not use any database (embedded or external) | Stateless design; all data from local files |
| No identity provider | System does not authenticate users; evaluates provided claims | Separation of concerns; authentication is upstream |
| No dynamic scripts | Policy files contain data only; no executable code | Security; prevents policy injection attacks |
| Pattern restrictions | Resource patterns limited to glob-style (`*`, `?`, `**`); no regex | Predictability and security |

### Environmental Assumptions

| Assumption | Description |
|------------|-------------|
| File system access | Tool has read access to policy files and write access for output files |
| Sufficient memory | Host has at least 256MB available RAM |
| UTF-8 encoding | All policy files and inputs use UTF-8 encoding |
| Single invocation | Tool is invoked per evaluation; no daemon mode |
| Caller provides claims | User claims are provided by caller; tool does not fetch identity |

### Dependency Constraints

| Constraint | Description |
|------------|-------------|
| Runtime only | Single runtime dependency (e.g., .NET 8 runtime) |
| No external libraries for core | Evaluation engine uses no external parsing libraries |
| Bundled schemas | JSON Schema for policy validation bundled with distribution |

---

## Risks & Mitigations

| Risk ID | Risk | Likelihood | Impact | Mitigation Strategy |
|---------|------|------------|--------|---------------------|
| R-001 | Ambiguous policies cause unexpected access decisions | Medium | High | Provide strong validation with warnings for overlapping rules; clear documentation |
| R-002 | Explain output bloat makes reports unusable | Medium | Medium | Cap explain steps at ≤50; summarize non-matching rules |
| R-003 | Pattern misuse leads to overly permissive rules | Medium | High | Clear documentation; validation hints for common mistakes; warn on `/**` patterns |
| R-004 | Performance degradation with large policy sets | Low | Medium | Benchmark with 10,000-rule sets; optimize hot paths |
| R-005 | Cross-platform inconsistency | Low | High | CI matrix testing on all platforms; avoid platform-specific APIs |

---

## Open Questions & Future Considerations

### Open Questions

1. **Policy versioning strategy**: How should policy version be specified and tracked across files?
2. **Claim type coercion**: Should claims support typed comparisons (numeric, date) beyond string matching?
3. **Policy inheritance**: Should policies support inheritance or composition from base policies?

### Future Considerations (Post-MVP)

| Item | Description | Rationale |
|------|-------------|-----------|
| Identity provider integration | Optional Azure AD / Entra ID claim fetching | Enable cloud-connected scenarios |
| Policy editor UI | Visual tool for policy authoring | Improve accessibility for non-developers |
| Watch mode | Monitor policy files and re-validate on change | Developer experience improvement |
| Policy linting | Additional best-practice checks beyond schema | Reduce policy authoring errors |

---

## Appendix

### A. Test Scenarios Summary

| Scenario ID | Description | Related Requirements |
|-------------|-------------|---------------------|
| TS-001 | End-to-end policy loading and evaluation | FR-001, FR-002, FR-003, FR-009 |
| TS-002 | Precedence resolution (deny wins, specificity, priority) | FR-012, FR-013, FR-014 |
| TS-003 | Claims-based access control | FR-015, FR-016 |
| TS-004 | Batch evaluation with Markdown output | FR-010, FR-027, FR-029 |

### B. Sample Policy File

```json
{
  "version": "1.0.0",
  "rules": [
    {
      "id": "rule-admin-full",
      "effect": "Allow",
      "roles": ["admin"],
      "actions": ["*"],
      "resources": ["/**"]
    },
    {
      "id": "rule-viewer-read",
      "effect": "Allow",
      "roles": ["viewer"],
      "actions": ["read"],
      "resources": ["/reports/*", "/dashboards/*"]
    },
    {
      "id": "rule-deny-secrets",
      "effect": "Deny",
      "roles": ["*"],
      "actions": ["*"],
      "resources": ["/secrets/**"],
      "priority": 1000
    }
  ]
}
```

### C. Sample User Claims File

```json
{
  "userId": "alice@contoso.com",
  "roles": ["employee", "finance-viewer"],
  "claims": {
    "department": "finance",
    "level": "senior"
  }
}
```

### D. CLI Command Reference

| Command | Description | Example |
|---------|-------------|---------|
| `eval` | Evaluate single access request | `rbac-eval eval --user user.json --action "read" --resource "/reports/2025"` |
| `eval-batch` | Evaluate batch scenarios | `rbac-eval eval-batch --scenarios scenarios.json --out results.md` |
| `validate-policies` | Validate policy files | `rbac-eval validate-policies --path ./policies` |

### E. Exit Codes

| Code | Meaning |
|-----:|---------|
| 0 | Success (or Allow decision) |
| 1 | Runtime error (or Deny decision for eval) |
| 2 | Validation error |
| 3 | File not found |

### F. Traceability Matrix

| Requirement | Acceptance Criteria | Test Scenario | NFR |
|-------------|---------------------|---------------|-----|
| FR-001 | AC-001-01, AC-001-02, AC-001-03 | TS-001 | NFR-022 |
| FR-004 | AC-004 | TS-001 | NFR-006, NFR-007 |
| FR-005 | AC-005 | TS-001 | NFR-006 |
| FR-006 | AC-006 | TS-001 | NFR-006 |
| FR-007 | AC-007 | TS-001 | NFR-006 |
| FR-008 | AC-008 | TS-001 | NFR-019 |
| FR-009 | AC-009-01, AC-009-02 | TS-001, TS-002 | NFR-001 |
| FR-011 | AC-011-01, AC-011-02 | TS-002 | NFR-010 |
| FR-012 | AC-012-01 | TS-002 | NFR-010 |
| FR-013 | AC-013-01 | TS-002 | NFR-010 |
| FR-020 | AC-020-01, AC-020-02 | TS-002 | NFR-014 |
| FR-026 | AC-026-01, AC-026-02 | TS-001 | NFR-018 |
| FR-028 | AC-028-01, AC-028-02 | TS-001 | NFR-018, NFR-019 |

### G. Glossary

| Term | Definition |
|------|------------|
| **RBAC** | Role-Based Access Control - authorization model where access decisions are based on user roles |
| **Principal** | The user or service requesting access, represented by claims and roles |
| **Resource** | The target of the access request, expressed as a path (e.g., `/reports/2025`) |
| **Action** | The operation being requested (e.g., `read`, `write`, `delete`) |
| **Claim** | A key-value attribute about the principal (e.g., `department: finance`) |
| **Role** | A named collection of permissions assigned to principals |
| **Policy** | A file containing one or more rules defining access permissions |
| **Rule** | A single access statement with effect, roles, resources, and actions |
| **Effect** | The outcome of a rule match: `Allow` or `Deny` |
| **Glob Pattern** | Wildcard matching syntax: `*` (single segment), `?` (single char), `**` (multiple segments) |
| **Precedence** | The order in which conflicting rules are resolved |
| **Specificity** | How precisely a pattern matches a resource (more segments = more specific) |
| **Explain Report** | Detailed output showing why a decision was made |
| **Default Deny** | Security principle where unmatched requests are denied |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01-12 | Spec Orchestrator Team | Initial PRD assembly from specialist agent outputs |
| 1.1 | 2026-01-12 | Spec Formatter Agent | Added NFR-026 CLI Accessibility, Security Threat Model, Privacy Considerations, Precedence Resolution Order, Validation Acceptance Criteria (AC-004 through AC-008), and Glossary (Appendix G) |

---

*Document assembled by Spec Formatter Agent from Domain Detective, Requirements Miner, NFR & Quality Guru, Test Sage, and Metrics Master outputs.*
