---
name: beads-hub-closeout
description: Safely correlate and close concrete private Hub work after a pull request is merged, without exposing private identities in Git metadata.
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

The script derives the base branch only from the merged PR response and accepts
no branch or remote arguments.

1. Read the full PR URL with `gh pr view --json
   state,mergedAt,mergeCommit,baseRefName`. Require a merged state, non-empty
   merge time, a valid 40-character merge-result SHA, and a valid base branch.
   Normalize the SHA to lowercase.
2. At closeout start, require a clean checkout on that PR base branch. The
   closeout command itself does not switch branches or move `HEAD`.
3. Fetch only `refs/heads/<base>` from `origin` with `--no-tags`.
4. Confirm the current `HEAD` and PR merge commit are both in the fetched base
   branch's history (`FETCH_HEAD`).
5. Run `validate.sh --metadata-range <repository> HEAD FETCH_HEAD`.
6. Run exactly one parsed `wbd show <work-item-id> --brief --json`. Require one
   exact concrete record (`task`, `bug`, `feature`, or `chore`) with one `ctx:`
   label. A closed record is allowed for an idempotent rerun.
7. Run `wbd link <work-item-id> <full-merge-sha>`. Only after link succeeds,
   run `wbd close ... --reason "Merged and correlated" --json` when the parsed
   record was not already closed.
8. After successful correlation and closure (or an already-closed idempotent
   rerun), report `closeout complete` with the full merge SHA, public PR base
   branch, and whether the item was closed or already closed. Correlation and
   closure failures remain fail-closed; do not retry, undo, or alter Hub state.
