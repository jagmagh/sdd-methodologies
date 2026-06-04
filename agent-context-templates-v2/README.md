# Agent Context Framework v2

A layered context template system for providing agentic AI with the
structured, persistent system knowledge it needs to build coherently
and reliably — across tasks, features, and sprints.

Designed to complement SDD tools (Spec-Kit, Kiro, BMAD) rather than
replace them. See DESIGN-DECISIONS.md for the full reasoning.

---

## Structure

```
agent-context-templates-v2/
│
├── CLAUDE.md                              Operational context (always read)
├── DESIGN-DECISIONS.md                    Why this framework exists and how it was designed
│
└── docs/
    ├── memory-bank/                       Persistent system truth — the "Memory Bank"
    │   ├── INDEX.md                       What to load and when
    │   ├── constitution.md                Architectural principles (feeds SDD constitutions)
    │   ├── update-protocol.md             Post-feature maintenance loop
    │   ├── system-architecture.md         C4 Model — system and container diagrams
    │   ├── data-model.md                  DBML schema + data dictionary + aggregates
    │   ├── api-contract.yaml              OpenAPI 3.0 — system-level API contract
    │   └── adr/
    │       └── ADR-000-template.md        MADR — one file per architectural decision
    │
    ├── session-context/                   Temporary context — changes each sprint
    │   └── sprints/
    │       └── SPRINT-000-template.md     Sprint goal, dependencies, shared patterns
    │
    └── specs/                             Feature spec inputs — feeds SDD tools
        └── stories/
            ├── STORY-000-input-template.md     Functional spec (what/why) → SDD specify
            └── STORY-000-context-template.md   Technical constraints (data/API) → SDD plan
```

---

## The Three Categories of Context

| Category | Files | Changes When | Loaded When |
|----------|-------|-------------|-------------|
| **Memory Bank** | CLAUDE.md + docs/memory-bank/ | System changes | Every session |
| **Session Context** | docs/session-context/ | Every sprint | Every feature task |
| **Specs** | docs/specs/ | Every story | Current feature only |

---

## How to Set Up a New Project

**1. Copy this folder to your project root**

**2. Fill in CLAUDE.md**
Add your tech stack, folder structure, and coding conventions.

**3. Fill in docs/memory-bank/constitution.md**
Distil your architectural principles. Add articles as ADRs are written.

**4. Fill in docs/memory-bank/system-architecture.md**
Document your system context (C4 Level 1) and containers (C4 Level 2).

**5. Fill in docs/memory-bank/data-model.md**
Add all three parts: DBML schema, data dictionary, domain aggregates.
This is the most important document — do not skip Part B or C.

**6. Fill in docs/memory-bank/api-contract.yaml**
Add the Agent Conventions section first. Then add your existing endpoints.

**7. Write ADRs for decisions already made**
Use ADR-000-template.md. Add each ADR's rules to constitution.md.
Update INDEX.md ADR table.

**8. Integrate with your SDD tool**
See the SDD Tool Integration section in INDEX.md.

---

## How to Use Per Sprint

1. Copy SPRINT-000-template.md → SPRINT-[n]-[name].md
2. Fill in sprint goal, features in scope, shared patterns, dependency map
3. Provide to agent alongside relevant memory bank files at start of each story

---

## How to Use Per Story

1. Copy STORY-000-input-template.md → STORY-[n]-[name]-input.md
   Fill in: user story, acceptance criteria, scope, regression concerns

2. Copy STORY-000-context-template.md → STORY-[n]-[name]-context.md
   Fill in: data inputs/outputs, DB changes, API shape, NFRs

3. Provide both files + relevant memory bank files to the agent (or SDD tool)

4. After the feature ships, run update-protocol.md before closing the story

---

## SDD Tool Integration

| SDD Tool | How to Integrate |
|----------|-----------------|
| **Spec-Kit** | Copy constitution.md → .specify/memory/constitution.md. Load memory-bank/ files before /speckit.specify and /speckit.plan. Use STORY-[n]-input.md as input to /speckit.specify. Use STORY-[n]-context.md as context before /speckit.plan. |
| **Kiro** | Map CLAUDE.md → .kiro/steering/tech.md + structure.md. Map constitution.md → .kiro/steering/product.md. Configure Hooks to run update-protocol.md on feature merge. |
| **BMAD** | Feed constitution.md into BMAD project constitution. Load memory-bank/ files into BMAD Architect agent context. |

---

## Standards Used

| Document | Standard |
|----------|---------|
| CLAUDE.md | Anthropic / OpenAI convention |
| system-architecture.md | C4 Model (c4model.com) |
| data-model.md | DBML (dbml.dbdiagram.io) + custom Data Dictionary |
| api-contract.yaml | OpenAPI 3.0 (spec.openapis.org) |
| adr/ | MADR (adr.github.io) |
| Memory Bank concept | Thoughtworks / Birgitta Böckeler (2025) |

---

## Key Principles

**The data model is the most important document.**
Agents that lack a precise, semantics-rich data model invent their own
assumptions. Those assumptions propagate into APIs, UI, and tests and are
hard to unwind. Keep data-model.md current at all times.

**The memory bank must be maintained after every feature.**
See update-protocol.md. If skipped, context drifts and agent output
degrades over time. The update task is the last task of every feature.

**Load only what is relevant.**
See INDEX.md. Loading everything always is noisy and wasteful.
Loading nothing produces bad output. The index is the guide.

**This framework is tool-agnostic.**
The memory bank works with any SDD tool or no SDD tool at all.
The SDD tool is interchangeable. The memory bank is the constant.
