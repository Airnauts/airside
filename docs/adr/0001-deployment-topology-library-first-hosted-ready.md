# ADR-0001 — Deployment topology: library-first, hosted-ready

- **Date:** 2026-05-27
- **Status:** accepted

**Context.** The tool must work on any host/framework (PRD §3 "platform
independence") yet integrate "in minutes" (PRD §2, §7). A purely self-hosted
library maximizes data ownership but raises setup cost; a purely hosted SaaS
backend minimizes setup but means we operate infra and data leaves the
integrator's environment. The architecture draft (filesystem/S3 storage,
Postgres/Mongo) implies self-hosting.

**Decision.** Ship a **self-hostable server package** with clean adapter seams.
The client widget talks HTTP to a **configurable endpoint URL** — the
integrator's own mounted handler today, an optional hosted backend later. The
same client code serves both. **Vercel + Next.js App Router route handlers +
Vercel Blob storage is the first-class v1 deployment target.**

**Consequences.**
- The client/server boundary must be a clean HTTP contract, not in-process calls.
- Storage and persistence sit behind adapter interfaces from day one (see ADR on adapter scope).
- A hosted backend can be added later with no client changes (just a different endpoint).
- Slightly more upfront design discipline on the API contract is required now.
