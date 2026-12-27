---
name: change
description: Start a fresh change from the latest main. Commit any uncommitted work on the current branch, switch to main, fast-forward it to the upstream remote, create a new branch named YYMMDD_<description> derived from the request, seed a plans/<branch_name>.md capturing the intended change, then begin the work in a subtask (clarifying questions first, then generation) from the prompt that followed the invocation. Use when the user says "/change ...", "start a new change", "begin new work", or wants to kick off a task on a clean branch off main.
---

# Start a new change on a fresh branch off the latest main

Prepare a clean starting point for a new piece of work: commit leftover work, get onto an up-to-date
`main`, cut a dated feature branch for it, then start the actual task described
in the prompt.

The text following the `/change` invocation (the **change prompt**) describes
what to build. Use it both to **name the branch** and to **drive the work** in
the final step.

## Steps

1. Determine the current branch:
   ```bash
   git rev-parse --abbrev-ref HEAD
   ```
   If it returns `HEAD`, the repo is in a detached-HEAD state — stop and tell the
   user; do not cut a branch from a detached HEAD.

2. Commit any uncommitted work on the current branch, so nothing is lost or
   silently carried onto the new branch. Check tracked changes **and** untracked
   files (an untracked file would otherwise follow you onto the new branch):
   ```bash
   git status --porcelain
   ```
   If this prints nothing, continue. Otherwise:
   - **If the current branch is `main`, stop and report.** Never commit to `main`;
     ask the user where the work belongs.
   - Look at the list before staging. Leave out anything that looks like a secret
     or local-only state (`.env*`, credentials/keys, `*.local.json`, large build
     outputs) and tell the user which files were left out and why.
   - Stage the rest by explicit path (not a blind `git add -A`) and commit on the
     current branch, with a message that summarises what the changes are (read
     the diff — not a generic "WIP"), plus this environment's trailer.
   - Do **not** push it; `/push` does that. Do **not** stash, discard or
     `git checkout -- .`.
   - If files were left out, they are still in the working tree; if any of them is
     **tracked**, stop and report, since the checkout in step 4 could carry or
     refuse them.

   Mention the commit (branch, hash, one-line summary) in the step 8 confirmation.

3. Pick the upstream remote and fetch it. Prefer an `upstream` remote if one
   exists, otherwise `origin`:
   ```bash
   git remote                 # use "upstream" if listed, else "origin"
   git fetch <remote> --prune
   ```
   If the repo has no remote at all, skip the fetch and fast-forward (steps 3–5),
   note that `main` can't be updated (no remote), and continue from the local
   `main`.

4. Switch to `main` if not already there (the tree is clean per step 2):
   ```bash
   git checkout main
   ```

5. Fast-forward `main` to the upstream remote — never a merge commit, never a
   force:
   ```bash
   git pull --ff-only <remote> main
   ```
   If this fails with a non-fast-forward error, local `main` has diverged from
   the remote — **stop and report**. Do not reset, rebase, or force it.

6. Create and switch to the new branch, named `YYMMDD_<description>`:
   - **Date prefix** — today as two-digit year/month/day:
     ```bash
     date +%y%m%d
     ```
   - **Description** — a concise, lowercase `snake_case` slug summarizing the
     change prompt: strip punctuation, join ~2–5 keywords with underscores (e.g.
     "make the default speed x480" → `default_speed_480`). Keep it short and
     descriptive.

   If the change prompt is empty (bare `/change` with no description), ask
   the user for a one-line description of the intended change before naming the
   branch — do not guess a name.

   Then:
   ```bash
   git checkout -b <YYMMDD>_<description>
   ```
   If a branch with that exact name already exists, adjust the description (add a
   distinguishing word or a numeric suffix) so the name is unique — never
   overwrite or `-f` an existing branch.

7. **Seed the branch's plan file**, `plans/<branch_name>.md` (create `plans/` if the
   repo has no such directory; a `/` in the branch name nests a subdirectory).

   At this point the file is a statement of *intent* — the work has not started.
   Write it from the change prompt: what is being asked for, the approach as
   currently understood, anything deliberately out of scope, and any open question
   whose answer would change the design. Keep it short; it is a starting point, not
   a specification. `/push` fills in what actually happened as the branch develops,
   and `/merge` refuses to land a branch without it.

   Commit it immediately, alone:
   ```bash
   git add plans/<branch_name>.md
   git commit -m "plans: start <branch_name>"   # plus this environment's trailer
   ```
   Committing now rather than leaving it in the working tree keeps the tree clean
   (this skill's own step 2 refuses to run on a dirty one), and gives the branch a
   non-empty commit range from the outset. The noise is temporary — `/merge`
   squashes the branch to a single commit on `main`.

   If the change prompt was too thin to say anything useful, write the prompt itself
   and an explicit "approach not yet decided" rather than inventing a design.

8. Confirm the setup briefly: any commit made in step 2, the remote used, `main`'s
   new position, the new branch name, and the plan file created.

9. **Begin the work.** For a sizeable change (several files, or code to read before a
   plan can be proposed), hand the change prompt to a subagent so the main session
   stays the user's point of contact (Agent tool, `subagent_type: "fork"` so it
   inherits this conversation's context; if fork is unavailable, a general-purpose
   agent with a self-contained brief: repo path, branch name, plan file path, the
   change prompt, and relevant earlier decisions). For a small, well-specified change
   you can finish in a handful of tool calls, do steps a–d yourself without the
   hand-offs: a subagent re-reads what it needs and reports back, which costs more
   than such a change.

   **a. Clarify (subtask).** The subagent reads what it needs, then returns either:
   - a proposed plan plus the **clarifying questions** whose answers would change
     the design (for a non-trivial or ambiguous change). It writes nothing yet; or
   - "no questions" with a short plan (for a small, well-specified change).

   **b. Ask (main session).** Relay the plan and questions to the user (use
   AskUserQuestion when the questions have clear options). Wait for answers. Skip
   this when the subagent had no questions.

   **c. Generate (subtask).** Send the answers back to the **same** subagent
   (SendMessage with its id/name, so it keeps its context) and have it author the
   code or docs, following the user's stated preferences and this repo's
   conventions (build/test workflow, doc style). It may update
   `plans/<branch_name>.md` to reflect decisions, but it does **not** commit or
   push.

   **d. Report (main session).** When it finishes, check the result yourself
   (`git status`, skim the diff, run the repo's checks if any) and relay a concise
   summary of what changed and anything left open. Never present the subagent's
   report as verified without that check.

## Notes

- Never force-push, `git reset --hard`, `git checkout -- .`, auto-stash, or
  discard uncommitted work.
- Never force the fast-forward: if `main` has diverged, stop and report.
- This skill commits at most two things: the previous branch's leftover work
  (step 2, on that branch) and the seed plan file (step 7). It does not commit
  the new work, push, or open a PR — it only prepares the branch and starts the
  work. Committing/pushing the new work are separate, explicit actions.
- Branch names use underscores throughout (`YYMMDD_snake_case`), matching the
  requested format.
