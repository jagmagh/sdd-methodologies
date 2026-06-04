# Architecture Decision Record Template (Layer 2d)
# Standard: MADR — Markdown Architectural Decision Records
# Reference: https://adr.github.io / https://github.com/adr/madr
# Scope: Persistent — one file per decision, never modified after Accepted
#        (create a new ADR to supersede an old one)
# ─────────────────────────────────────────────────────────────────────────
#
# NAMING CONVENTION:
#   ADR-001-use-repository-pattern.md
#   ADR-002-jwt-for-authentication.md
#   ADR-003-postgresql-as-primary-datastore.md
#
# WHY THIS MATTERS FOR AGENTS:
# ADRs explain WHY decisions were made, not just what they are.
# Without this context, an agent may accidentally undo an intentional
# architectural choice — e.g. switching from soft deletes to hard deletes
# because it seemed simpler, unaware of the audit compliance reason.
#
# WHAT TO WRITE AN ADR FOR:
# - Choice of technology (framework, database, auth approach)
# - Structural patterns (repository pattern, event sourcing, etc.)
# - Cross-cutting policies (error handling, logging, soft deletes)
# - Any decision that, if reversed, would require significant rework
# ─────────────────────────────────────────────────────────────────────────

---

# ADR-[NUMBER]: [Short title — imperative, e.g. "Use Repository Pattern for Data Access"]

**Date:** YYYY-MM-DD
**Status:** [Proposed | Accepted | Deprecated | Superseded by ADR-XXX]
**Deciders:** [Names or roles of people involved in this decision]

---

## Context
<!-- What is the situation that forces us to make a decision?
     Describe the problem, the forces at play, and any constraints.
     Keep this factual — not the decision itself. -->

[Describe the problem you were trying to solve.
What were the competing concerns? What constraints existed?
What would happen if no decision was made?]

---

## Decision
<!-- What decision was made? State it clearly and directly. -->

[State the decision in one or two sentences.
Use active voice: "We will use..." / "All X must go through Y"]

---

## Options Considered
<!-- What alternatives were evaluated? Why were they not chosen? -->

### Option A: [Name] ✅ Chosen
**Pros:**
- [pro]
- [pro]

**Cons:**
- [con]

### Option B: [Name]
**Pros:**
- [pro]

**Cons:**
- [con — why this was rejected]

### Option C: [Name]
**Pros:**
- [pro]

**Cons:**
- [con — why this was rejected]

---

## Consequences
<!-- What becomes easier or harder as a result of this decision?
     Be honest about trade-offs. -->

**Positive:**
- [What this decision enables or improves]

**Negative / Trade-offs:**
- [What becomes harder or more verbose as a result]

**Neutral:**
- [Changes that are neither good nor bad, just different]

---

## What This Means for Agents
<!-- This section is the most important for agentic AI.
     State explicitly what the agent must and must not do
     as a result of this decision. Be concrete and unambiguous. -->

- ALWAYS [do X as a result of this decision]
- NEVER [do Y — the thing this decision explicitly ruled out]
- When [situation], [specific guidance]
- [Any other agent-specific rules derived from this decision]

---

## References
- [Link to relevant documentation, RFC, article, or discussion]
- [ADR that this supersedes, if applicable]

---

# ─────────────────────────────────────────────────────────────────────────
# EXAMPLE — Completed ADR for reference
# ─────────────────────────────────────────────────────────────────────────

# ADR-001: Use Repository Pattern for All Database Access

**Date:** 2024-01-10
**Status:** Accepted
**Deciders:** Solution Architect, Tech Lead

## Context
Direct ORM calls scattered through service and route layers were making
unit testing difficult, creating tight coupling between business logic
and the database, and making it hard to find all queries affecting a
given table during debugging or optimisation.

## Decision
All database access will go through Repository classes located in
/repositories. Services call repositories. Routes call services.
Nothing outside /repositories makes direct ORM or SQL calls.

## Options Considered

### Option A: Repository Pattern ✅ Chosen
**Pros:**
- All DB queries in one place — easy to find, optimise, and audit
- Services can be unit tested with mocked repositories
- Switching ORM or database engine requires changes only in /repositories

**Cons:**
- Slight verbosity overhead for simple CRUD operations

### Option B: Active Record (ORM models call themselves)
**Pros:**
- Less boilerplate for simple cases

**Cons:**
- Business logic and data access become entangled
- Hard to mock for unit tests
- Models become bloated over time

### Option C: Direct ORM calls in services
**Cons:**
- No single source of truth for queries
- Cannot mock DB without mocking the ORM globally

## Consequences

**Positive:**
- Consistent, testable, maintainable data access layer
- Clear separation of concerns across all layers

**Negative / Trade-offs:**
- Every new entity requires a corresponding repository class
- More files to create for simple CRUD

## What This Means for Agents
- NEVER write Prisma/SQLAlchemy/ORM calls in service or route files
- NEVER write raw SQL outside of repository files
- ALWAYS create a repository class for any new entity that needs DB access
- Repository methods should be named for what they do, not how:
  findByEmail() not selectFromUsersWhereEmail()
- Repositories should NOT contain business logic — only data access

## References
- [Martin Fowler — Repository Pattern](https://martinfowler.com/eaaCatalog/repository.html)
