# ADR-0005 — Widget UI stack: shadcn/ui (Radix + Tailwind) inside the Shadow DOM

- **Date:** 2026-05-27
- **Status:** accepted — *shadow-specific integration rules superseded by ADR-0006; the shadcn/Radix component choice itself stands.*

**Context.** The widget needs accessible, polished UI (popovers, dialogs,
dropdowns, tooltips) built quickly, all rendered inside the Shadow DOM so host
styles can't bleed in or out. The widget already bundles its own React.

**Decision.** Use **shadcn/ui** components (Radix primitives + Tailwind) inside
`@comments/client`, bundled with the widget. Integration rules to keep isolation
intact:
- Tailwind's generated stylesheet is **adopted into the shadow root** (constructable stylesheet), never injected at document `:root`.
- shadcn theme CSS variables are declared on **`:host`**, not `:root`.
- Every Radix **`Portal` is given a `container`** that lives inside the shadow root (Radix defaults to `document.body`, which would escape isolation and break theming/events).
- Target **Tailwind v4** (CSS-first config) for the cleanest shadow scoping.

**Consequences.**
- Fast, accessible UI; no host framework/CSS dependency (agnostic goal preserved).
- Radix + purged Tailwind CSS ship inside the widget bundle; mitigated by Tailwind purge + lazy loading.
- The portal-container wiring must be centralized (one provider) so every overlay component inherits it; getting it wrong is a class of subtle bugs.
