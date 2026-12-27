# 261227_skill_audit_fixes

Fixes from a prompt audit of the skills (2026-12-27), run against Claude Opus 5.5.

## Changes
- **push:** stages files by explicit path instead of `git add -A`, and leaves out anything that looks like a secret or local-only state, naming it in the report. This matches `change`, which already did this. The subtask can't ask before it pushes, so a stray `.env` would otherwise be committed and published.
- **merge:** an unrecognised option string no longer says "or ask". The skill runs in a forked subtask that can't ask, so it now stops and puts the question in the step 10 report.
- **change:** step 9 hands only sizeable changes (several files, or code to read before a plan) to a subtask. Small, well-specified changes are done in the main session, because a subagent re-reads what it needs and reports back, which costs more than such a change.
- **new_feature** (deleted): it was an alias of `change` whose description still described the July version of `change`, and both claimed the trigger "begin new work". The user chose to delete it rather than update it.

## Decisions
- The user asked for the proposed changes, with `new_feature` deleted instead of rewritten.
- The `change` step 9 rewrite reverses part of a choice recorded in `261221_skills_in_subtasks.md` (always a subtask). It was proposed by the audit; whether it suits is still to be seen in use.

## Verification
- The edited text was read back after the change. No other skill refers to `new_feature`.
- Not run yet: none of the edited skills has been used since the change.

## Open
- Whether `context: fork` with `model: sonnet` in a skill's frontmatter (`merge`, `show_branches`) really runs on Sonnet. `push` and `git_merge_main` say an Agent-tool fork always runs on the parent's model. Check which model a `/merge` run uses.
