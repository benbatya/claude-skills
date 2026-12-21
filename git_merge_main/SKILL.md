---
name: git_merge_main
description: Merge the latest main into the current branch, done in a subtask. Fetch origin, fast-forward local main without checking it out, then merge main into the checked-out branch (a merge commit, never a rebase or force), resolving conflicts only where both sides' intent is clear and aborting otherwise. Never runs on main and never pushes. Use when the user says "/git_merge_main", "merge main into this branch", "bring main into my branch", or "sync my branch with main by merging".
---

# Merge main into the current branch (in a subtask)

Bring the latest `main` into the checked-out branch with a merge commit. The
main session does the cheap safety checks and stays the user's point of contact;
a **subagent** does the fetch, merge and any conflict resolution, so conflict
noise stays out of the main context.

This is the default way to bring a branch up to date with `main`: the user prefers
merging `main` in over rebasing. It merges, it never rewrites history; there is no rebase skill.

## Steps (main session)

1. Determine the current branch:
   ```bash
   git rev-parse --abbrev-ref HEAD
   ```
   - `HEAD` (detached) → stop and report.
   - `main` → stop and report: there is nothing to merge main into.

2. Check for a merge or rebase already in progress
   (`git rev-parse -q --verify MERGE_HEAD`, or a `.git/rebase-merge` /
   `.git/rebase-apply` directory). If one exists, stop and report; do not touch it.

3. Check the working tree:
   ```bash
   git status --porcelain --untracked-files=no
   ```
   If it prints anything (staged or unstaged tracked changes), **stop and ask**
   the user whether to commit them first (e.g. via `/push`) or stash them. Do not
   merge on top of uncommitted work, and do not stash or discard on your own.
   Untracked files are fine unless the merge would overwrite one; the subagent
   reports that case.

4. **Spawn the subtask on the latest Sonnet.** Use the Agent tool with
   `subagent_type: "general-purpose"` and `model: "sonnet"` (the alias resolves
   to the latest Sonnet). Do **not** use `subagent_type: "fork"`: a fork always
   runs on the parent's model and ignores the `model` override. Because a
   general-purpose agent starts without this conversation's context, give it a
   self-contained brief: the repo path, the branch name, any commit trailer this
   environment mandates, and the **Subtask instructions** section below pasted
   in full.

5. **Check and report** when it finishes. Verify for yourself before relaying:
   ```bash
   git status --short
   git log --oneline -3
   git rev-parse -q --verify MERGE_HEAD   # must print nothing
   ```
   Then tell the user:
   - whether `main` was fast-forwarded and to which commit;
   - the result: already up to date, merged cleanly, merged with resolved
     conflicts (list each file and how it was resolved), or aborted (list the
     conflicting files and why they need a human);
   - the merge commit hash, if any;
   - that nothing was pushed (`/push` does that).

## Subtask instructions

You are merging `main` into the checked-out branch `<BRANCH>` in `<REPO>`.

1. Pick the remote: `upstream` if `git remote` lists it, otherwise `origin`. If
   there is no remote, skip to step 3 and merge the local `main`.
2. Fetch and fast-forward local `main` **without checking it out**:
   ```bash
   git fetch <remote> --prune
   git fetch <remote> main:main
   ```
   If the second command is refused as non-fast-forward, local `main` has
   diverged from the remote: **stop and report**. Never reset or force it.
3. If `git merge-base --is-ancestor main HEAD` succeeds, the branch already
   contains `main`: report "already up to date" and stop.
4. Merge:
   ```bash
   git merge --no-edit main
   ```
   The message is git's default ("Merge branch 'main' into <BRANCH>"). If the
   merge creates a commit, amend nothing; if the environment mandates a commit
   trailer, create the commit with `git merge --no-ff -m "Merge branch 'main' into <BRANCH>" -m "<trailer>" main`
   instead.
5. **If there are conflicts** (`git diff --name-only --diff-filter=U`):
   - For each conflicted file, read both sides and the merge base
     (`git show :1:<f>`, `:2:<f>` ours, `:3:<f>` theirs).
   - Resolve it **only when both sides' intent is clear and compatible**: e.g.
     independent edits to nearby lines, a rename on one side and an edit on the
     other, a doc both sides extended. Keep both sides' changes; do not drop
     either side's work to make the conflict go away.
   - If any file needs a judgement call (both sides changed the same logic
     differently, one side deleted what the other edited, generated files or
     lockfiles where the right answer is to regenerate), **abort the whole
     merge** with `git merge --abort` and report each conflicting file, what
     each side did, and the question the user has to answer.
   - After resolving, run the repo's checks if it has any (tests, linters, build;
     look in the README, `Makefile`, `package.json`, `pyproject.toml`). If they
     fail because of the merge, abort and report.
   - `git add` the resolved files and `git commit --no-edit` (plus the trailer if
     one is mandated).
6. If the merge refuses to start because it would overwrite untracked files,
   report those files and stop. Never delete them.
7. Reply with a short report: the remote, `main`'s old and new commit, the
   outcome (up to date / clean / resolved / aborted), each conflict file and its
   resolution or open question, check results, and the merge commit hash.

## Never

- Merge into `main`, check out `main`, or push anything.
- Rebase, `reset --hard`, force-update `main`, `checkout -- .`, stash, or delete
  untracked files.
- Leave a merge half-done: the subtask ends with the merge either committed or
  aborted.
- Use `-X ours` / `-X theirs` or `--strategy` options to resolve conflicts blindly.
