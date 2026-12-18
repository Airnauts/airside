# ADR-0002 — Widget delivery: self-contained engine + thin React wrapper

- **Date:** 2026-05-27
- **Status:** accepted — *isolation mechanism (Shadow DOM) superseded by ADR-0006; the delivery + own-bundled-React decision stands.*

**Context.** "Framework agnostic / works on any SPA" (PRD §3) conflicts with a
peer-dependency React component, which would couple to the host's React version
and CSS and exclude non-React hosts. But the tool's own UI is built in React, and
the primary v1 target (Vercel/Next.js) deserves ergonomic DX.

**Decision.** The core distribution is a **self-contained vanilla mount**:
`comments.init({ key, endpoint })` renders the widget into a **Shadow DOM** with
its own bundled React, lazy-loaded so it stays off the host's critical path. We
also ship a **thin `<CommentsLayer />` React wrapper** that just calls `init()`
in an effect, for the Next.js/Vercel path.

**Consequences.**
- CSS is isolated in both directions via Shadow DOM; no host style bleed.
- The widget carries its own React (~40–80kb), accepted as the cost of agnosticism; mitigated by lazy loading.
- Two documented entry points (vanilla + React wrapper) to maintain.
- The widget never touches the host's module/runtime state — it only speaks HTTP to the configured endpoint.
