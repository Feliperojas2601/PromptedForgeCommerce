# 📘 README Rule for Projects

## Objective
Every project **MUST** include a `README.md` file that clearly documents its purpose, boundaries, contracts, and operational details.  
The README is the **primary source of truth** for understanding the project.

---

## 1. project Name
**REQUIRED**

Defines the official name of the project within the ecosystem.

Must include:
- Human-readable name
- Technical identifier (if applicable)

---

## 2. General Description
**REQUIRED**

Briefly describes what the project does and why it exists.

Must answer:
- What problem does it solve?
- What is its primary responsibility?
- What responsibilities are explicitly out of scope?

---

## 3. Domain Context
**REQUIRED**

Defines the bounded context to which the project belongs.

Must include:
- Domain or subdomain
- Explicit responsibility boundaries
- Relationship with other projects

---

## 4. Role within the Architecture
**REQUIRED**

Positions the project within the overall system architecture.

Must include:
- project type (Backend examples: domain, orchestrator, core, support, etc. Or frontend)
- Upstream dependencies
- Downstream dependencies

---

## 5. Architecture and Design Principles
**REQUIRED**

Documents key structural and architectural decisions.

Must include:
- Architectural style (Clean Architecture, Hexagonal, etc.)
- Relevant patterns (DDD, State Machine, Saga, etc.)
- Applied principles (SRP, Dependency Inversion, etc.)

---

## 6. Use Cases / Capabilities
**REQUIRED**

Describes the project’s business capabilities.

Must include:
- List of use cases or capabilities
- Brief description of each
- Expected outcome of each use case

---

## 7. API / Endpoints
**REQUIRED (if exposing an API)**

Documents the external contract of the project.

Must include:
- HTTP method and path
- Functional description of each endpoint
- Reference to OpenAPI / Swagger if available

If the service does not expose an HTTP API, explicitly state: **“Not applicable”**.

---

## 8. Contracts and Events
**REQUIRED (if integration applies)**

Defines integration contracts with other services.

Must include:
- Events published
- Events consumed
- Message versioning considerations

If no events or messaging are used, explicitly state: **“Not applicable”**.

---

## 9. Data Model
**OPTIONAL**

Describes the conceptual data model.

Must include:
- Core entities
- Relevant identifiers
- Persisted state and its purpose

Internal implementation details must not be exposed.

---

## 10. Configuration
**REQUIRED**

Lists the configuration required to run the project.

Must include:
- Required environment variables
- Optional environment variables
- Default values if applicable

---

## 11. Local Execution
**REQUIRED**

Explains how to run the project locally.

Must include:
- Main execution commands
- Required external dependencies
- Docker or similar tooling if applicable

---

## 12. Testing
**REQUIRED**

Describes the project testing strategy.

Must include:
- Existing test types (unit, integration, etc.)
- What is validated at each level
- How to execute the tests

---

## 13. Observability
**REQUIRED**

Defines how the project is monitored and operated.

Must include:
- Health checks
- Relevant logs
- Metrics and traces if available

---

## 14. Design Decisions
**REQUIRED**

Documents important architectural decisions.

Must include:
- Non-trivial decisions
- Discarded alternatives
- Rationale behind decisions

---

## 15. Versioning and Compatibility
**REQUIRED**

Explains how the project evolves over time.

Must include:
- Versioning strategy
- Handling of breaking changes
- Backward compatibility guarantees

---

## 16. Security
**REQUIRED (if applicable)**

Describes security considerations.

Must include:
- Authentication and authorization
- Secret management
- Relevant security constraints

If not applicable, explicitly state: **“Not applicable”**.

---

## General Rule
- No required section may be omitted.
- If a section does not apply, it **MUST** be explicitly marked as **“Not applicable”**.
- The README **MUST** be kept up to date with every relevant change to the project.
