# Sprint Context Template
# Standard: Custom — no formal external standard
# Scope: Session context — write at sprint planning, archive at sprint end
# ─────────────────────────────────────────────────────────────────────────────
#
# NAMING CONVENTION:
#   SPRINT-001-2024-Q1-W1.md
#   SPRINT-002-2024-Q1-W3.md
#
# WHERE THIS FITS:
#   This is SESSION CONTEXT — temporary, cross-feature context for this sprint.
#   It is distinct from the memory bank (permanent) and specs (feature-specific).
#   It answers one question: "What else is happening in parallel right now
#   that this feature's agent needs to know about?"
#
# SDD TOOL NOTE:
#   No SDD tool (Spec-Kit, Kiro, BMAD) has an equivalent for this document.
#   They are all feature-centric. The sprint brief is our unique layer that
#   prevents intra-sprint inconsistency — agents implementing story #5 need
#   to know that story #2 is introducing a shared component they should use.
#
# KEEP IT SHORT — this is a briefing note, not a specification.
# Detail lives in individual story documents. Keep this under one page.
# ─────────────────────────────────────────────────────────────────────────────

---

# Sprint [NUMBER] — [Date Range e.g. 2024-01-15 to 2024-01-26]

## Sprint Goal
[One sentence — what does the team deliver by end of sprint?
Be specific enough that an agent understands the overall direction.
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
<!-- CRITICAL: Any new component, utility, or pattern being established
     THIS sprint that all stories should follow. If story #2 introduces
     a PaginatedResponse wrapper, story #5 should use it — not invent its own.
     Leave blank if no new shared patterns are being introduced. -->

- **[Pattern/Component Name]** — introduced in Story #[n]
  [What it is and how other stories in this sprint should use it]
  e.g. "PaginatedResponse<T> wrapper in utils/pagination.ts —
  all new list endpoints this sprint must use this for their response shape"

---

## Story Dependency Map
<!-- Which stories must be completed before others can start?
     The agent needs this to know if a dependency is available yet.
     Leave blank if all stories are independent. -->

```
Story #[n]  ──depends on──▶  Story #[n]   (must be done first)
Story #[n]  ──depends on──▶  Story #[n]

Story #[n]  }
Story #[n]  }  independent — can run in parallel
Story #[n]  }
```

---

## What Must Not Break This Sprint
<!-- Existing functionality being tested or used concurrently.
     Agent should treat these as regression concerns for every story. -->

- [e.g. Authentication flow — QA team is running regression tests concurrently]
- [e.g. Customer list endpoint — consumed by mobile app team]
- [e.g. Data export — scheduled job runs nightly, must not be disrupted]

---

## Known Constraints This Sprint
<!-- Anything unusual the agent should factor into implementation decisions. -->

- [e.g. No production deployments Friday 26th — change freeze]
- [e.g. SendGrid integration not available until mid-sprint — stub it for now]
- [e.g. DB migration window is Tuesday and Thursday only]
- [None] ← leave this if no constraints

---

## Definition of Done (This Sprint)
<!-- What must be true for any story to be marked complete?
     Can vary sprint to sprint — e.g. stricter before a release. -->

- [ ] Code implemented following CLAUDE.md conventions
- [ ] Unit tests written and passing for all new service layer code
- [ ] Integration test covering the happy path endpoint
- [ ] No new lint errors introduced
- [ ] api-contract.yaml updated if new endpoints added
- [ ] data-model.md updated if schema changed
- [ ] Memory bank update-protocol.md checklist completed
- [ ] PR reviewed and approved
