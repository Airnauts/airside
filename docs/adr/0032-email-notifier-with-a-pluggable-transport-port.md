# ADR-0032 — Email notifier with a pluggable transport port

**Date:** 2026-06-08. **Status:** accepted.

**Context.** Email is the second notification channel (after Slack, ADR-0029). Unlike a Slack
webhook (one channel baked into the URL), email is per-recipient, and hosts run on different
providers and runtimes (Node servers vs. serverless/edge). A static recipient list was considered
but rejected: the value of email is keeping a thread's participants in the loop as it grows, and a
hand-maintained list neither targets the right people nor scales per thread.

**Decision.** Ship `@airnauts/comments-notifier-email`: `emailNotifier({ transport, from, … })`
implements the `Notifier` port and delegates delivery to an injected `EmailTransport` port. Two
built-in transports as subpath exports — `/smtp` (nodemailer, optional peer dep) and `/resend`
(fetch) — keep the package root dependency-free; any provider can be added by implementing the
port. **Recipients are the thread's participants**: the server derives `event.participants` (the
thread's distinct comment authors, minus the event's own author) in `buildNotificationEvent`, and
the notifier sends to that list (single → `to`; multiple → `bcc` for privacy; empty → no send).
Bodies are HTML + plain-text multipart with HTML-escaped user content, a minimal HTML document
shell, and CR/LF folded out of the subject to block header injection.

**Consequences.** A `thread.created` event has only its author as a participant, so after the
self-exclusion **a brand-new thread emails nobody** — notifications begin once a thread has a
reply. The "alert a fixed team about every new thread" use case is intentionally not served here;
a host wanting that supplies its own `Notifier` (or Slack). Deriving participants is free — the
use-case already loaded the thread. `nodemailer` is CJS/Node-only — the SMTP transport will not run
on edge; Resend will. Under ADR-0029 (dispatch awaited in-request to survive serverless freeze) the
SMTP handshake adds more comment-POST latency than the HTTP channels, so the SMTP transport caps
connection/greeting/socket at a 10 s default. Mention events and host-overridable templates remain
deferred; the ports accommodate them later with no core change.
