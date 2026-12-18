# ADR-0028 — Explicit `token` for `vercelBlobStorage` (no ambient env read)

- **Date:** 2026-06-03
- **Status:** accepted

**Context.** `vercelBlobStorage`'s `token` was optional; when omitted, `@vercel/blob` read
`BLOB_READ_WRITE_TOKEN` from `process.env` automatically. That ambient read was
inconsistent with the other adapters — `mongoRepository({ uri })` and
`fileSystemStorage({ rootDir, baseUrl })` take their configuration explicitly.

**Decision.** Make `token: string` required on `VercelBlobStorageOptions` and drop the
`= {}` default from both the `VercelBlobStorage` class constructor and the
`vercelBlobStorage` factory. The host passes the env value in explicitly, mirroring
`mongoRepository`. Enforcement is type-level only: like `mongoRepository` (which does not
validate `uri`), no runtime guard is added — a caller defeating the type
(`undefined as string`) would still hit `@vercel/blob`'s env fallback.

**Consequences.** Configuration is uniform and explicit across adapters. Breaking for
`@airnauts/comments-storage-vercel-blob`: `vercelBlobStorage()` / `new VercelBlobStorage()`
with no token no longer typecheck. Ships as a minor (pre-1.0) BREAKING bump.
