# ADR-0006 — Isolation strategy: light DOM (supersedes the Shadow-DOM mechanism)

- **Date:** 2026-05-27
- **Status:** accepted — *amended by ADR-0025 (un-layered utilities)*

**Supersedes:** the Shadow-DOM isolation mechanism in ADR-0002 and the
shadow-specific integration rules in ADR-0005 (adopted stylesheet, `:host`
theming, in-shadow Radix portal redirect). The rest of those records stands.

## Context

ADR-0002 chose Shadow DOM for bulletproof isolation. Captured
production DOM from Vercel Comments (`docs/reference/vercel-widget-dom.md`) shows
they isolate in the **light DOM** instead — a root element with `all: revert` and
a Tailwind build with preflight disabled. We also adopted shadcn/Radix
(ADR-0005), whose portal/focus/aria machinery is built for the light DOM and
fights a shadow root. Shadow DOM's extra robustness mainly pays off against
pathological host CSS.

## Decision

Isolate via the **light DOM**:
- A single injected root host element with **`all: revert`** to neutralize inherited host styles.
- **Tailwind with preflight disabled** and a **scoped class prefix** so our utilities don't leak onto the host.
- A single high-z-index **`data-portal-container`** (plus a toasts container) inside the host for Radix portals / menus / toasts.

## Consequences

- Native fit for shadcn/Radix; no adopted-stylesheet or `:host` plumbing; simpler fonts and element measurement.
- Isolation is **not bulletproof** — host rules with high specificity, `!important`, or tag selectors can leak in. Mitigations: `all: revert` + no-preflight + prefix scoping. Revisit Shadow DOM only if a real host breaks us.
- Everything else in §2 (own bundled React, single injected host, overlay + chrome layers, positioning engine) is unchanged.
