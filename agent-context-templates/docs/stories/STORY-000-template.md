# Story Context Template (Layer 4)
# Standard: Custom enriched Agile story — extends standard Agile format
# Scope: Per story — written fresh for each story, archived after completion
# ─────────────────────────────────────────────────────────────────────────
#
# NAMING CONVENTION:
#   STORY-001-create-customer.md
#   STORY-002-customer-list-view.md
#   STORY-003-password-reset-flow.md
#
# HOW TO USE:
# 1. Fill in every section — blank sections cause agent assumptions
# 2. Be explicit about out-of-scope — prevents agent over-engineering
# 3. The data section is the most important — be precise about types,
#    validation rules and DB changes
# 4. Link this story to the current sprint document
# 5. Provide this file to the agent along with CLAUDE.md and the
#    relevant architecture docs as context before asking it to implement
#
# RULE OF THUMB:
# If you find yourself thinking "the agent should just know this" —
# write it down. It doesn't know. Write it down.
# ─────────────────────────────────────────────────────────────────────────

---

# Story [ID]: [Title]

**Sprint:** [Sprint number/name]
**Priority:** [High | Medium | Low]
**Estimate:** [Story points or t-shirt size]
**Status:** [Ready | In Progress | In Review | Done]
**Dependencies:** [Story IDs this depends on, or "None"]

---

## User Story
```
As a [specific user type — be precise, not just "user"]
I want to [specific action]
So that [specific business outcome / value delivered]
```

---

## Acceptance Criteria
<!-- Use Given/When/Then format. Write one criterion per scenario.
     Cover: happy path, validation failures, edge cases, auth rules.
     These are what the agent should verify before considering the story done. -->

- **Given** [precondition], **when** [action], **then** [expected result]
- **Given** [precondition], **when** [action], **then** [expected result]
- **Given** [precondition], **when** [action], **then** [expected result]

<!-- Validation examples: -->
- **Given** a user submits the form with an invalid email, **when** the API processes the request, **then** it returns HTTP 400 with VALIDATION_ERROR and the specific field that failed
- **Given** an unauthenticated user calls the endpoint, **when** the API receives the request, **then** it returns HTTP 401

---

## Scope

### In Scope
<!-- Be explicit. List everything the agent should build. -->
- [Specific thing to build 1]
- [Specific thing to build 2]
- [Specific thing to build 3]

### Out of Scope
<!-- Be equally explicit. List things the agent might "helpfully" add. -->
- [Thing that seems related but is NOT part of this story]
- [Future feature — do not implement now]
- [Do not modify X — it is being handled in Story #n]

---

## Data

### Inputs (what the user/system provides)

| Field          | Type     | Required | Validation Rules                        |
|----------------|----------|----------|-----------------------------------------|
| [field_name]   | string   | Yes      | Non-empty, max 200 chars                |
| [field_name]   | string   | Yes      | Valid email format, unique in system    |
| [field_name]   | string   | No       | Enum: [value1 \| value2 \| value3]      |
| [field_name]   | uuid     | No       | Must reference existing [entity] record |
| [field_name]   | integer  | Yes      | Min: 0, Max: 1000                       |

### Outputs (what the system returns on success)

| Field          | Type      | Notes                                   |
|----------------|-----------|-----------------------------------------|
| [field_name]   | uuid      | System generated                        |
| [field_name]   | string    | Echoed from input                       |
| [field_name]   | timestamp | Set by system (now())                   |

### Database Changes

**New tables:**
- [Table name] — [description, or "None"]

**Modified tables:**
| Table          | Change                                          |
|----------------|-------------------------------------------------|
| [table_name]   | Add column [col_name] [type] [nullable/not null]|
| [table_name]   | Add index on [column]                           |

**Migrations:**
[Describe what the migration should do in plain English.
The agent will generate the actual migration file — describe intent here.
e.g. "Add a nullable `suspended_at` timestamp column to the customers table.
Add an index on status + suspended_at for the list view query."]

**Seed data:**
[Any reference data that must be inserted, or "None"]

---

## API

### Endpoint
```
[METHOD] /api/v1/[path]
```

### Request Body (for POST/PUT/PATCH)
```json
{
  "field_name": "example_value",
  "field_name": "example_value"
}
```

### Success Response
**HTTP Status:** [201 for create / 200 for read/update]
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
| Scenario                    | HTTP | Error Code         | Message                          |
|-----------------------------|------|--------------------|----------------------------------|
| Missing required field      | 400  | VALIDATION_ERROR   | "Invalid input"                  |
| [Field] fails validation    | 400  | VALIDATION_ERROR   | "[specific message]"             |
| Duplicate [field]           | 409  | CONFLICT           | "[entity] already exists"        |
| [Entity] not found          | 404  | NOT_FOUND          | "[entity] not found"             |
| Not authenticated           | 401  | UNAUTHORIZED       | "Authentication required"        |
| Not authorised              | 403  | FORBIDDEN          | "Insufficient permissions"       |
| Business rule violation     | 422  | UNPROCESSABLE_ENTITY | "[specific message]"           |

---

## UI

### Component
**Name:** [ComponentName]
**Location:** `src/components/[path]/[ComponentName].[tsx|jsx|vue]`
**Parent:** [Where this component sits in the component tree]

### States to Handle
| State    | What to show                                               |
|----------|------------------------------------------------------------|
| Loading  | [Skeleton loader / spinner / disabled form]                |
| Empty    | [Empty state message and CTA if applicable]                |
| Error    | [Error message — use existing ErrorAlert component]        |
| Success  | [What the user sees after successful action]               |

### Design Reference
[Figma link, screenshot path, or written description of expected UI]

### Existing Components to Reuse
<!-- Do not build new UI components if existing ones cover the need -->
- [ComponentName] — [how it should be used here]
- [ComponentName] — [how it should be used here]

---

## Tests

### Unit Tests (service layer)
**File:** `tests/unit/services/[service-name].test.[ts|js|py]`

| Test case                   | Description                                    |
|-----------------------------|------------------------------------------------|
| Happy path                  | [What the test verifies]                       |
| [Validation case]           | [What the test verifies]                       |
| [Edge case]                 | [What the test verifies]                       |
| [Error case]                | [What the test verifies]                       |

### Integration Tests (API layer)
**File:** `tests/integration/[endpoint-name].test.[ts|js|py]`

| Test case                   | Description                                    |
|-----------------------------|------------------------------------------------|
| POST success (201)          | Valid payload creates resource                 |
| POST validation error (400) | Invalid payload returns correct error shape    |
| POST duplicate (409)        | Duplicate unique field returns conflict error  |
| GET unauthorised (401)      | Missing token returns 401                      |

### Regression — Must Not Break
<!-- List existing behaviour that must still work after this change.
     Agent should run these tests before marking the story complete. -->
- [Existing test suite / feature that must still pass]
- [Existing endpoint that must still behave correctly]

---

## Non-Functional Requirements

| Concern     | Requirement                                                  |
|-------------|--------------------------------------------------------------|
| Performance | [e.g. Endpoint must respond within 200ms at P95]             |
| Security    | [e.g. Only the account_owner or admin can access this record] |
| Logging     | [e.g. Log customer_id, action and actor_id on every write]   |
| Audit       | [e.g. Record who made the change and when in audit_log table] |
| Rate limit  | [e.g. Max 10 requests per minute per user on this endpoint]  |

---

## Implementation Notes
<!-- Anything that doesn't fit the above sections.
     Gotchas, hints, context the agent needs to avoid wrong assumptions. -->

- [e.g. The email field must be lowercased before storing — do this in the service, not the repository]
- [e.g. This endpoint is called by the mobile app — do not change the response shape without flagging it]
- [e.g. Use the existing sendWelcomeEmail() method in EmailService — do not create a new one]
- [e.g. The UI design shows a modal — use the existing ConfirmModal component]

---

## Context Files to Load
<!-- Tell the agent which documents to read before starting.
     Reference only what's relevant — don't dump everything. -->

- `CLAUDE.md` — system conventions
- `docs/architecture/data-model.md` — [specific entities relevant to this story]
- `docs/architecture/api-contract.yaml` — API conventions
- `docs/sprints/SPRINT-[n]-[name].md` — current sprint context
- `docs/adr/ADR-[n]-[name].md` — [only if a specific ADR is directly relevant]
