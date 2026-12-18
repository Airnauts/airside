# Architecture Decision Records

Index only — each record lives in `docs/adr/NNNN-slug.md`. Newest last; add a decision as a new file plus one row here. To reverse a decision, add a new record that supersedes the old one rather than editing history.

ADR-0048 is reserved for the page-level comments decision in PR #70.

| ADR | Date | Status | Decision |
|---|---|---|---|
| [ADR-0001](docs/adr/0001-deployment-topology-library-first-hosted-ready.md) | 2026-05-27 | accepted | Deployment topology: library-first, hosted-ready |
| [ADR-0002](docs/adr/0002-widget-delivery-self-contained-engine-thin-react-wrapper.md) | 2026-05-27 | accepted, partly superseded by ADR-0006 | Widget delivery: self-contained engine + thin React wrapper |
| [ADR-0003](docs/adr/0003-adapter-scope-for-v1-seams-everywhere-minimal-concretes.md) | 2026-05-27 | accepted | Adapter scope for v1: seams everywhere, minimal concretes, MongoDB |
| [ADR-0004](docs/adr/0004-anchoring-composite-fingerprint-scored-re-match-element-text.md) | 2026-05-27 | accepted | Anchoring: composite fingerprint + scored re-match, element & text-range |
| [ADR-0005](docs/adr/0005-widget-ui-stack-shadcn-ui-radix-tailwind-inside-the-shadow.md) | 2026-05-27 | accepted, partly superseded by ADR-0006 | Widget UI stack: shadcn/ui (Radix + Tailwind) inside the Shadow DOM |
| [ADR-0006](docs/adr/0006-isolation-strategy-light-dom-supersedes-the-shadow-dom.md) | 2026-05-27 | accepted | Isolation strategy: light DOM (supersedes the Shadow-DOM mechanism) |
| [ADR-0007](docs/adr/0007-api-documentation-zod-first-generated-openapi.md) | 2026-05-27 | accepted | API documentation: zod-first, generated OpenAPI |
| [ADR-0008](docs/adr/0008-data-model-scoping-and-the-concrete-anchor-shape.md) | 2026-05-27 | accepted | Data model, scoping, and the concrete anchor shape |
| [ADR-0009](docs/adr/0009-comment-scope-page-scoped-in-v1-global-component-as-a-seam.md) | 2026-05-27 | accepted | Comment scope: page-scoped in v1, global/component as a seam |
| [ADR-0010](docs/adr/0010-backend-built-test-first-tdd.md) | 2026-05-27 | accepted | Backend built test-first (TDD) |
| [ADR-0011](docs/adr/0011-monorepo-tooling-stack.md) | 2026-05-27 | accepted | Monorepo tooling stack |
| [ADR-0012](docs/adr/0012-contract-source-of-truth-zod-4-operation-table-openapi-via.md) | 2026-05-27 | accepted | Contract source of truth: Zod 4 + operation table, OpenAPI via zod-openapi |
| [ADR-0013](docs/adr/0013-m3-dispatcher-pattern-shared-adapter-contract-package.md) | 2026-05-28 | accepted | M3 dispatcher pattern + shared adapter contract package |
| [ADR-0014](docs/adr/0014-widget-runtime-delivery-bundled-react-widget-peer-react.md) | 2026-05-29 | accepted | Widget runtime delivery: bundled-React widget + peer-React wrapper, Tailwind precompiled to a string |
| [ADR-0015](docs/adr/0015-m4-deployment-glue-next-js-path-mapping-v1-openapi-delivery.md) | 2026-05-29 | accepted, partly superseded by ADR-0036 | M4 deployment glue: Next.js path mapping & v1 OpenAPI delivery |
| [ADR-0016](docs/adr/0016-exclude-the-typescript-tsbuildinfo-from-turborepo-s-cached.md) | 2026-06-01 | accepted | Exclude the TypeScript `.tsbuildinfo` from Turborepo's cached build outputs |
| [ADR-0017](docs/adr/0017-same-origin-origin-policy-allow-absent-origin-reject-only.md) | 2026-06-01 | accepted | Same-origin Origin policy: allow absent Origin, reject only present-and-disallowed |
| [ADR-0018](docs/adr/0018-persist-the-activation-key-and-strip-the-url-param-after.md) | 2026-06-01 | accepted | Persist the activation key and strip the URL param after first activation |
| [ADR-0019](docs/adr/0019-clean-the-whole-dist-before-each-build-so-tsc-always-re.md) | 2026-06-01 | superseded by ADR-0023 | Clean the whole `dist` before each build so `tsc` always re-emits declarations |
| [ADR-0020](docs/adr/0020-publish-the-packages-to-npm-under-the-airnauts-scope-mit.md) | 2026-06-01 | accepted, partly superseded by ADR-0038 | Publish the packages to npm under the `@airnauts` scope (MIT), released with Changesets |
| [ADR-0021](docs/adr/0021-uniform-adapter-construction-one-factory-per-adapter-the.md) | 2026-06-02 | accepted | Uniform adapter construction: one factory per adapter + the `lazyRepository` primitive; in-memory extracted to its own package |
| [ADR-0022](docs/adr/0022-next-js-integration-package-airnauts-comments-next.md) | 2026-06-02 | accepted, partly superseded by ADR-0036 | Next.js integration package (`@airnauts/comments-next`) |
| [ADR-0023](docs/adr/0023-force-declaration-emit-with-tsc-build-force-tsup-clean-does.md) | 2026-06-02 | accepted | Force declaration emit with `tsc --build --force` (tsup `clean` does not delete `.tsbuildinfo`) |
| [ADR-0024](docs/adr/0024-complete-two-step-attachment-uploads-persist-attachment.md) | 2026-06-02 | accepted | Complete two-step attachment uploads: persist attachment metadata in the repository and resolve `attachmentIds` server-side; allow image-only comments |
| [ADR-0025](docs/adr/0025-emit-the-widget-s-utilities-un-layered-so-a-host-s-reset-can.md) | 2026-06-03 | accepted | Emit the widget's utilities un-layered so a host's reset can't override them (amends ADR-0006) |
| [ADR-0026](docs/adr/0026-verification-milestone-playwright-e2e-chromium-hermetic.md) | 2026-06-03 | accepted | Verification milestone: Playwright e2e (Chromium, hermetic) + publish-on-green-main (Changesets); drive the widget via user-facing locators |
| [ADR-0027](docs/adr/0027-route-level-disabled-flag-on-createcommentsroute.md) | 2026-06-03 | accepted | Route-level `disabled` flag on `createCommentsRoute` |
| [ADR-0028](docs/adr/0028-explicit-token-for-vercelblobstorage-no-ambient-env-read.md) | 2026-06-03 | accepted | Explicit `token` for `vercelBlobStorage` (no ambient env read) |
| [ADR-0029](docs/adr/0029-notification-seam-slack-notifier.md) | 2026-06-03 | accepted | Notification seam + Slack notifier |
| [ADR-0030](docs/adr/0030-threadlistitem-carries-a-rootcomment-preview.md) | 2026-06-03 | accepted | ThreadListItem carries a rootComment preview |
| [ADR-0031](docs/adr/0031-server-owns-the-thread-deep-link.md) | 2026-06-08 | accepted | Server owns the thread deep-link |
| [ADR-0032](docs/adr/0032-email-notifier-with-a-pluggable-transport-port.md) | 2026-06-08 | accepted | Email notifier with a pluggable transport port |
| [ADR-0033](docs/adr/0033-restrict-pageurl-to-http-s-schemes.md) | 2026-06-09 | accepted | Restrict `pageUrl` to http(s) schemes |
| [ADR-0034](docs/adr/0034-server-extension-capability-model-notifications-thread.md) | 2026-06-09 | accepted | Server extension capability model (notifications + thread actions) |
| [ADR-0035](docs/adr/0035-postgresql-repository-adapter.md) | 2026-06-08 | accepted, partly superseded by ADR-0039 | PostgreSQL repository adapter |
| [ADR-0036](docs/adr/0036-relocate-next-js-adapters-into-comments-next-comments-server.md) | 2026-06-15 | accepted | Relocate Next.js adapters into `comments-next`; `comments-server` exposes a generic Node bridge |
| [ADR-0037](docs/adr/0037-unify-adapter-and-extension-factory-names.md) | 2026-06-15 | accepted | Unify adapter and extension factory names |
| [ADR-0038](docs/adr/0038-rebrand-comments-airside.md) | 2026-06-16 | accepted, partly superseded by ADR-0039 | Rebrand `comments` → `airside` |
| [ADR-0039](docs/adr/0039-brand-and-unify-the-persistence-storage-identifiers.md) | 2026-06-16 | accepted | Brand and unify the persistence storage identifiers |
| [ADR-0040](docs/adr/0040-extract-the-react-mount-into-airnauts-airside-integration.md) | 2026-06-16 | accepted | Extract the React mount into `@airnauts/airside-integration-react` |
| [ADR-0041](docs/adr/0041-tag-each-release-with-a-single-vx-y-z-cut-in-ci-on-publish.md) | 2026-06-18 | accepted | Tag each release with a single `vX.Y.Z`, cut in CI on publish |
| [ADR-0042](docs/adr/0042-autonomous-issuepr-automation-as-a-local-loop-skill.md) | 2026-06-18 | superseded by ADR-0050 | Autonomous issue→PR automation as a local `/loop` skill |
| [ADR-0043](docs/adr/0043-airside-agent-slice-5-ci-green-gate-before-ready-drop.md) | 2026-06-18 | superseded by ADR-0050 | airside-agent Slice 5: CI-green gate before ready; drop PROGRESS.md |
| [ADR-0044](docs/adr/0044-deletethread-on-the-repository-contract-hard-delete-no-blob.md) | 2026-06-18 | accepted | `deleteThread` on the repository contract: hard delete, no blob cleanup, key-holder authz |
| [ADR-0045](docs/adr/0045-amazon-s3-cloudflare-r2-storage-adapter.md) | 2026-06-18 | accepted | Amazon S3 / Cloudflare R2 storage adapter |
| [ADR-0046](docs/adr/0046-client-settings-persisted-through-a-single-read-once-store.md) | 2026-06-18 | accepted | Client settings persisted through a single read-once store with typed accessors |
| [ADR-0047](docs/adr/0047-colocate-each-setting-s-config-with-its-domain-module-the.md) | 2026-06-29 | accepted | Colocate each setting's config with its domain module; the store is a generic registry |
| [ADR-0049](docs/adr/0049-github-issues-thread-action-target-token-auth-fetch-not.md) | 2026-06-19 | accepted | GitHub Issues thread-action target: token auth + `fetch`, not Octokit |
| [ADR-0050](docs/adr/0050-retire-the-airside-agent-orchestrator-keep-the-reviewer.md) | 2026-12-18 | accepted | Retire the `airside-agent` orchestrator; keep the reviewer as a review skill |
