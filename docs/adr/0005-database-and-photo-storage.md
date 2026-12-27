# 0005. Database and Photo Storage

- **Status:** Accepted
- **Date:** 2026-12-27

## Context
The v1 stack must run entirely in Docker locally while keeping a clean path to cloud/production storage later.

## Decision
- **Database:** PostgreSQL 16 in Docker with Flyway schema migrations.
- **Photo Storage:** MinIO (S3-compatible object storage) in Docker Compose, accessed exclusively through a backend `StorageService` interface.

## Consequences
- Binary photo payloads stay out of PostgreSQL and host-specific filesystem paths.
- Moving to S3, R2, or GCS in production later only requires swapping the `StorageService` configuration/implementation.
