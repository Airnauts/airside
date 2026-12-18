# ADR-0031 — Server owns the thread deep-link

**Date:** 2026-06-08. **Status:** accepted.

**Context.** The thread deep-link (`pageUrl?comments-thread=<id>`) is a contract between the
widget (reads the param to focus a thread) and notifiers (write it). The Slack notifier
re-declared its own `DEFAULT_THREAD_PARAM` and `threadParam` option, duplicating the client's
constant with nothing enforcing they match; each new channel would copy it again.

**Decision.** Move `DEFAULT_THREAD_PARAM` and `threadLink()` into `@airnauts/comments-core` as the
single source of truth. `createCommentsServer` gains an optional `threadParam` (default from core),
carried on `Ctx`; `buildNotificationEvent` builds the full link once and adds `threadUrl` to
`NotificationEvent`. Notifiers read `event.threadUrl` and never construct links. The widget and
server defaults both come from the core constant, so the zero-config case agrees automatically.

**Consequences.** Removing `threadParam` from `SlackNotifierOptions` is breaking (pre-1.0 → minor).
`NotificationEvent` carries one more field. A host that renames the param sets it in two places
(widget + server), never per-notifier. Supersedes the per-notifier link handling introduced in
ADR-0029.
