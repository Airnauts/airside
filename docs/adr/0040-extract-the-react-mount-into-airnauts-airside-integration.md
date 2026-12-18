# ADR-0040 — Extract the React mount into `@airnauts/airside-integration-react`

- **Date:** 2026-06-16
- **Status:** accepted

**Context.** The host-facing `<AirsideLayer/>` React wrapper shipped as the
`@airnauts/airside-client/react` subpath of the otherwise framework-agnostic widget
engine. On the server side we already separate the framework-agnostic core
(`airside-server`) from its host-framework integration (`airside-integration-next`).
React is to the client what Next is to the server — one host-framework integration over
a framework-agnostic core — but the package boundaries did not express that, and every
non-Next React host still pulled the wrapper from inside `airside-client`.

**Decision.** Promote the wrapper to a dedicated `@airnauts/airside-integration-react`
package (depends on `airside-client`, `react` as a required peer, ships a `'use client'`
banner). Remove the `@airnauts/airside-client/react` subpath outright — a clean break,
no shim (a re-export shim would create a `client/react` → `integration-react` → `client`
package cycle). `airside-integration-next` depends on `integration-react` and re-exports
`AirsideLayer` via a new `./client` subpath, so Next users still get the route handlers
and the mount from one package.

**Consequences.** `airside-client` sheds its `react`/`react-dom` peer deps and becomes a
zero-peer-dep vanilla package (it bundles its own React for the widget UI). Removing a
published subpath is breaking; pre-1.0 that is a minor bump (fixed group → 0.9.0), and
the only external consumer (`lear-frontend`) is under our control. Non-Next React hosts
now depend only on `@airnauts/airside-integration-react`. This refines the widget-delivery
shape recorded in ADR-0002 (the thin `<AirsideLayer/>` wrapper moves out of the client
subpath); ADR-0002 otherwise stands.
