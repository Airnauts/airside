# ADR-0027 — Route-level `disabled` flag on `createCommentsRoute`

- **Date:** 2026-06-03
- **Status:** accepted

**Context.** A Next.js host often wants the commenting tool live only when its backends
are provisioned (e.g. both `MONGODB_URI` and `BLOB_READ_WRITE_TOKEN`). When a backend is
absent — local dev, preview deploys — the mounted route should answer `404` to every
method and the widget should stay dormant. Hosts expressed this with a ternary that
hand-builds a `{ GET: notFound, POST: notFound, ... }` object.

**Decision.** Add an optional `disabled?: boolean` to `createCommentsRoute`'s parameter
type only — `CreateCommentsServerOptions` (the server core) stays unaware of it. When
truthy, the function returns four handlers that each respond `404 Not Found` and never
calls `createCommentsServer`. The returned `server` is therefore widened to optional
(`server?: CommentsServer`) and is `undefined` on the disabled path. The other config
fields stay required — an "added optional flag", not a discriminated union, chosen for
minimal type machinery. `disabled` gates only the route; hosts gate the widget mount on
the same condition so a dormant API is never paired with a mounted widget.

**Consequences.** Hosts drop the hand-rolled `notFound` boilerplate. Breaking for
`@airnauts/comments-next`: consumers reading `route.server` must now narrow it
(`route.server?.…`). When disabled, no rate limiter is built and the lazy
repository/storage are never touched. Ships as a minor (pre-1.0) BREAKING bump.
