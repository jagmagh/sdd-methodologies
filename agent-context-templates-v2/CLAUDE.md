# CLAUDE.md — Operational Context
# Convention: Anthropic CLAUDE.md / OpenAI AGENTS.md
# Scope: Persistent — operational instructions for any agent working in this repo
# ─────────────────────────────────────────────────────────────────────────────
#
# WHAT THIS FILE COVERS:
#   How to run, build and test the project
#   Folder structure and where things live
#   Coding conventions and naming standards
#   Agent operating rules
#
# WHAT THIS FILE DOES NOT COVER:
#   Architectural principles and rules → see docs/memory-bank/constitution.md
#   System architecture              → see docs/memory-bank/system-architecture.md
#   Data model                       → see docs/memory-bank/data-model.md
#   API contract                     → see docs/memory-bank/api-contract.yaml
#   What context to load when        → see docs/memory-bank/INDEX.md
# ─────────────────────────────────────────────────────────────────────────────

## Project Overview
[2-3 sentences. What does this system do? Who uses it? What is the core
business value it delivers? Be specific about domain and users.]

---

## Tech Stack
- Runtime:       [e.g. Node.js 20 / Python 3.12]
- Framework:     [e.g. Express 4 / FastAPI 0.110]
- Frontend:      [e.g. React 18 / Vue 3 / None]
- Database:      [e.g. PostgreSQL 15 / MongoDB 7]
- ORM:           [e.g. Prisma / SQLAlchemy / Mongoose]
- Auth:          [e.g. JWT / OAuth2 / Azure AD / AWS Cognito]
- Testing:       [e.g. Jest / Pytest / Vitest]
- CI/CD:         [e.g. GitHub Actions / Azure DevOps / AWS CodePipeline]
- Cloud:         [e.g. AWS / Azure / GCP]
- IaC:           [e.g. Terraform / Bicep / CDK]
- Linter:        [e.g. ESLint / Flake8 / Pylint]
- Formatter:     [e.g. Prettier / Black]

---

## Folder Structure
```
src/
  api/            # Route handlers only — no business logic
  services/       # Business logic layer
  repositories/   # Data access layer — ALL DB queries live here
  models/         # ORM models / schema definitions
  utils/          # Shared utilities and helpers
  middleware/     # Auth, validation, error handling middleware
  config/         # Configuration and environment setup
tests/
  unit/           # Unit tests — mirror src/ structure
  integration/    # Integration tests against real services
docs/
  memory-bank/    # Persistent system context (architecture, data, API, ADRs)
  session-context/# Temporary context (sprint briefs — changes each sprint)
  specs/          # Feature spec inputs (feeds SDD tool workflow)
```

---

## How to Run
```bash
# Install
[npm install / pip install -r requirements.txt / yarn install]

# Development server
[npm run dev / uvicorn main:app --reload]

# Run all tests
[npm run test / pytest]

# Run database migrations
[npm run migrate / alembic upgrade head]

# Lint and format check
[npm run lint / black . && flake8]

# Build for production
[npm run build / docker build .]
```

---

## Environment Variables
All secrets and configuration live in environment variables. Never hardcode.
See `.env.example` in the root for all required variables.

Key variables:
```
DATABASE_URL=       # Primary database connection string
JWT_SECRET=         # JWT signing secret (min 32 chars)
[SERVICE]_API_KEY=  # External service credentials
NODE_ENV=           # development | staging | production
```

---

## Coding Conventions

### Naming
| Construct         | Convention                  | Example                    |
|-------------------|-----------------------------|----------------------------|
| Variables/funcs   | camelCase (JS/TS)           | getUserById                |
| Variables/funcs   | snake_case (Python)         | get_user_by_id             |
| Classes           | PascalCase                  | CustomerRepository         |
| Files (JS/TS)     | kebab-case                  | customer-repository.ts     |
| Files (Python)    | snake_case                  | customer_repository.py     |
| DB tables         | snake_case, plural          | customers, order_lines     |
| DB columns        | snake_case                  | created_at, account_owner  |
| Env vars          | SCREAMING_SNAKE_CASE        | DATABASE_URL               |
| Constants         | SCREAMING_SNAKE_CASE        | MAX_RETRY_COUNT            |

### Patterns
- Data access:    Repository pattern — all DB queries in /repositories
- Business logic: Service layer — orchestrates repositories and external calls
- API layer:      Thin controllers — validate input, call service, return response
- Error handling: All errors extend BaseError in utils/errors.[ts|py]
- Logging:        Use logger utility in utils/logger.[ts|py] — never console.log/print

### Style
- TypeScript:  strict mode enabled — no implicit any, no unchecked type assertions
- Python:      type hints required on all function signatures
- Tests:       co-located with source or in /tests mirroring src/ structure
- Imports:     absolute paths preferred over relative where tooling allows

---

## Agent Operating Rules
# Day-to-day operating constraints — read before every task

- NEVER write DB queries outside /repositories
- NEVER install new packages without flagging it in your response first
- NEVER modify migration files — generate new ones only
- NEVER store secrets or API keys in code
- NEVER use console.log or print for logging — use logger utility
- NEVER hard delete records — use soft delete unless explicitly told otherwise
- ALWAYS write unit tests for new service layer code
- ALWAYS use the existing BaseError class for error handling
- ALWAYS read docs/memory-bank/INDEX.md to know which context files to load
- ALWAYS follow the update protocol in docs/memory-bank/update-protocol.md
  after completing any feature
- When uncertain about a pattern, check existing code before deciding
- When a task requires a new architectural pattern, flag it — do not invent
