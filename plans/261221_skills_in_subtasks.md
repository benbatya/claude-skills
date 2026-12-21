# 261221_skills_in_subtasks

Make the git skills (/change, /push, /merge, /show_branches, /git_merge_main) do their
heavy work in subtasks, and replace /rebase with a merge-based skill.

## Changes

- **push**: now two steps. The main session lists the conversation's decisions, then a
  Sonnet subtask (a general-purpose agent, not a fork) updates the plan file, commits
  and pushes. The main session then checks the result. Unconfirmed suggestions are kept
  apart so they are never recorded as decisions.
- **merge**: runs in a forked Sonnet subtask. It cannot ask questions, so it stops and
  reports, and the user re-runs it with an answer. If the session is not in a git repo
  and no path is given, it stops instead of guessing, because a merge can't be undone.
  Its hand-offs to /rebase now point to /git_merge_main.
- **change**: commits leftover work on the current branch (explicit paths, no secrets)
  before moving to main, instead of refusing on a dirty tree. The work itself starts in
  a subtask: clarifying questions first, then generation.
- **git_merge_main** (new): merges the latest main into the current branch in a subtask.
  Merge commit only, never a rebase. The skill says the user prefers merging main in
  over rebasing.
- **show_branches** (new): read-only table of local branches, in a Sonnet subtask.
- **rebase** (deleted): replaced by git_merge_main. The reason is not recorded here
  beyond that stated preference.
- **synced/** is left uncommitted: it holds copies of Claude's own skills managed by the
  app.

## Decisions and reasons

- /push used to run wholly in a forked subtask (`context: fork`), which, as far as we
  know, starts without the conversation, so it could not record decisions made there.
  Example: a previous push probably missed two late items in a plan file.
- /push spawns a general-purpose agent rather than a fork, because a fork always runs
  on the parent's model.
- All uncommitted work except synced/ goes on this branch and is pushed.

## Verification

- The YAML headers of push and merge parsed successfully.
- This push is the first real run of the new /push.
- The new /merge has not been run.

## Open (not confirmed)

- Whether /merge should stay on Sonnet or use the main session's model.
- How to keep synced/ out of git permanently (for example a .gitignore).
