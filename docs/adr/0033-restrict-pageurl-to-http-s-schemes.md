# ADR-0033 — Restrict `pageUrl` to http(s) schemes

**Date:** 2026-06-09. **Status:** accepted.

**Context.** `pageUrl` was validated with a bare `z.url()`, which accepts any scheme parseable by
`URL` — including `javascript:` and `data:`. The server builds the thread deep-link (`threadUrl`,
ADR-0031) from `pageUrl`, and notifiers render it into an email `href` and Slack markdown. An
active scheme stored as `pageUrl` would therefore flow into a clickable link, and the email's
attribute-escaping prevents markup breakout but not a `javascript:`/`data:` URL itself.

**Decision.** Introduce a shared `HttpUrl = z.url({ protocol: /^https?$/ })` in core and use it for
`pageUrl` on both the `CreateThreadBody` request (the ingestion boundary) and the `Thread` schema.
Non-http(s) schemes are rejected at validation. The schema stays inline (no named component) so the
wire contract still emits a plain URL string.

**Consequences.** Browser hosts are unaffected — `window.location.href` is always http(s). A host
embedding the widget on a non-http(s) origin (e.g. a `file://` page) can no longer create threads;
this is an accepted trade-off for closing the active-scheme vector at the source rather than
per-notifier. Pre-1.0 `minor` bump on core. Attachment URLs are unchanged (server-generated).
