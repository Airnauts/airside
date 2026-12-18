# ADR-0007 — API documentation: zod-first, generated OpenAPI

- **Date:** 2026-05-27
- **Status:** accepted

**Context.** The HTTP contract is the client/server boundary (ADR-0001) and
needs durable, accurate documentation during development and for the future
hosted API / non-TS consumers. Hand-written API docs drift from the
implementation.

**Decision.** The contract is defined once as **zod schemas in `@comments/core`**
(also used for runtime request validation). The **OpenAPI document is generated
from those schemas** (`zod-openapi` / `@asteasolutions/zod-to-openapi`, tool
chosen to match the Zod version). `@comments/server` serves **`GET /openapi.json`**
and an interactive docs page (**Scalar** by default; Swagger UI / Redoc are
interchangeable), and a **static `openapi.json`** is emitted at build for CI /
publishing.

**Consequences.**
- Docs and validation share one source of truth — they can't drift.
- The in-repo TS client needs no codegen (it imports core types directly); OpenAPI serves humans, non-TS consumers, and the hosted API later.
- Adds a small build/codegen step and a docs route (dev-gated or behind the key as appropriate).
