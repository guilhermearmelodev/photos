# 0001. Tech Stack and Repository Language

- **Status:** Accepted
- **Date:** 2026-12-27

## Context
We are starting the first version of the `photos` platform with a dedicated multi-agent team (Product Manager, Architect, Backend, Frontend, QA, Infra). We need a clear baseline stack and language convention before designing services or writing application code.

## Decision
- **Backend:** Kotlin + Spring Boot
- **Frontend:** Next.js + TypeScript
- **Quality Assurance:** Automated tests maintained alongside the project
- **Language:** All code, documentation, ADRs, and commit messages in this repository are written in English
- **Documentation convention:** Architectural and product decisions are recorded under `docs/adr/` using the `NNNN-decision-title.md` format

## Consequences
- Backend and frontend can be planned independently around explicit API contracts.
- Every future aligned decision will produce a numbered ADR before implementation begins.
