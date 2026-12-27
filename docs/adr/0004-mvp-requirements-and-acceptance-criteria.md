# 0004. MVP Requirements and Acceptance Criteria

- **Status:** Accepted
- **Date:** 2026-12-27

## Context
Product Manager drafted the initial v1 MVP flows and acceptance criteria. During user alignment, two explicit decisions were confirmed: `DELETE /photos/{id}` (owner-only) is included in v1, and registration requires age `18` or older.

## Decision
### User Flows
1. **Registration:** Guest submits `email`, `password`, `name`, and `age`.
2. **Login / Logout:** Registered user authenticates with `email` and `password`.
3. **Public Gallery (`/`):** Anyone views users who have at least one photo, showing `name`, `age`, and their latest posted photo (newest first), with an empty state when no photos exist.
4. **Upload Photo:** Authenticated user uploads an image (`image/jpeg`, `image/png`, `image/webp`, up to 5 MB). It becomes their latest photo on the home screen and profile.
5. **Delete Photo:** Authenticated user deletes their own photo (`owner only`).
6. **Public User Profile:** Anyone views a user's `name`, `age`, and full photo list ordered newest first.

### Acceptance Criteria
- **AC-1 (Registration):** Unique valid `email`, `password` (min 8 chars), non-empty `name`, and integer `age` between `18` and `120` (inclusive). Duplicate email returns `409 Conflict`.
- **AC-2 (Authentication):** Login/logout work; passwords stored hashed (never plaintext); protected endpoints reject missing/invalid auth with `401 Unauthorized`.
- **AC-3 (Public Gallery):** `/` and `GET /api/v1/feed` work without authentication and return each user with photos alongside their single latest photo.
- **AC-4 (Photo Upload):** Authenticated upload validates MIME type (`image/jpeg`, `image/png`, `image/webp`) and size (max 5 MB), returning `400 Bad Request` or `413 Payload Too Large` on invalid input.
- **AC-5 (Photo Deletion):** Authenticated `DELETE /api/v1/photos/{id}` deletes the photo only if owned by the requester (otherwise `403 Forbidden` / `404 Not Found`), removing it from gallery and profile.
- **AC-6 (User Profile Privacy):** Public profile responses exclude `email` and `password`.
- **AC-7 (Local Docker & Automated QA):** Full stack runs locally via Docker Compose, and automated tests cover happy paths, auth guards, age validation, upload validation, ownership checks on delete, and profile privacy.

### Out of Scope (v1)
- Photo editing, cropping, filters, captions, tags, albums, or replacing uploaded photos.
- Social features (likes, comments, follows, shares, notifications, messaging).
- Password reset, email verification, OAuth/SSO, MFA.
- Profile editing, avatar upload, or account deletion.
- Search, filtering, sorting controls, cloud deployment, TLS/ingress, CI/CD, admin panel, moderation.

## Consequences
- Backend, frontend, and QA share a single unambiguous v1 contract before implementation starts.
