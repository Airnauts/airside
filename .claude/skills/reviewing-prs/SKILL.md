---
name: reviewing-prs
description: Use when reviewing an Airnauts/airside pull request before it is marked ready or merged — asked to "review PR #N", "run our review process", or finishing your own PR. Spawns the airside-reviewer subagent, posts its findings on the PR, fixes critical/high findings, and gates on CI.
---

# Reviewing PRs

The project's review process for a pull request. Run it on every PR before it is marked ready
(your own included), and again after any push that changes code.

## 1. Review the head

1. Read the PR's head: `gh api repos/Airnauts/airside/pulls/<n> --jq '{sha:.head.sha,ref:.head.ref,draft}'`.
2. Spawn the **`airside-reviewer`** subagent (read-only, no worktree) with `PR_NUMBER`,
   `HEAD_SHA`, `BRANCH`, and `ISSUE` if the PR closes one. It returns a JSON block of findings,
   each with a `severity` of `critical`, `high`, `medium` or `low`.
3. **Post every finding on the PR** as one top-level comment, keyed by the reviewed sha so a
   re-run doesn't post it twice. Skip if a PR comment already contains the marker
   (`gh api "repos/Airnauts/airside/issues/<n>/comments?per_page=100" --jq '.[].body' | grep -q 'airside-review-report:<HEAD_SHA>'`):

   ```markdown
   <!-- airside-review-report:<HEAD_SHA> -->
   **Review** — `<HEAD_SHA:0:7>` · <N> finding(s)

   | Sev | Location | Finding |
   |-----|----------|---------|
   | 🟠 high | `path:line` | title — note |
   ```

   Severity icons: 🔴 critical, 🟠 high, 🟡 medium, ⚪ low. A clean review still posts one line:
   `✅ review clean — <HEAD_SHA:0:7>`. Post with
   `gh api repos/Airnauts/airside/issues/<n>/comments -F body=@<file>`.

## 2. Fix the highs

- **Any `critical`/`high`** → fix them on the PR branch, building the airside way: TDD for
  backend packages (AGENTS.md), a changeset when a publishable package changes
  (`writing-changesets`), `pnpm lint` and the affected tests green. Push (never force-push), then
  go back to step 1 for the new head.
- Stop after **3** fix rounds that still leave highs, and hand the remaining highs to the owner
  instead of looping.
- `medium`/`low` are for the owner to weigh; fix them when cheap and clearly right, otherwise
  leave them in the report.

## 3. Gate on CI, then mark ready

The reviewer reads the diff, not CI. Once the latest head reviews with no highs:

```bash
gh api repos/Airnauts/airside/commits/<HEAD_SHA>/check-runs \
  --jq '.check_runs[] | .name + " " + .status + " " + (.conclusion // "")'
```

- Any **failure** → don't mark ready. Find the cause; if it is the PR's, fix it and re-review. If
  it isn't (e.g. main is red too), tell the owner.
- Any check **still running** → wait for it.
- All passed/skipped (or no checks at all) → mark the PR ready: `gh pr ready <n>`. Where `gh pr`
  is unavailable, use GraphQL with the PR's `node_id` (`gh api repos/Airnauts/airside/pulls/<n> --jq .node_id`):
  `gh api graphql -f query='mutation($id:ID!){markPullRequestReadyForReview(input:{pullRequestId:$id}){pullRequest{isDraft}}}' -f id=<node_id>`.
  Merging stays with the owner: merging to `main` publishes to npm.
