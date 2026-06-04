# System Architecture (Layer 2a)
# Standard: C4 Model — Simon Brown (https://c4model.com)
# Format: Structurizr DSL (text-based — agent readable)
# Scope: Persistent — update when system boundaries or components change
# ─────────────────────────────────────────────────────────────────────────
#
# C4 has 4 levels. For agent context, Level 1 and Level 2 are most valuable.
# Level 3 (Component) is captured in CLAUDE.md folder structure.
# Level 4 (Code) is the code itself.
# ─────────────────────────────────────────────────────────────────────────

---

## Level 1 — System Context
# Who uses the system and what external systems does it interact with?

### System
**Name:** [Your System Name]
**Description:** [1-2 sentences — what does this system do and for whom]

### Users
| User Type       | Description                                              |
|-----------------|----------------------------------------------------------|
| [User Type 1]   | [What they do in the system]                             |
| [User Type 2]   | [What they do in the system]                             |
| [Admin]         | [What they do in the system]                             |

### External Systems
| System          | Direction        | Purpose                                  |
|-----------------|------------------|------------------------------------------|
| [SendGrid]      | Outbound only    | Transactional email delivery             |
| [Azure AD]      | Inbound (auth)   | Identity provider / SSO                  |
| [Salesforce]    | Outbound only    | CRM data sync                            |
| [System Name]   | [Direction]      | [Purpose]                                |

---

## Level 2 — Container Diagram
# What are the deployable units and how do they communicate?

### Containers
| Container           | Technology        | Description                              |
|---------------------|-------------------|------------------------------------------|
| Web Application     | React 18 / SPA    | Browser-based UI served via CDN          |
| API Server          | Node.js / Express | Core REST API — all business logic       |
| Database            | PostgreSQL 15     | Primary data store                       |
| Job Scheduler       | Node-cron         | Background jobs and scheduled tasks      |
| Cache               | Redis             | Session store / rate limiting            |
| [Container Name]    | [Technology]      | [Description]                            |

### Communication
| From              | To                | Protocol    | Notes                          |
|-------------------|-------------------|-------------|--------------------------------|
| Web Application   | API Server        | HTTPS/REST  | JWT Bearer token auth          |
| API Server        | Database          | TCP/Prisma  | Connection pooling via PgBouncer|
| API Server        | SendGrid          | HTTPS       | Always via EmailService class  |
| API Server        | Azure AD          | OAuth2/OIDC | Token validation only          |
| Job Scheduler     | API Server        | Internal    | Calls internal service methods |

---

## Key Flows
# Document the most important end-to-end flows through the system.
# These help the agent understand how containers collaborate for real scenarios.

### Flow 1: User Authentication
```
Browser
  → POST /api/v1/auth/login (API Server)
  → AuthService.login()
  → UserRepository.findByEmail()
  → PostgreSQL
  ← User record returned
  → Password verified (bcrypt)
  → JWT issued (access + refresh tokens)
  ← 200 { accessToken, refreshToken }
Browser stores tokens in memory (access) and httpOnly cookie (refresh)
```

### Flow 2: [Your Key Flow Name]
```
[Describe the flow step by step as above]
```

### Flow 3: [Your Key Flow Name]
```
[Describe the flow step by step as above]
```

---

## Architectural Constraints
# Hard rules the agent must never violate — derived from ADRs.

- API server is **stateless** — no in-memory session state
- All external service calls go through a **dedicated service class** (never call external APIs directly from routes or repositories)
- All scheduled jobs must be **idempotent** — safe to retry on failure without side effects
- **No direct DB access** from the frontend — always via API
- All **inter-service communication** is synchronous REST unless explicitly noted as async/event-driven
- [Add your own constraints here]
