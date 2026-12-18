# ADR-0050 — Retire the `airside-agent` orchestrator; keep the reviewer as a review skill

- **Date:** 2026-12-18
- **Status:** accepted (supersedes [ADR-0042](0042-autonomous-issuepr-automation-as-a-local-loop-skill.md) and [ADR-0043](0043-airside-agent-slice-5-ci-green-gate-before-ready-drop.md))

## Context

ADR-0042 introduced `airside-agent`, a local `/loop` skill that polled `agent`-labelled GitHub
issues and drove each one issue → branch → draft PR → automated review → auto-fix → ready, with
triage, spec, builder, fixer and reviewer subagents. ADR-0043 added a CI-green gate before ready.

Development has since moved to supervised Claude project threads: each task gets its own thread
that branches, builds, runs the review and opens a PR, and the owner steers and approves each
step there. That covers what the orchestrator did, without the polling loop, the GitHub
state-comment machinery, or the stale `agent/issue-*` branches it left behind. The open work to
make the orchestrator repo-independent (#63, PR #73) and to rename it (#72) was therefore no
longer worth doing.

The part that still earns its place is the **reviewer**: a read-only subagent with a fixed
severity enum and the project rules it checks (changesets, TDD, no tests weakened to go green),
plus the gate that a PR is only marked ready once it reviews free of high findings and CI is green.

## Decision

- Remove the orchestrator: the `airside-agent` skill and the triage, spec-author, spec-reviser,
  builder and fixer subagents.
- Keep `airside-reviewer` as a standalone subagent, driven by a new `reviewing-prs` skill:
  review the PR head, post every finding as a sha-keyed PR comment, fix critical/high findings
  (at most three rounds before handing back to the owner), gate on CI, then mark ready. Merging
  stays with the owner.
- Close #63, #72 and PR #73 as not planned.

## Consequences

- No unattended issue → PR automation. If it is wanted again (e.g. on a schedule), it should be
  a new decision built on the threads workflow rather than a revival of the polling loop.
- The `agent` and `state:*` issue labels no longer drive anything; they can be deleted at leisure.
- The `WorktreeCreate` hook stays: it serves any worktree, not just the orchestrator's.
