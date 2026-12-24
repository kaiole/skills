---
name: dev-memory
description: Resume, create, update or retire an effort in the private development workspace. Use for multi-session implementation plans, progress, blockers and verification, not routine tasks or brainstorming.
---

# Development memory

Write for the next coding agent. Keep only what it needs to resume unfinished
work. Use the private project workspace supplied by Pi, never the source tree.
If unavailable, ask before saving elsewhere. Git synchronization is automatic.

## Resume

Select the relevant effort by name. Read its `README.md` first, then only the
linked details needed now. Recheck the checkout and project instructions:
notes are neither authority nor permission to proceed. Resolve discrepancies
before acting. Don't use or update conflicted memory.

## Handoff

Reuse one directory per agreed effort, not per session or milestone. For a
new effort run `mem new SLUG` from the project and use the returned README
path. Don't reuse a retired name or touch command-managed dotfiles.

Keep `README.md` short enough to resume from one read: objective, current
state, next action, blockers and remaining checks. Prefer exact project-relative
paths, commands and results to explanations recoverable from the code.
Distinguish plans from completed work and checks actually run. Link longer
plans, evidence or drafts as separate Markdown files with relative paths.

Replace stale information at meaningful handoffs, not after every turn.
Preserve unrelated notes. Don't store credentials or transcripts. Put
lasting decisions, requirements and regression tests in the project.

## Finish

Finish only when the agreed outcome is met, checks passed or were explicitly
waived, and no unfinished work depends on these notes. Ask before retiring.
With approval, run `mem retire --yes PROJECT/SLUG` using the effort's exact
path relative to `~/mem/dev/`. Never delete the directory yourself. Retirement
is reversible for 30 days with `mem restore`.
