---
name: beads-hub-closeout
description: Safely correlate and close concrete private Hub work after a pull request is merged, without exposing private identities in Git metadata or disturbing worktrees.
---

# Private Beads Hub Closeout

Load `beads-hub` first. This skill is only the small post-merge closeout command;
do not claim, review, merge, or push.

## Interface and privacy

Run the bundled script with exactly two positional inputs:

```sh
skills/beads-hub-closeout/closeout.sh <private-work-item-id> <github-pull-request-url>
```

`<github-pull-request-url>` must be a full URL in the form
`https://github.com/<owner>/<repository>/pull/<number>`. Bare numbers and other
unqualified selectors are rejected before any GitHub, Git, or Hub command runs;
the accepted URL is passed unchanged to `gh pr view`.

The work-item ID is runtime-private. It and any `ctx:` identities must not
appear in Git metadata, fixtures, documentation, diagnostics, or the final
report. The script suppresses Hub command output and reports only the full
merge SHA, public PR base branch, and non-sensitive state.

`validate.sh` reads the persisted Hub issue prefix at runtime. Its range mode
checks the active branch, commits in `HEAD..FETCH_HEAD`, and tags on those
commits without printing a match.

## Epic dispatch

An epic is not a closeout target: do not run `closeout.sh`, or perform PR, Git,
fetch, or privacy-validation steps. For each verified delivered child, run this
direct link with its exact ID and full merge SHA from that child repository's
registered context:

```sh
wbd link <epic-id> <full-merge-sha>
```

Bounded authoritative discovery of candidate descendant IDs and relationships
is allowed when needed to identify relevant children. Associate a candidate
with this delivery only from evidence that it was actually delivered; never
guess a correlation or infer that all epic descendants were delivered. If the
evidence is ambiguous, stop without mutation. Link and close only exact IDs of
verified delivered children, never unrelated children; do not infer commit SHAs,
add an aggregation script, or add a new `wbd` feature. Close the epic only after
its relevant delivered concrete children are closed and their merge commits
are linked to it.
Concrete-item closeout behavior below is unchanged.

## Required flow

The script derives the base branch only from the merged PR response and accepts
no branch or remote arguments.

1. Read the full PR URL with `gh pr view --json
   state,mergedAt,mergeCommit,baseRefName`. Require a merged state, non-empty
   merge time, a valid 40-character merge-result SHA, and a valid base branch.
   Normalize the SHA to lowercase.
2. Require the current checkout to be clean and already on that PR base branch.
   Never find another worktree, switch branches, or update `HEAD`.
3. Fetch only `refs/heads/<base>` from `origin` with `--no-tags`.
4. Prove both `HEAD` and the merge-result SHA are ancestors of `FETCH_HEAD`.
5. Run `validate.sh --metadata-range <repository> HEAD FETCH_HEAD`.
6. Run exactly one parsed `wbd show <work-item-id> --json`. Require one exact
   concrete record (`task`, `bug`, `feature`, or `chore`) with one `ctx:` label.
   A closed record is allowed for an idempotent rerun.
7. Run `wbd link <work-item-id> <full-merge-sha>`. Only after link succeeds,
   run `wbd close ... --reason "Merged and correlated" --json` when the parsed
   record was not already closed.
8. After successful correlation and closure (or an already-closed idempotent
   rerun), report `closeout complete` with the full merge SHA, public PR base
   branch, and whether the item was closed or already closed. Correlation and
   closure failures remain fail-closed; do not retry, undo, or alter Hub state.
