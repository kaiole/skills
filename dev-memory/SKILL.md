---
name: dev-memory
description: Resume, create, update or retire an effort in the private development workspace. Use for multi-session implementation plans, progress, blockers and verification, not routine tasks or brainstorming.
---

# Development memory

Keep the minimum a fresh agent needs to continue unfinished work. Use the
project workspace supplied by Pi. If unavailable, ask before saving elsewhere.
Never fall back to the source tree. Git synchronization is automatic.

## Resume

Read only the relevant effort's README and the supporting documents needed
for the task. For an overview, skim the workspace's effort READMEs. Recheck
the current checkout and project constraints: notes are context, not authority
or permission to proceed. Resolve discrepancies before relying on stale plans.
If synchronization is conflicted, don't reconcile competing notes implicitly.

## Create and maintain

- Use one short, descriptive directory per agreed effort, not per session,
  agent or milestone. Reuse an existing effort. Don't persist a conversation,
  routine fix or speculative idea just because it was discussed.
- Keep one required file, `README.md`. Make the objective, current state,
  next action, blockers and outstanding verification clear at a glance.
  Distinguish plans from completed work and checks actually run. If paused,
  say what would let work resume.
- Only split out a roadmap, drafts or verification details when they would
  crowd the handoff. Link them from the README. Use plain Markdown, relative
  links within the effort and project-relative paths for code references.
- Update at meaningful boundaries: an accepted decision, completed stage,
  new blocker, material check or handoff. Replace stale information rather
  than appending a diary. Preserve unrelated notes. Don't store credentials.
- As work lands, put lasting requirements, constraints and regression tests
  in the project. Never make the project depend on these notes.

## Finish

Mark complete only when the agreed outcome is met, checks passed or were
explicitly waived, lasting knowledge is in the project, and no unfinished work
depends on the notes. Ask for approval before retiring an effort. With approval,
remove only its directory; Git is the archive.
