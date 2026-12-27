# 0002. Local-First Docker Virtualization

- **Status:** Accepted
- **Date:** 2026-12-27

## Context
The project should be easy to run reproducibly on a developer machine before making any cloud or production infrastructure decisions.

## Decision
- The entire v1 stack will be virtualized locally using Docker.
- Production hosting, cloud services, and deployment pipelines are explicitly out of scope until local alignment and v1 development are complete.

## Consequences
- Database, object/file storage, backend, and frontend choices must run cleanly in local containers.
- Onboarding and automated testing can rely on a single reproducible local environment.
