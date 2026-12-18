# ADR-0004 — Anchoring: composite fingerprint + scored re-match, element & text-range

- **Date:** 2026-05-27
- **Status:** accepted

**Context.** Resilient re-anchoring across builds is the core value (PRD §6.2,
§7). A single CSS selector is too brittle; relying solely on stable attributes
degrades silently when the app isn't instrumented. The reference UI also anchors
to **text selections** (quoted in the thread), not just clicked elements.

**Decision.** Anchors store a **composite fingerprint** of the target element —
stable attrs (if any), tag, role, text snippet, class tokens, sibling index, and
a short ancestor-landmark trail — and are re-found by **best-match scoring**
against those signals, not by one selector. Two anchor types share that base:

- **Element/point anchor:** adds a normalized offset `(fx, fy)` within the element's box; renders a pin dot.
- **Text-range anchor:** adds a W3C-Web-Annotation-style **quote + prefix/suffix** context plus a start/end position hint; re-found by locating the quote inside the re-anchored container, then re-highlighted.

**Re-match flow (on load, per thread on the page):** fast path (stored
selector/attrs resolve to one agreeing element) → scored candidate search
(weights: stable-attr > text > role > class > structure) → best ≥ threshold
re-anchors (and refreshes the fingerprint) → nothing above threshold, ambiguous
tie, or text quote not found ⇒ **"orphaned / needs review"**, surfaced in the
panel.

**Consequences.**
- More logic to design and test than a single selector; needs a tunable scoring/threshold policy (anchoring fidelity remains an open question per PRD §9).
- Both anchor types persist in one anchor schema, differentiated by a `type` field.
- Capture context (viewport size, user agent) is stored to aid re-anchoring and reproduction.
- Threshold tuning is a deliberate post-v1 calibration target against real dynamic DOMs.
