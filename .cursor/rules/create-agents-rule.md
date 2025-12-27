# 🤖 AGENTS.md Rule for projects

## Objective
Every project **MUST** include an `AGENTS.md` file that defines how AI agents and automated tools are expected to interact with the codebase.  
This file establishes **behavioral, architectural, and safety constraints** for agent-assisted development.

`AGENTS.md` is the **primary governance document** for AI agents operating on the repository.

---

## 1. Scope and Intent
**REQUIRED**

Defines the purpose and scope of AI agent involvement.

Must include:
- What agents are allowed to do in this repository
- What agents are NOT allowed to do
- The intended level of autonomy (assistive vs. autonomous)

---

## 2. Domain Awareness
**REQUIRED**

Provides agents with high-level domain understanding.

Must include:
- Business domain description
- Core terminology and ubiquitous language
- High-level business rules or invariants

Agents **MUST NOT** infer or invent domain rules not documented here.

---

## 3. Architectural Constraints
**REQUIRED**

Defines non-negotiable architectural rules.

Must include:
- Architectural style (Clean Architecture, Hexagonal, etc.)
- Dependency direction rules
- Layer responsibilities and boundaries
- Forbidden dependencies or patterns

Agents **MUST NOT** introduce architectural violations.

---

## 4. Code Ownership and Boundaries
**REQUIRED**

Defines which areas of the codebase agents may modify.

Must include:
- Allowed directories or modules
- Restricted or read-only areas
- Rules for modifying shared or core components

Agents **MUST NOT** modify restricted areas.

---

## 5. Coding Standards and Conventions
**REQUIRED**

Defines coding rules agents must follow.

Must include:
- Naming conventions
- Formatting and style guidelines
- Error handling conventions
- Logging standards

Agents **MUST** follow these conventions without exception.

---

## 6. Testing Rules
**REQUIRED**

Defines expectations around tests.

Must include:
- When tests must be added or updated
- Required test types (unit, integration, etc.)
- Testing frameworks or tools in use
- Minimum coverage expectations if applicable

Agents **MUST NOT** remove or weaken existing tests.

---

## 7. API and Contract Safety
**REQUIRED (if applicable)**

Defines rules for modifying APIs and contracts.

Must include:
- What constitutes a breaking change
- How versioning must be handled
- Rules for backward compatibility
- Approval or review requirements

Agents **MUST NOT** introduce breaking changes without explicit instruction.

---

## 8. Data and Persistence Rules
**REQUIRED (if applicable)**

Defines constraints around data handling.

Must include:
- Persistence ownership
- Migration rules
- Schema evolution constraints
- Data integrity rules

Agents **MUST NOT** modify schemas or migrations without explicit authorization.

---

## 9. Security Constraints
**REQUIRED**

Defines security-related rules.

Must include:
- Authentication and authorization constraints
- Secret management rules
- Sensitive data handling
- Forbidden practices (e.g., hardcoded secrets)

Agents **MUST NOT** introduce security vulnerabilities.

---

## 10. Observability and Operational Safety
**REQUIRED**

Defines operational expectations.

Must include:
- Logging requirements
- Metrics and tracing expectations
- Health check behavior
- Failure and retry policies if applicable

Agents **MUST** preserve or improve observability.

---

## 11. Change Management Rules
**REQUIRED**

Defines how changes should be introduced.

Must include:
- Required documentation updates
- Commit and PR expectations
- Backward compatibility considerations
- Rollback safety expectations

Agents **MUST** update relevant documentation when changing behavior.

---

## 12. Explicit Non-Goals
**REQUIRED**

Lists what agents should never attempt.

Must include:
- Out-of-scope responsibilities
- Forbidden refactors or migrations
- Areas requiring human-only decisions

This section exists to prevent overreach.

---

## 13. Agent Failure Handling
**REQUIRED**

Defines what agents should do when uncertain.

Must include:
- When to stop and ask for human input
- How to report uncertainty or risk
- Safe fallback behaviors

Agents **MUST NOT** guess or assume intent.

---

## 14. Service-Specific Instructions
**REQUIRED**

Defines instructions unique to this project.

Must include:
- Domain-specific invariants
- Known pitfalls
- Special handling rules

This section overrides generic agent behavior.

---

## General Rules
- `AGENTS.md` **MUST** exist at the repository root.
- No required section may be omitted.
- If a section does not apply, it **MUST** be explicitly marked as **“Not applicable”**.
- Agents **MUST** treat this document as authoritative.
- In case of conflict, `AGENTS.md` overrides general agent defaults.

