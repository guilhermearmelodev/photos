# 0007. Monorepo Structure and API Contract

- **Status:** Accepted
- **Date:** 2026-12-27

## Context
Multiple agents (Backend, Frontend, QA, Infra) will work on the same repository and need clear boundaries and endpoint contracts.

## Decision
### Monorepo Layout
- `backend/` — Kotlin + Spring Boot service
- `frontend/` — Next.js + TypeScript web app
- `infra/` — Docker Compose, `.env.example`, MinIO initialization scripts
- `tests/` — Automated QA / E2E tests
- `docs/adr/` — Architecture Decision Records (`NNNN-decision-title.md`)

### Initial REST API (`/api/v1`)
- **Public:**
  - `GET /feed` — Paginated list of users with their latest posted photo
  - `GET /users/{id}` — Public profile (`name`, `age`, `photos`; no `email`/`password`)
  - `GET /photos/{id}` — Photo metadata / URL
  - `POST /auth/register` — Register account (`email`, `password`, `name`, `age >= 18`)
  - `POST /auth/login` — Authenticate and set `HttpOnly` cookie
  - `POST /auth/logout` — Clear auth cookie
- **Authenticated:**
  - `GET /auth/me` — Current user details (includes `email`)
  - `POST /photos` — Multipart image upload
  - `DELETE /photos/{id}` — Delete photo (owner only)

## Consequences
- Clear ownership boundaries across agents with minimal merge conflicts.
- Implementation starts only after the user approves moving from alignment to coding.
