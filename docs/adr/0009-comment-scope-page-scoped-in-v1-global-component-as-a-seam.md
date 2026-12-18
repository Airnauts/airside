# ADR-0009 — Comment scope: page-scoped in v1, global/component as a seam

- **Date:** 2026-05-27
- **Status:** accepted

**Context.** A comment on a site-wide element (header/nav/footer) raises whether
the thread should follow that component across pages. Cross-page matching adds
ambiguity (the same selector matches on many pages) and per-page anchor-state
complexity. PRD §6.2 says each pin "records the page URL it was created on."

**Decision.** v1 is **page-scoped**: a thread is bound to its `pageKey`, and
on-page load fetches only the current page's threads — so **no cross-page
matching ever runs**. Keep **`scope` (page | global) and a nullable `pageKey`**
in the schema as a seam so global/component threads can ship post-v1 without
migration. The configurable `pageKey: (url) => string` is an escape hatch to
collapse several routes into one key. Same-page duplicate elements (e.g. repeated
cards) are disambiguated by scored re-match (sibling index, ancestor trail, text
snippet, click offset), not by scoping.

**Consequences.**
- Predictable, no accidental cross-page leakage; re-match cost stays bounded to one page.
- Shared-element feedback must be repeated per page in v1 (accepted trade-off).
- Global/component scope is a clean post-v1 addition behind the existing seam.
