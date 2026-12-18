# ADR-0036 — Relocate Next.js adapters into `comments-next`; `comments-server` exposes a generic Node bridge

- **Date:** 2026-06-15
- **Status:** accepted (supersedes the `createNextHandler` placement in ADR-0015 and the `createCommentsRoute` naming in ADR-0022)

## Context

`@airnauts/comments-server/next` placed the Next App Router handler
(ADR-0015) inside the framework-agnostic server runtime, and `@airnauts/comments-next`
wrapped it as `createCommentsRoute` (ADR-0022). Adding Pages Router support (issue
#26) would deepen Next coupling in the server package. The Node↔Web bridge that the
handlers need also lives (privately) in `comments-server`'s `dev.ts`, and
`comments-server` cannot depend on `comments-next` (the dependency edge runs the
other way), so the bridge must stay in `comments-server`.

## Decision

Move all Next.js coupling into `@airnauts/comments-next`:
`createNextHandler` (App Router), a new `createNextPagesHandler` (Pages Router), the
pure `operationUrl` mount-stripper, and two public wrappers `createCommentsAppRoute`
/ `createCommentsPagesRoute`. `createCommentsRoute` is **renamed** to
`createCommentsAppRoute` with no back-compat alias (pre-1.0). `@airnauts/comments-server`
drops its `./next` subpath and adds a public `./node` subpath exporting the generic
`nodeRequestToWeb` / `webToNode` bridge, consumed by `dev.ts` and mountable on any
Node server (groundwork for #24). Pages Router hosts must still export
`config = { api: { bodyParser: false } }`; the handler guards loudly if it is absent.

## Consequences

`comments-server` becomes Next-agnostic; `comments-next` owns the
Next surface. Breaking for both packages (pre-1.0 → `minor`): `@airnauts/comments-server/next`
is removed (no shim is possible — a re-export would be circular) and `createCommentsRoute`
is gone. Supersedes the `createNextHandler` placement in ADR-0015 and the
`createCommentsRoute` naming in ADR-0022.
