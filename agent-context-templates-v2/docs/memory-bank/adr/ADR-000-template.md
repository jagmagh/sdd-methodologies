# Architecture Decision Record Template
# Standard: MADR — Markdown Architectural Decision Records (https://adr.github.io)
# Scope: Persistent — one file per decision, never modified after Accepted
#        Create a new ADR to supersede an old one
# ─────────────────────────────────────────────────────────────────────────────
#
# NAMING CONVENTION:
#   ADR-001-use-repository-pattern.md
#   ADR-002-jwt-for-authentication.md
#   ADR-003-postgresql-as-primary-datastore.md
#
# WHAT TO WRITE AN ADR FOR:
#   - Technology choices (framework, database, auth approach, cloud service)
#   - Structural patterns (repository pattern, event sourcing, CQRS)
#   - Cross-cutting policies (error handling, soft deletes, logging)
#   - Any decision that, if reversed, would require significant rework
#
# RELATIONSHIP TO CONSTITUTION.md:
#   The ADR is the full reasoning — context, options, trade-offs, history.
#   constitution.md distils only the agent-facing rules from each ADR.
#   When this ADR is accepted:
#     1. Add the agent rules to a new Article in constitution.md
#     2. Add this ADR to the INDEX.md ADR table
#   The ADR explains WHY. The constitution says WHAT the agent must do.
#
# NOTE — NO "WHAT THIS MEANS FOR AGENTS" SECTION:
#   In v1 of our templates, ADRs had a dedicated agent-rules section.
#   In v2, agent rules are distilled into constitution.md instead.
#   This keeps agent rules in one place (constitution) and ADRs focused
#   on human-readable decision history.
# ─────────────────────────────────────────────────────────────────────────────

---

# ADR-[NUMBER]: [Short imperative title — e.g. "Use Repository Pattern for Data Access"]

**Date:** YYYY-MM-DD
**Status:** [Proposed | Accepted | Deprecated | Superseded by ADR-XXX]
**Deciders:** [Names or roles of people involved]
**Constitution Article:** [Article number added to constitution.md — fill after acceptance]

---

## Context
<!-- What is the situation that forces this decision?
     Describe the problem, forces at play, and constraints.
     Keep factual — do not include the decision itself here. -->

[Describe the problem you were solving.
What were the competing concerns?
What constraints existed (team skills, existing infrastructure, compliance)?
What would happen if no decision was made?]

---

## Decision
<!-- What was decided? State it directly and clearly. -->

[State the decision in one or two sentences.
Active voice: "We will use..." / "All X must go through Y"]

---

## Options Considered

### Option A: [Name] ✅ Chosen
**Pros:**
- [Advantage]
- [Advantage]

**Cons:**
- [Trade-off]

### Option B: [Name]
**Pros:**
- [Advantage]

**Cons:**
- [Why this was not chosen]

### Option C: [Name] (if applicable)
**Cons:**
- [Why this was not chosen]

---

## Consequences

**Positive:**
- [What this decision enables or improves]
- [What becomes easier]

**Negative / Trade-offs:**
- [What becomes harder or more verbose]
- [What overhead this introduces]

**Neutral:**
- [Changes that are neither good nor bad — just different]

---

## Constitution Impact
<!-- What agent rules were added to constitution.md as a result of this ADR?
     Summarise them here for traceability.
     The full rules live in constitution.md — this is a reference only. -->

Added as **Article [N]** in constitution.md:
- [Summary of rule 1 added]
- [Summary of rule 2 added]

---

## References
- [Link to relevant documentation, RFC, or article]
- [ADR this supersedes, if applicable: Supersedes ADR-XXX]
- [ADR that supersedes this, if applicable: Superseded by ADR-XXX]

---

# ─────────────────────────────────────────────────────────────────────────────
# EXAMPLE — Completed ADR for reference
# ─────────────────────────────────────────────────────────────────────────────

# ADR-001: Use Repository Pattern for All Database Access

**Date:** 2024-01-10
**Status:** Accepted
**Deciders:** Solution Architect, Tech Lead
**Constitution Article:** Article I

## Context
Direct ORM calls were scattered through service and route layers, making
unit testing difficult, coupling business logic to the database, and making
it hard to find all queries affecting a given table during optimisation work.

## Decision
All database access will go through Repository classes in /repositories.
Services call repositories. Routes call services. Nothing else makes
direct ORM or SQL calls.

## Options Considered

### Option A: Repository Pattern ✅ Chosen
**Pros:**
- All DB queries in one place — easy to find, audit, and optimise
- Services unit-testable with mocked repositories
- Switching ORM/database requires changes only in /repositories

**Cons:**
- Slight verbosity overhead for simple CRUD

### Option B: Active Record
**Cons:**
- Business logic and data access entangle over time
- Models become bloated
- Hard to mock for unit tests

### Option C: Direct ORM calls in services
**Cons:**
- No single source of truth for queries
- Cannot mock DB without mocking the ORM globally

## Consequences

**Positive:**
- Consistent, testable, maintainable data access layer
- Clear separation of concerns across all layers

**Negative / Trade-offs:**
- Every new entity requires a repository class — more boilerplate

## Constitution Impact
Added as **Article I** in constitution.md:
- Never write ORM/SQL calls outside /repositories
- Always create a repository class for any new entity needing DB access
- Repository methods named for intent, not implementation

## References
- [Martin Fowler — Repository Pattern](https://martinfowler.com/eaaCatalog/repository.html)
