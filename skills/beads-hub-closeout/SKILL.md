---
name: beads-hub-closeout
description: Safely correlate and close concrete private Hub work after a merged PR or accepted integration-branch commit, without exposing private identities in Git metadata or disturbing worktrees.
---

# Private Beads Hub Closeout

Load `beads-hub` first. This skill closes concrete work only; do not claim,
review, merge, push, or dispose of worker environments.

## Interface and privacy

Use either the existing merged-PR form:

```sh
skills/beads-hub-closeout/closeout.sh <private-item-id> <github-pull-request-url>
```

or the accepted integration-commit form:

```sh
skills/beads-hub-closeout/closeout.sh <private-item-id> --commit <full-integration-sha> <recorded-reference-branch>
```

For the PR form, the full GitHub URL is passed unchanged to `gh pr view`; the
script fetches and verifies the merged result on the PR base as before. For the
commit form, run from a clean checkout already on the recorded local reference
branch. The script verifies the exact full commit is reachable from that
branch; it does not fetch or require a push, and it uses the supplied commit
rather than the branch tip.

The work-item ID is runtime-private. It and any `ctx:` identities must not
appear in Git metadata, fixtures, documentation, diagnostics, or the final
report. Hub output is suppressed; success reports only the selected full commit
or merge SHA, public branch, and non-sensitive state.

`validate.sh` reads the persisted Hub issue prefix at runtime. Metadata
validation checks the active branch and the selected commit's message and tags
without printing a match.

## Epic dispatch

An epic is not a concrete-item closeout target: do not run `closeout.sh` or
perform PR, Git, fetch, or privacy-validation steps for it. Use bounded
authoritative Hub reads to recover candidate descendant IDs and relationships;
link only children whose actual delivery is evidenced. Never guess IDs,
relationships, delivery correlations, or merge SHAs, and do not presume every
descendant was delivered. If delivery is unclear, stop without
mutation. For each relevant verified merge, separately link the epic ID from
the child's registered repository context:

```sh
wbd link <epic-id> <full-merge-sha>
```

Close only exact relevant children verified as delivered, never unrelated ones.
Close the epic only after those children are closed and their merge commits
linked to it.

## Concrete-item closeout

Both variants require a clean checkout on the designated reference branch, run
Git metadata privacy validation, and perform exactly one parsed
`wbd show <private-item-id> --brief --json`. Require one exact concrete record (`task`,
`bug`, `feature`, or `chore`) with one `ctx:` label. A closed record is allowed
for an idempotent rerun.

The PR form retains its existing merged-PR verification:

1. Read the full PR URL with `gh pr view --json state,mergedAt,mergeCommit,baseRefName`. Require a merged state, non-empty merge time, a valid 40-character merge-result SHA, and a valid base branch; normalize the SHA to lowercase.
2. Require a clean checkout on the PR base branch, fetch only `refs/heads/<base>` from `origin` with `--no-tags`, and confirm `HEAD` and the merge-result SHA are ancestors of `FETCH_HEAD`.
3. Run `validate.sh --metadata-range <repository> HEAD FETCH_HEAD` and correlate the merge-result SHA.

The commit form requires the supplied full SHA to name an available non-root
commit in the recorded local reference branch's history. The checked-out branch
must match, but may be ahead of the selected commit. It does not fetch or change
refs, and validates metadata on the selected commit itself.

After delivery and privacy checks, run `wbd link` for the selected SHA. Only
when linking succeeds, close an item not already closed. Failures remain
fail-closed: do not retry, undo, or alter Hub state.
