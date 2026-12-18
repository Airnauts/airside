# ADR-0003 — Adapter scope for v1: seams everywhere, minimal concretes, MongoDB

- **Date:** 2026-05-27
- **Status:** accepted — *v1 adapter scope amended by ADR-0035 (PostgreSQL) and ADR-0045 (S3/R2)*

## Context

The draft lists Postgres+Mongo, filesystem+S3, magic-link+Google
auth, and several frameworks. Implementing that whole matrix in v1 contradicts
PRD §2 (auth/accounts are non-goals) and §7 (integrate in minutes; dogfood one
project). Designing seams costs little; building many concretes costs a lot.

## Decision

Design **all adapter interfaces** up front, but ship a **minimal
concrete set** in v1:
- **Persistence:** MongoDB only, via the **MongoDB Atlas + Vercel integration**, behind a repository interface. Data model is document-oriented.
- **Storage:** `StorageAdapter` with two concretes — **Vercel Blob** (prod) and **local filesystem** (dev/self-host).
- **Framework:** `RouteAdapter` over a **Web-standard Request/Response** core; **Next.js App Router** handler is the headline concrete.
- **Auth:** no adapter in v1 (PRD has no auth). Leave a seam only.

Mongo+SQL dual support, S3, Express/other frameworks, and auth providers are
deferred behind these same interfaces.

## Consequences

- Going Mongo-*only* avoids the SQL-vs-document adapter trap; the document model maps cleanly to threads/replies/anchors.
- A future second DB (e.g., Postgres) is possible but explicitly out of v1 scope.
- The repository interface is shaped around document operations, not SQL joins.
- The Web-standard core means Next.js route handlers are near-zero glue; other backends get thin adapters later.
