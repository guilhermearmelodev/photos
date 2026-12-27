# 0003. MVP Domain and Access Model

- **Status:** Accepted
- **Date:** 2026-12-27

## Context
We need a minimal, clear functional boundary for v1 of the photo gallery application.

## Decision
- The home screen is **public** (no login required) and displays a list of users along with each user's **latest posted photo**.
- **Authentication is required only to upload/post photos** (and manage the user's own account).
- A **user profile** contains:
  - `email`
  - `password` (stored securely hashed; never exposed via API)
  - `name`
  - `age`
  - `photos`

## Consequences
- Read endpoints for the public gallery must never leak sensitive user fields such as `email` or `password`.
- Auth and upload endpoints must enforce ownership and input validation from day one.
