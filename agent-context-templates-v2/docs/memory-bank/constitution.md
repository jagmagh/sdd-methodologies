# Constitution — Architectural Principles
# ─────────────────────────────────────────────────────────────────────────────
# PURPOSE:
#   The immutable architectural rules that govern every implementation decision.
#   These principles do not change feature to feature. They are the DNA of
#   the system's architecture.
#
# SOURCE:
#   This document is distilled from the project's ADRs.
#   Each rule references the ADR that established it.
#   When an ADR is written, its agent-facing rules are added here.
#   When this document is updated, the ADR index in INDEX.md is also updated.
#
# SDD TOOL MAPPING:
#   Spec-Kit → copy/symlink to .specify/memory/constitution.md
#   Kiro     → content informs .kiro/steering/ files
#   BMAD     → feeds BMAD project constitution
#
# SCOPE: Persistent — only changes when a new ADR is accepted
# ─────────────────────────────────────────────────────────────────────────────

## How to Read This Document

Each article is a non-negotiable rule. The source ADR is referenced for context.
Agents must comply with all articles. If a task cannot be completed without
violating an article, flag it to the human rather than proceeding.

---

## Article I — Data Access Pattern
*Source: ADR-001*

All database access goes through Repository classes in /repositories.
Services call repositories. Routes call services. Nothing else touches
the database directly.

**Agent rules:**
- NEVER write ORM calls or raw SQL in service or route files
- ALWAYS create a repository class for any new entity needing DB access
- Repository methods are named for intent: `findByEmail()` not `selectWhereEmail()`
- Repositories contain data access logic only — no business rules

---

## Article II — Error Handling
*Source: ADR-00X — update when ADR is written*

All application errors extend the BaseError class in utils/errors.[ts|py].
All API error responses follow the standard shape defined in the API contract.

**Agent rules:**
- NEVER throw raw Error objects from service or route code
- ALWAYS use the existing error classes or create a new subclass of BaseError
- API error responses MUST match: `{ error: { code, message, details? } }`
- HTTP status codes follow the standard table in api-contract.yaml

---

## Article III — Soft Delete Policy
*Source: ADR-00X — update when ADR is written*

Records are never hard deleted. Deletion is expressed as a status change
or a `deleted_at` timestamp, depending on the entity.

**Agent rules:**
- NEVER use DELETE SQL or ORM .delete() calls unless explicitly instructed
- ALWAYS check data-model.md to understand how deletion is modelled per entity
- Soft-deleted records MUST NOT appear in default list endpoint responses
- Filtering soft-deleted records is the responsibility of the repository layer

---

## Article IV — External Service Isolation
*Source: ADR-00X — update when ADR is written*

All calls to external services (email, SMS, payment, identity providers)
go through a dedicated service class. Route and service layer code never
calls external APIs directly.

**Agent rules:**
- NEVER call an external API (HTTP client, SDK) directly from routes or services
- ALWAYS route external calls through a dedicated wrapper service
  (e.g. EmailService, SmsService, PaymentService)
- External service classes live in /services/external/
- If an external service wrapper does not exist, create it before using it

---

## Article V — Stateless API
*Source: ADR-00X — update when ADR is written*

The API server is stateless. No session or user state is stored in server memory.
All state lives in the database or distributed cache.

**Agent rules:**
- NEVER use in-memory variables to store user or session state between requests
- ALWAYS use JWT claims for request-scoped user context
- ALWAYS use the cache service (not in-memory objects) for shared ephemeral state

---

## Article VI — Migration Safety
*Source: ADR-00X — update when ADR is written*

Database migrations are append-only. Existing migration files are never modified.
All schema changes are expressed as new migration files.

**Agent rules:**
- NEVER edit existing migration files
- ALWAYS generate a new migration file for any schema change
- Migrations must be idempotent where possible
- Destructive migrations (DROP, column removal) require explicit human approval
  before execution — flag them rather than running them automatically

---

## Article VII — Test Coverage
*Source: ADR-00X — update when ADR is written*

All service layer code has unit test coverage. All API endpoints have
integration test coverage. Tests are written before or alongside implementation,
never after.

**Agent rules:**
- ALWAYS write unit tests for new service layer methods
- ALWAYS write integration tests for new API endpoints
- Tests live in /tests/ mirroring the src/ structure
- A feature is not complete until tests pass

---

## [Add Articles as ADRs are written]
# Copy the structure above for each new architectural principle.
# Reference the ADR number and summarise the agent-facing rules.
# Keep each article focused on a single concern.

---

## Quality Gates
# These are checked by SDD tools (Spec-Kit checklist, Kiro Hooks) and
# by the agent before marking any task complete.

- [ ] No new ORM/SQL calls outside /repositories
- [ ] No hard deletes unless explicitly approved
- [ ] No raw Error throws — all errors extend BaseError
- [ ] No external API calls outside dedicated service classes
- [ ] Unit tests written for all new service methods
- [ ] Integration tests written for all new endpoints
- [ ] No new packages added without flagging to human first
- [ ] docs/memory-bank/update-protocol.md completed for feature
