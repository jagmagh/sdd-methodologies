# Story Context Template — Part 2: Technical Constraints
# ─────────────────────────────────────────────────────────────────────────────
# PURPOSE:
#   This is the technical half of the story context.
#   It covers HOW the feature interacts with data and the API — not WHY.
#   This file is loaded as context before SDD tool planning commands:
#     Spec-Kit: loaded before /speckit.plan to constrain data-model.md
#               and contracts/ generation
#     Kiro:     input to design phase
#     BMAD:     input to Architect agent
#
# COMPANION FILE:
#   STORY-[n]-input.md covers the functional spec (what/why).
#   That file feeds into SDD tool specification commands.
#
# NAMING CONVENTION:
#   STORY-001-create-customer-context.md
#   STORY-002-customer-list-view-context.md
#
# WHY THIS SEPARATION EXISTS:
#   SDD tools separate functional spec (spec.md) from technical plan (plan.md).
#   Mixing them confuses the agent about which level to operate at.
#   Spec-first means the functional spec is written and validated before
#   technical decisions are introduced. This file is the technical input
#   to the planning phase — it constrains the plan rather than replacing it.
#
# RULE OF THUMB:
#   If it describes what a user can DO → STORY-[n]-input.md
#   If it describes data structures, API shapes, or system behaviour → here
# ─────────────────────────────────────────────────────────────────────────────

---

# Story [ID]: [Title] — Technical Context

**Companion:** STORY-[ID]-input.md
**Sprint:** [Sprint number/name]

---

## Data

### Inputs (what the user/system provides)

| Field        | Type    | Required | Validation Rules                         |
|--------------|---------|----------|------------------------------------------|
| [field_name] | string  | Yes      | Non-empty, max 200 chars                 |
| [field_name] | string  | Yes      | Valid email format, unique in system     |
| [field_name] | string  | No       | Enum: [value1 \| value2 \| value3]       |
| [field_name] | uuid    | No       | Must reference existing [entity] id      |
| [field_name] | integer | Yes      | Min: 0, Max: 1000                        |

### Outputs (what the system returns on success)

| Field        | Type      | Notes                                    |
|--------------|-----------|------------------------------------------|
| [field_name] | uuid      | System generated                         |
| [field_name] | string    | Echoed from input                        |
| [field_name] | timestamp | Set by system (now())                    |

### Database Changes
<!-- Describe intent — the SDD tool generates the actual migration.
     Be explicit about what changes so the generated data-model.md
     for this feature is derived from our system data-model.md correctly. -->

**New tables:** [Table name and purpose, or "None"]

**Modified tables:**
| Table        | Change                                            |
|--------------|---------------------------------------------------|
| [table_name] | Add column [col_name] [type] [nullable/not null]  |
| [table_name] | Add index on [column] for [reason]                |

**Migration intent:**
[Plain English description of what the migration should do.
e.g. "Add a nullable suspended_at timestamp to the customers table.
Add a composite index on status + suspended_at for the list view query."]

**Seed data:** [Any reference data that must be inserted, or "None"]

---

## API

### Endpoint
```
[METHOD] /api/v1/[path]
```

### Request Body (POST / PUT / PATCH only)
```json
{
  "field_name": "example_value",
  "field_name": "example_value"
}
```

### Success Response
**HTTP Status:** [201 for create / 200 for read/update / 204 for delete]
```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "field_name": "example_value",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

### Error Cases
| Scenario                  | HTTP | Error Code           | Notes                      |
|---------------------------|------|----------------------|----------------------------|
| Missing required field    | 400  | VALIDATION_ERROR     |                            |
| [Field] fails validation  | 400  | VALIDATION_ERROR     | Return field in details    |
| Duplicate [field]         | 409  | CONFLICT             |                            |
| [Entity] not found        | 404  | NOT_FOUND            |                            |
| Not authenticated         | 401  | UNAUTHORIZED         |                            |
| Not authorised            | 403  | FORBIDDEN            |                            |
| Business rule violation   | 422  | UNPROCESSABLE_ENTITY | [Describe the rule]        |

---

## UI

### Component
**Name:** [ComponentName]
**Location:** `src/components/[path]/[ComponentName].[tsx|jsx|vue]`
**Parent component:** [Where this sits in the component tree]

### States to Handle
| State   | What to show                                                |
|---------|-------------------------------------------------------------|
| Loading | [Skeleton / spinner / disabled form buttons]                |
| Empty   | [Empty state message — what does it say? Is there a CTA?]  |
| Error   | [Error message — use existing ErrorAlert component]         |
| Success | [What the user sees after a successful action]              |

### Design Reference
[Figma link, screenshot, or plain description of the expected UI]

### Existing Components to Reuse
<!-- Do not build new UI components if existing ones already cover it. -->
- [ComponentName] in [path] — [how it should be used here]

---

## Non-Functional Requirements

| Concern     | Requirement                                                   |
|-------------|---------------------------------------------------------------|
| Performance | [e.g. Endpoint must respond within 200ms at P95]              |
| Security    | [e.g. Only the account_owner or admin role can access]        |
| Logging     | [e.g. Log entity_id, action, and actor_id on every write]     |
| Audit       | [e.g. Record actor and timestamp in audit_log table]          |
| Rate limit  | [e.g. Max 20 requests per minute per user on this endpoint]   |
| Caching     | [e.g. Cache response for 60 seconds / Do not cache]           |

---

## Implementation Notes
<!-- Anything the agent needs to avoid wrong assumptions.
     Gotchas, hints, existing patterns to follow or avoid. -->

- [e.g. Email must be lowercased before storing — do this in the service layer]
- [e.g. This endpoint is called by the mobile app team — do not change response shape]
- [e.g. Use the existing sendWelcomeEmail() method in EmailService — do not create a new one]
- [e.g. The UI design shows a confirmation modal — use the existing ConfirmModal component]
- [e.g. The account_owner field should default to the currently authenticated user if not provided]

---

## Memory Bank Files to Load
<!-- Explicit list — agents should load exactly these, no more, no less. -->

- `/CLAUDE.md`
- `docs/memory-bank/INDEX.md`
- `docs/memory-bank/constitution.md`
- `docs/memory-bank/data-model.md` — focus on [specific entities]
- `docs/memory-bank/api-contract.yaml`
- `docs/session-context/sprints/SPRINT-[n].md`
- `docs/memory-bank/adr/ADR-[n].md` — [only if directly relevant]
