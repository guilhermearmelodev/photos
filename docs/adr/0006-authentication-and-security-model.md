# 0006. Authentication and Security Model

- **Status:** Accepted
- **Date:** 2026-12-27

## Context
Authentication is required only for uploading/deleting photos and reading the user's own account details. The frontend uses Next.js with TypeScript.

## Decision
- **Token transport:** Stateless JWT stored in an `HttpOnly`, `SameSite=Lax` cookie (`Secure` enabled outside local HTTP).
- **Password hashing:** BCrypt via Spring Security.
- **Authorization:** Ownership checks enforced server-side on `DELETE /api/v1/photos/{id}` and private fields (`email`, `password`) strictly excluded from public endpoints.

## Consequences
- Avoids exposing session tokens to client-side JavaScript (`localStorage`) while remaining compatible with Next.js SSR.
- Backend remains stateless for v1.
