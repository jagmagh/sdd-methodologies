# Story Input Template — Part 1: Functional Spec
# ─────────────────────────────────────────────────────────────────────────────
# PURPOSE:
#   This is the functional half of the story context.
#   It covers WHAT users need and WHY — no implementation detail.
#   This file feeds directly into SDD tool specification commands:
#     Spec-Kit: input to /speckit.specify
#     Kiro:     input to requirements phase
#     BMAD:     input to PM agent
#
# COMPANION FILE:
#   STORY-[n]-context.md covers the technical half (data, API, NFRs).
#   That file feeds into SDD tool planning commands:
#     Spec-Kit: context loaded before /speckit.plan
#     Kiro:     input to design phase
#
# NAMING CONVENTION:
#   STORY-001-create-customer-input.md
#   STORY-002-customer-list-view-input.md
#
# RULE OF THUMB:
#   If it describes what a user can DO → it belongs here.
#   If it describes how data is structured or how the API works → STORY-[n]-context.md
# ─────────────────────────────────────────────────────────────────────────────

---

# Story [ID]: [Title]

**Sprint:** [Sprint number/name — links to session-context/sprints/SPRINT-[n].md]
**Priority:** [High | Medium | Low]
**Estimate:** [Story points or t-shirt size]
**Status:** [Ready | In Progress | In Review | Done]
**Dependencies:** [Story IDs this depends on, or "None"]

---

## User Story
```
As a [specific user type — be precise, not just "user"]
I want to [specific action or capability]
So that [specific business outcome or value delivered]
```

---

## Acceptance Criteria
<!-- Use Given/When/Then. One criterion per scenario.
     Cover: happy path, validation failures, permission checks, edge cases.
     These are what the SDD tool uses to generate test scenarios.
     Write enough that "done" is unambiguous. -->

### Happy Path
- **Given** [precondition], **when** [action], **then** [expected result]
- **Given** [precondition], **when** [action], **then** [expected result]

### Validation
- **Given** a user submits with an invalid [field], **when** the system processes it,
  **then** it returns an error identifying the specific field and reason

### Permissions
- **Given** an unauthenticated user, **when** they attempt this action,
  **then** they receive a 401 response
- **Given** a user without [required role/permission], **when** they attempt this action,
  **then** they receive a 403 response

### Edge Cases
- **Given** [edge condition], **when** [action], **then** [expected result]

---

## Scope

### In Scope
<!-- Be explicit. Every item the SDD tool should implement. -->
- [Specific capability 1]
- [Specific capability 2]
- [Specific capability 3]

### Out of Scope
<!-- Equally explicit. Prevents agents from "helpfully" over-building.
     Include things that seem related but are NOT part of this story. -->
- [Related thing that is NOT included — e.g. "bulk import — separate story"]
- [Future feature — do not implement now]
- [Do not modify X — it is handled in Story #n]
- [Do not change Y — it is out of sprint scope]

---

## Regression Concerns
<!-- What existing functionality must still work after this story ships?
     These become the regression test cases. -->

- [Existing feature or endpoint that must not break]
- [Existing behaviour that this story touches but must preserve]
