# ADR-0022 — Next.js integration package (`@airnauts/comments-next`)

- **Status:** accepted; `createCommentsRoute` renamed to `createCommentsAppRoute` by ADR-0036
- **Date:** 2026-06-02

**Context.** Mounting the commenting server on Next App Router required hosts to
hand-wire `createCommentsServer` + `createNextHandler` plus repository/storage
construction across several `lib/` files. The only genuinely Next-shaped piece is the
route-handler wiring.

**Decision.** Add `@airnauts/comments-next` exposing `createCommentsRoute(config)`,
which builds the server and wraps it with the existing `createNextHandler`, returning
`{ GET, POST, PATCH, OPTIONS, server }`. The package reads no environment variables;
the mongo/memory and blob/fs switches stay host-owned in the single route file.

**Consequences.** A Next host integrates in one route file with no bespoke glue.
`@airnauts/comments-next` is a new published package; the example `nextjs-host` is
reduced to that one route file.
