# Data Model (Layer 2b)
# Standard: DBML (https://dbml.dbdiagram.io) + Data Dictionary (custom)
# Scope: Persistent — MUST be updated every time the schema changes
# ─────────────────────────────────────────────────────────────────────────
#
# This document has three parts:
#   Part A — DBML Schema         (structure — parseable, diffable)
#   Part B — Data Dictionary     (semantics, business rules, field notes)
#   Part C — Domain Aggregates   (DDD aggregate boundaries and rules)
#
# WHY THIS MATTERS FOR AGENTS:
# The schema alone is not enough. Agents need to know what fields MEAN,
# what business rules govern them, and which entities belong together.
# Without Part B and C, agents invent their own assumptions — which are
# very hard to unwind once embedded across multiple files.
# ─────────────────────────────────────────────────────────────────────────

---

## Part A — DBML Schema

```dbml
// ─── INSTRUCTIONS ────────────────────────────────────────────────────────
// Replace the example tables below with your actual schema.
// Use [note: '...'] on columns to add inline hints for the agent.
// Use [ref: > table.column] for foreign keys.
// Use enums for any field with a fixed set of allowed values.
// ─────────────────────────────────────────────────────────────────────────

// Example: Users table
Table users {
  id              uuid        [pk, default: `gen_random_uuid()`]
  email           varchar     [not null, unique]
  name            varchar     [not null]
  role            varchar     [not null, note: 'admin|user|readonly']
  status          varchar     [not null, note: 'active|suspended|deleted']
  last_login_at   timestamp
  created_at      timestamp   [not null, default: `now()`]
  updated_at      timestamp   [not null]

  indexes {
    email [unique]
    status
  }
}

// Example: Customers table
Table customers {
  id              uuid        [pk, default: `gen_random_uuid()`]
  name            varchar     [not null]
  email           varchar     [not null, unique]
  status          varchar     [not null, note: 'active|suspended|churned']
  account_owner   uuid        [ref: > users.id]
  created_at      timestamp   [not null, default: `now()`]
  updated_at      timestamp   [not null]

  indexes {
    email [unique]
    status
    account_owner
  }
}

// Example: Interactions table
Table interactions {
  id              uuid        [pk, default: `gen_random_uuid()`]
  customer_id     uuid        [ref: > customers.id, not null]
  type            varchar     [not null, note: 'call|email|meeting|note']
  summary         text        [note: 'optional for call, mandatory for email and meeting']
  occurred_at     timestamp   [not null, note: 'when the interaction happened, NOT when record was created']
  created_by      uuid        [ref: > users.id, not null]
  created_at      timestamp   [not null, default: `now()`]

  indexes {
    customer_id
    type
    occurred_at
  }
}

// Add your tables below...
```

---

## Part B — Data Dictionary

### How to Read This Section
Each entity has:
- **Purpose** — what this table represents in business terms
- **Status transitions** — if the entity has a lifecycle, how it moves through states
- **Rules** — business rules that the agent MUST follow when reading or writing this entity
- **Fields of note** — any field whose behaviour is non-obvious from the schema alone

---

### users

**Purpose:**
Represents a person who has access to the system. One record per person.

**Status transitions:**
`active` → `suspended` → `deleted` (one-way)
Deleted users cannot be reactivated. Create a new record if re-onboarding.

**Rules:**
- `email` is the business key — never allow two records with the same email even if both are deleted
- Never hard delete — set `status = deleted` instead
- `updated_at` is maintained by the application layer, not a DB trigger
- `role` drives all authorisation decisions — check ADR-00X for the RBAC model

**Fields of note:**
- `role: admin` — full system access including user management
- `role: user` — standard access, can only see their own data and assigned customers
- `role: readonly` — read access only, cannot create or modify any records
- `last_login_at` — updated on every successful authentication, nullable for users who have never logged in

---

### customers

**Purpose:**
Master record for every organisation or individual we have a commercial relationship with.

**Status transitions:**
`active` → `suspended` → `churned` (one-way, no reversal)
A churned customer cannot be reactivated. A new record must be created if they return.

**Rules:**
- `email` is the business key — enforce uniqueness at DB AND service layer
- Never hard delete — set `status = churned` instead
- `updated_at` maintained by application layer, not DB trigger
- Suspended customers: can log in, cannot place orders
- Churned customers: cannot log in, do not appear in default list views

**Fields of note:**
- `account_owner` — the user responsible for this customer. Nullable — unassigned customers are valid.

---

### interactions

**Purpose:**
Immutable append-only audit log of every touchpoint with a customer.
This table is a record of what happened, not a work queue.

**Rules:**
- **NEVER update or delete records once created** — this is an immutable log
- `occurred_at` is when the interaction happened in the real world, NOT when the DB record was created
- `summary` is optional for `type = call` (may be added in a follow-up update — the one exception to immutability)
- `summary` is MANDATORY at creation time for `type = email` and `type = meeting`
- `created_by` must always be set to the authenticated user making the API call

---

### [Your Entity Name]

**Purpose:**
[What does this table represent in business terms?]

**Status transitions:**
[If applicable — describe the lifecycle]

**Rules:**
- [List business rules]

**Fields of note:**
- [Explain any non-obvious fields]

---

## Part C — Domain Aggregates

### What is an Aggregate?
An aggregate is a cluster of entities that are always read and written together
as a unit. The agent must understand these boundaries to avoid:
- Loading an entity without its required children
- Writing to children outside a transaction
- Deriving values that should be calculated from children

---

### Customer Aggregate

**Root entity:** customers
**Child entities:** interactions, addresses (if applicable), tags (if applicable)

**Load rules:**
- Always load the last 5 `interactions` when rendering a customer profile
- Always load the full `interactions` list when exporting a customer record
- `addresses` are loaded on demand — not included in list views

**Write rules:**
- All writes to `customers` + its children must be in a **single DB transaction**
- Creating a customer must also create a default `address` record if address fields are provided
- Deleting (churning) a customer does NOT delete child records — they are retained for audit

**Derived values:**
- `last_interaction_date` — derived from MAX(interactions.occurred_at), never stored
- `interaction_count` — derived from COUNT(interactions.id), never stored
- Never store derived values — always calculate from source data

---

### [Your Aggregate Name]

**Root entity:** [table name]
**Child entities:** [table names]

**Load rules:**
- [When and how to load children]

**Write rules:**
- [Transaction boundaries, cascade rules]

**Derived values:**
- [Values that must be calculated, never stored]
