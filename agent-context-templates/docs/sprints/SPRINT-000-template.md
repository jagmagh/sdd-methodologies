# Sprint Context Template (Layer 3)
# Standard: Custom — no formal external standard exists for this layer
# Scope: Per sprint — write fresh at sprint planning, archive at sprint end
# ─────────────────────────────────────────────────────────────────────────
#
# NAMING CONVENTION:
#   SPRINT-001-2024-Q1-W1.md
#   SPRINT-002-2024-Q1-W3.md
#
# WHY THIS MATTERS FOR AGENTS:
# Without sprint context, an agent implementing Story #5 has no idea
# that Story #2 (being built in parallel) is introducing a new shared
# component it should use. This leads to duplication and inconsistency
# within the same sprint. This document is the glue between stories.
#
# KEEP IT SHORT — this is a briefing note, not a specification.
# The detail lives in the individual story documents.
# ─────────────────────────────────────────────────────────────────────────

---

# Sprint [NUMBER] — [Date Range e.g. 2024-01-15 to 2024-01-26]

## Sprint Goal
[One sentence — what is the team delivering by end of sprint?
Be specific enough that the agent understands the overall direction.
e.g. "Complete the customer management module so sales reps can
create, view, and manage customer records end to end."]

---

## Features In Scope

| Feature | Stories | Description |
|---------|---------|-------------|
| [Feature Name] | #[n], #[n] | [One line description] |
| [Feature Name] | #[n], #[n] | [One line description] |

---

## Shared Patterns Being Introduced This Sprint
<!-- Any new component, utility, pattern or convention being established
     THIS sprint that all stories should follow. This is critical — if
     Story #2 introduces a new PaginatedResponse wrapper, Story #5 should
     use it too, not invent its own. -->

- **[Pattern/Component Name]** (introduced in Story #[n])
  [Description of what it is and how other stories should use it]
  e.g. "PaginatedResponse<T> wrapper class in utils/pagination.ts —
  all list endpoints this sprint must use this for their response shape"

- **[Pattern/Component Name]** (introduced in Story #[n])
  [Description]

---

## Story Dependency Map
<!-- Which stories must be completed before others can start?
     The agent needs this to know if a dependency is available yet. -->

```
Story #[n]  ──depends on──▶  Story #[n]   (must be done first)
Story #[n]  ──depends on──▶  Story #[n]

Story #[n]  }
Story #[n]  }  independent — can run in parallel
Story #[n]  }
```

---

## What Must Not Break This Sprint
<!-- Existing functionality that is being tested or used concurrently
     and must remain working. Agent should run regression tests for these
     before marking any story complete. -->

- [e.g. Authentication flow — being tested by QA team concurrently]
- [e.g. Customer list endpoint — consumed by mobile app team]
- [e.g. Data export feature — scheduled job runs nightly]

---

## Known Constraints This Sprint
<!-- Anything unusual the agent should factor in.
     Infrastructure freezes, missing dependencies, reduced team, etc. -->

- [e.g. No deployments to production Friday 26th — change freeze]
- [e.g. SendGrid integration not available until mid-sprint — stub it]
- [e.g. DB migration window only available Tuesday and Thursday]
- [None — leave blank if no constraints]

---

## Definition of Done (This Sprint)
<!-- What must be true for any story to be considered complete? -->

- [ ] Code implemented and follows conventions in CLAUDE.md
- [ ] Unit tests written and passing
- [ ] Integration test covering the happy path
- [ ] No new lint errors introduced
- [ ] API contract updated in docs/architecture/api-contract.yaml if new endpoint
- [ ] Data model updated in docs/architecture/data-model.md if schema changed
- [ ] PR description explains what was built and why
