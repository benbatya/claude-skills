---
name: show_branches
description: Display all local git branches in the current repo as a table of branch name, status, parent branch and last commit, done in a Sonnet subtask. Read-only. Use when the user says "/show_branches", "list branches", "show my local branches", or "what branches do I have".
context: fork
agent: general-purpose
model: sonnet
allowed-tools: Bash(git:*), Bash(gh pr list:*)
---

# Display all local git branches (read-only)

Report the repo's local branches in one compact table. This skill **only reads**:
never checkout, commit, fetch, pull, push, rebase, delete or otherwise change
anything.

## Steps

1. Confirm this is a git repo and note the current branch:
   ```bash
   git rev-parse --show-toplevel
   git rev-parse --abbrev-ref HEAD
   ```
   If it isn't a repo, say so and stop.

2. List every local branch with its upstream and tracking state, most recently
   committed first:
   ```bash
   git for-each-ref --sort=-committerdate refs/heads/ \
     --format='%(refname:short)|%(upstream:short)|%(upstream:track)|%(objectname:short)|%(contents:subject)'
   ```

3. Find which branches are already merged into `main` (use `master` if there is
   no `main`):
   ```bash
   git branch --merged main --format='%(refname:short)'
   ```

4. Get the PRs for these branches from GitHub:
   ```bash
   gh pr list --state all --limit 200 --json number,headRefName,state,isDraft
   ```
   Match each branch to PRs by `headRefName`; this is used only for the
   **Status** column, to catch squash-merged and closed branches. If several
   match, use the open one, else the most recent (highest number). If `gh` is
   missing, not authenticated or the repo has no GitHub remote, skip it.

5. Work out stacking: for each non-main branch, its **parent** is the other
   local branch whose tip is the nearest ancestor of it (closest by
   `git rev-list --count <candidate>..<branch>`, among candidates where
   `git merge-base --is-ancestor <candidate> <branch>` succeeds and the
   candidate isn't the branch itself). If the nearest ancestor is `main`, or
   there is none, the parent is `main`.

## Output

One Markdown table with exactly these columns, the current branch marked by a
trailing ` *` on its name:

| Branch | Status | Parent | Last commit |
|---|---|---|---|

- **Branch:** the branch name in backticks.
- **Status:** the first of these that applies, plus `, ahead N` / `, behind N`
  from the tracking state where relevant:
  - `merged` — listed in step 3, or its PR state is `MERGED` (squash merges);
  - `PR closed` — its PR state is `CLOSED`;
  - `upstream gone` — tracking state is `[gone]`;
  - `not pushed` — no upstream;
  - `unpushed` — ahead of upstream (shown as `unpushed, ahead N`);
  - `behind` — only behind upstream;
  - `in sync` — matches its upstream.
  `main` gets `in sync` / `ahead N` / `behind N` against its upstream.
- **Parent:** from step 5; `—` for `main`.
- **Last commit:** short hash plus subject, with the subject truncated to 40
  characters and ending in `…` when cut, with characters such as `&` written as-is (never
  HTML-escaped as `&amp;`), e.g. `d6cf480 Add sensitive facts, legal constants and…`.

After the table, one line at most: the number of branches and any that stand
out (unpushed, upstream gone, merged and safe to delete). No other commentary.
