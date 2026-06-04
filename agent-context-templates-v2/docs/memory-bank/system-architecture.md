# System Architecture
# Standard: C4 Model — Simon Brown (https://c4model.com)
# Format: Text-based C4 (Structurizr DSL style — agent readable)
# Scope: Persistent — update when system boundaries or components change
# ─────────────────────────────────────────────────────────────────────────────
#
# C4 has 4 levels. Levels 1 and 2 are captured here.
# Level 3 (Component) is in CLAUDE.md folder structure.
# Level 4 (Code) is the code itself.
#
# WHY THIS MATTERS FOR AGENTS:
# Without this, agents don't understand system boundaries — they may
# call external services directly, duplicate containers, or miss that
# a flow already exists. This document gives the agent the map of
# the system before it builds inside it.
# ─────────────────────────────────────────────────────────────────────────────

---

## Level 1 — System Context
# Who uses the system and what external systems does it interact with?

### System
**Name:** [Your System Name]
**Description:** [1-2 sentences — what does this system do and for whom]

### Users
| User Type     | Description                                                |
|---------------|------------------------------------------------------------|
| [User Type 1] | [What they do in the system and how they access it]        |
| [User Type 2] | [What they do in the system and how they access it]        |
| [Admin]       | [What they do in the system and how they access it]        |

### External Systems
| System        | Direction          | Purpose                                  |
|---------------|--------------------|------------------------------------------|
| [SendGrid]    | Outbound only      | Transactional email delivery             |
| [Azure AD]    | Inbound (auth)     | Identity provider / SSO                  |
| [Salesforce]  | Outbound only      | CRM data sync                            |
| [System Name] | [Direction]        | [Purpose]                                |

---

## Level 2 — Container Diagram
# What are the deployable units and how do they communicate?

### Containers
| Container        | Technology        | Description                              |
|------------------|-------------------|------------------------------------------|
| Web Application  | React 18 / SPA    | Browser-based UI served via CDN          |
| API Server       | Node.js / Express | Core REST API — all business logic       |
| Database         | PostgreSQL 15     | Primary relational data store            |
| Job Scheduler    | Node-cron         | Background jobs and scheduled tasks      |
| Cache            | Redis             | Session tokens / rate limiting           |
| [Container Name] | [Technology]      | [Description]                            |

### Communication
| From            | To              | Protocol     | Notes                           |
|-----------------|-----------------|--------------|---------------------------------|
| Web Application | API Server      | HTTPS/REST   | JWT Bearer token auth           |
| API Server      | Database        | TCP/Prisma   | Connection pooling via PgBouncer|
| API Server      | [Ext. Service]  | HTTPS        | Always via dedicated wrapper    |
| Job Scheduler   | API Server      | Internal     | Calls internal service methods  |

---

## Key Flows
# The most important end-to-end flows through the system.
# Helps the agent understand how containers collaborate for real scenarios.
# Add a new flow whenever a significant new capability is introduced.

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
Browser stores: access token in memory, refresh token in httpOnly cookie
```

### Flow 2: [Feature Flow Name]
```
[Describe the flow step by step — actor, endpoint, service, repository,
external calls, and response. One line per step.]
```

### Flow 3: [Feature Flow Name]
```
[Add flows as features are built and shipped]
```

---

## Architectural Constraints
# Hard rules derived from the constitution and ADRs.
# These cannot be violated without an architectural review.

- API server is **stateless** — no in-memory session state between requests
- All external service calls go through a **dedicated service class**
- All scheduled jobs must be **idempotent** — safe to retry without side effects
- No direct database access from the frontend — always via API
- All inter-service communication is **synchronous REST** unless explicitly
  documented as async/event-driven below

## Async / Event-Driven Flows
# Document any flows that are NOT synchronous request-response.
# Agents need to know about these to avoid assuming everything is sync.

| Flow              | Pattern         | Queue/Topic       | Notes             |
|-------------------|-----------------|-------------------|-------------------|
| [Flow name]       | [Pub/Sub / Queue] | [Name]          | [Description]     |
| [None yet]        |                 |                   |                   |
