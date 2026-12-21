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

- /push used to run wholly in a forked subtask (`context: fork`). A subtask can't be
  relied on to see the whole conversation: a forked /merge run quoted part of it, but how
  much it gets hasn't been checked. So the main session now passes the decisions on.
  Example: a previous push missed two late items in a plan file, possibly for this reason.
- /push spawns a general-purpose agent rather than a fork, because a fork always runs
  on the parent's model.
- All uncommitted work except synced/ goes on this branch and is pushed.

## Verification

- The YAML headers of push and merge parsed successfully.
- This push is the first real run of the new /push.
- The new /merge has run once, on this repo. It stopped correctly at uncommitted changes
  and landed nothing. It has not completed a merge yet.

## Open (not confirmed)

- Whether /merge should stay on Sonnet or use the main session's model.
- Whether to add a .gitignore for synced/. For now it is ignored on one machine only,
  through .git/info/exclude.
