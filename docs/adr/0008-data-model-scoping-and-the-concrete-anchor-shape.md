# ADR-0008 — Data model, scoping, and the concrete anchor shape

- **Date:** 2026-05-27
- **Status:** accepted

**Context.** With MongoDB chosen (ADR-0003) and anchoring decided (ADR-0004), we
need a concrete document model, a scoping/identity rule, and a page-identity key
for the cross-page panel (PRD §6.6). The real Vercel mutation payloads
(`docs/reference/vercel-comments-payloads.md`) inform the shapes.

**Decision.**

*Scope & security.* A thread is scoped by **`projectId` (+ optional `env`)**,
resolved from the **secret key**. The key is a **bearer capability token, not user
auth** — one shared secret per mount, sent as a **request header** (never the
query string), validated server-side, and paired with a configurable **origin
allowlist**. v1 = one project per mount.

*Page identity.* Threads key on **`pageKey`**, default `origin + pathname`
(trailing-slash normalized, hash dropped, query excluded), **overridable via
`pageKey: (url) => string`** shared by client and server.

*Collections.* `threads` with **embedded `comments`** (single fetch, atomic;
**soft cap ~100**, panel paginates, documented path to split into its own
collection if ever needed); a lightweight `authors` collection keyed
`(projectId, email)` for future-notification identity. Indexes:
`(projectId, pageKey)`, `(projectId, updatedAt desc)`, `(projectId, status)`.

*Anchor shape (refines ADR-0004, no reversal).* There is **no `type`
discriminator**. Every anchor carries a **base element anchor — always**: dual
`selectors` (structural + class, ≈ Vercel `nodeId`), a `signals` bag (tag, role,
text snippet, classes, sibling index, ancestor trail), and an `offset {fx,fy}`.
A text comment **adds an optional `selection`** (start/end container selectors +
text-node index + offsets + `quote`/`prefix`/`suffix`). Re-match re-finds the
base element first; a lost selection **degrades to the element pin
(`selectionLost`)** rather than orphaning. `anchorState` ∈ {anchored, orphaned};
`status` ∈ {open, resolved} is an independent axis. Every anchor carries a
`schemaVersion`.

**Consequences.**
- Document model maps cleanly to threads/replies/anchors; embedding keeps reads atomic at the cost of the soft cap.
- Text-range comments degrade gracefully, improving resilience over a positional-only range.
- `pageKey` configurability prevents SPA query/hash routers from mis-splitting or merging threads.
- `schemaVersion` lets the fingerprint shape evolve without breaking old threads.
- The capability-token + origin-allowlist model is explicitly not authentication; real identity/roles remain post-v1 (PRD §2).

**Addendum (2026-05-28, M2b).** `Signals` grows by one optional field, `stableAttrs?: Record<string, string>`, so the §7 scoring weight of +0.40 ("stable attr exact") rides on a real signal rather than being parsed back out of the selector tuple. The change is additive: old anchors without `stableAttrs` simply contribute 0 on that axis. No `ANCHOR_SCHEMA_VERSION` bump (no live data; the parser is already forward-compatible). If the M2b calibration loop ever shifts the §7 default weights or thresholds, that warrants a second addendum recording the corpus evidence.
