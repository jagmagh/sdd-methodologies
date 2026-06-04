# Agent Context Templates

A complete set of context document templates for providing structured,
reliable context to agentic AI (Claude Code, GitHub Copilot Agent, etc.)
when building software. Copy this structure into the root of your project
and fill in each template for your system.

---

## Why This Exists

Agents produce inconsistent, architecturally wrong output when they lack
context about the system they are working in. A user story alone is not
enough. The agent also needs to know HOW the system is structured, WHAT
patterns to follow, WHY decisions were made, and WHAT it must not break.

This template set provides a layered context structure that covers all
of these dimensions, using established standards wherever they exist.

---

## Structure

```
agent-context-templates/
│
├── CLAUDE.md                          ← Layer 1: System context
│                                        (Anthropic/OpenAI convention)
│
└── docs/
    ├── architecture/
    │   ├── system-architecture.md     ← Layer 2a: C4 Model
    │   ├── data-model.md              ← Layer 2b: DBML + Data Dictionary
    │   └── api-contract.yaml          ← Layer 2c: OpenAPI 3.0
    │
    ├── adr/
    │   └── ADR-000-template.md        ← Layer 2d: MADR (one file per decision)
    │
    ├── sprints/
    │   └── SPRINT-000-template.md     ← Layer 3: Sprint context (one per sprint)
    │
    └── stories/
        └── STORY-000-template.md      ← Layer 4: Story context (one per story)
```

---

## The Four Layers

| Layer | Document | Standard | Changes When |
|-------|----------|----------|--------------|
| 1 | `CLAUDE.md` | Anthropic/OpenAI convention | Stack or conventions change |
| 2a | System Architecture | C4 Model (c4model.com) | System boundaries change |
| 2b | Data Model | DBML + Data Dictionary | Schema changes |
| 2c | API Contract | OpenAPI 3.0 | Endpoints added or changed |
| 2d | ADR | MADR (adr.github.io) | New architectural decision made |
| 3 | Sprint Brief | Custom | Every sprint |
| 4 | Story | Custom enriched Agile | Every story |

---

## How to Use

### Setting Up a New Project
1. Copy this entire folder structure into the root of your repo
2. Fill in `CLAUDE.md` with your tech stack, folder structure and conventions
3. Fill in `docs/architecture/system-architecture.md` with your C4 context and containers
4. Fill in `docs/architecture/data-model.md` with your DBML schema and data dictionary
5. Fill in `docs/architecture/api-contract.yaml` with your API conventions and endpoints
6. Write an ADR for each significant architectural decision already made

### Each Sprint
1. Copy `SPRINT-000-template.md` → `SPRINT-[n]-[name].md`
2. Fill in the sprint goal, features in scope, shared patterns, and dependency map
3. Update any Layer 2 docs if the sprint introduces schema or API changes

### Each Story
1. Copy `STORY-000-template.md` → `STORY-[n]-[short-name].md`
2. Fill in every section — blank sections cause agent assumptions
3. Be explicit about OUT OF SCOPE — prevents agent over-engineering

### Giving Context to the Agent
When starting a story, provide this prompt to the agent:

```
Please read the following context files before starting:
- CLAUDE.md
- docs/architecture/system-architecture.md
- docs/architecture/data-model.md  (focus on [relevant entities])
- docs/architecture/api-contract.yaml
- docs/sprints/SPRINT-[n]-[name].md
- docs/stories/STORY-[n]-[name].md

Then implement the story described in STORY-[n]-[name].md.
Follow all conventions in CLAUDE.md. Do not implement anything
marked as out of scope. Write unit tests for all service layer code.
```

---

## Key Principles

**Context engineering is a first-class discipline.**
The quality of your context documents directly determines the quality
of agent output. Treat them like production code — maintain them,
review them, keep them up to date.

**The data model is the most critical document.**
Agents that lack a precise data model invent their own assumptions.
Those assumptions propagate into APIs, UI components, and tests — and
are very hard to unwind. Keep `data-model.md` current at all times.

**ADRs prevent regressions.**
Without ADRs, agents reverse intentional architectural decisions because
they seem simpler. The "What This Means for Agents" section in each ADR
is the most important part — be explicit and direct.

**Out of scope matters as much as in scope.**
Agents are helpful by nature. Without explicit out-of-scope boundaries,
they will implement things you didn't ask for. Always define both.

---

## Standards Referenced

| Standard | Used For | Reference |
|----------|----------|-----------|
| CLAUDE.md / AGENTS.md | Layer 1 system context | Anthropic / OpenAI |
| C4 Model | System architecture | https://c4model.com |
| DBML | Data model structure | https://dbml.dbdiagram.io |
| OpenAPI 3.0 | API contract | https://spec.openapis.org |
| MADR | Architecture decisions | https://adr.github.io |
