# System Context (Layer 1)
# Standard: Anthropic CLAUDE.md / OpenAI AGENTS.md convention
# Scope: Persistent — set up once, update when stack or conventions change
# ─────────────────────────────────────────────────────────────────────────

## Project Overview
[2-3 sentences describing what this system does and who uses it.
Be specific — mention the business domain, the primary users, and
the core value the system delivers.]

---

## Tech Stack
- Runtime:       [e.g. Node.js 20 / Python 3.12]
- Framework:     [e.g. Express 4 / FastAPI 0.110]
- Frontend:      [e.g. React 18 / Vue 3 / None]
- Database:      [e.g. PostgreSQL 15 / MongoDB 7]
- ORM:           [e.g. Prisma / SQLAlchemy / Mongoose]
- Auth:          [e.g. JWT / OAuth2 / Azure AD]
- Testing:       [e.g. Jest / Pytest / Vitest]
- CI/CD:         [e.g. GitHub Actions / Azure DevOps]
- Cloud:         [e.g. AWS / Azure / GCP]
- IaC:           [e.g. Terraform / Bicep / CDK]

---

## Folder Structure
```
src/
  api/            # Route handlers only — no business logic here
  services/       # Business logic layer
  repositories/   # Data access layer — ALL DB queries live here
  models/         # ORM models / schema definitions
  utils/          # Shared utilities and helpers
  middleware/     # Auth, validation, error handling middleware
  config/         # Configuration and environment setup
tests/
  unit/           # Unit tests mirroring src/ structure
  integration/    # Integration tests
docs/
  architecture/   # C4 architecture, data model, API contract
  adr/            # Architecture Decision Records
  sprints/        # Sprint context documents
  stories/        # Story context documents
```

---

## Coding Conventions

### Language
- [e.g. TypeScript strict mode — no implicit any, no type assertions without justification]
- [e.g. Python type hints required on all function signatures]

### Style
- Linter:    [e.g. ESLint with config in .eslintrc / Flake8]
- Formatter: [e.g. Prettier with config in .prettierrc / Black]
- Run:       `npm run lint` / `black . && flake8`

### Naming
- Variables/Functions:  camelCase (JS/TS) / snake_case (Python)
- Classes:              PascalCase
- Files:                kebab-case (JS/TS) / snake_case (Python)
- DB Tables:            snake_case, plural (e.g. customers, order_lines)
- DB Columns:           snake_case (e.g. created_at, account_owner_id)
- Environment vars:     SCREAMING_SNAKE_CASE

### Patterns
- Data access:    Repository pattern — all DB queries in /repositories
- Business logic: Service layer — orchestrates repositories and external calls
- API layer:      Thin controllers — validate input, call service, return response
- Error handling: All errors extend BaseError in utils/errors.[ts|py]
- Logging:        Use logger utility in utils/logger.[ts|py] — never console.log

---

## How to Run
```bash
[install]   npm install / pip install -r requirements.txt
[dev]       npm run dev / uvicorn main:app --reload
[test]      npm run test / pytest
[migrate]   npm run migrate / alembic upgrade head
[lint]      npm run lint / black . && flake8
[build]     npm run build / docker build .
```

---

## Environment Variables
All secrets and config live in environment variables. Never hardcode.
See `.env.example` in root for required variables.
```
DATABASE_URL=          # PostgreSQL connection string
JWT_SECRET=            # JWT signing secret
[SERVICE]_API_KEY=     # External service credentials
```

---

## Agent Rules
# These are non-negotiable constraints the agent must follow at all times

- NEVER modify files in /migrations directly — generate new migration files only
- NEVER install new packages without flagging it in your response first
- NEVER write DB queries outside of /repositories files
- NEVER store secrets, API keys or credentials in code
- NEVER hard delete records — use soft delete (status field or deleted_at) unless explicitly told otherwise
- ALWAYS write unit tests for any new service layer code
- ALWAYS follow the Repository pattern — no ORM calls in services or routes
- ALWAYS use the existing logger utility — never use console.log or print
- ALWAYS handle errors using the existing BaseError class and error middleware
- When uncertain about a naming or pattern convention, check existing code first
- When a task seems to require a new architectural pattern, flag it rather than inventing one
