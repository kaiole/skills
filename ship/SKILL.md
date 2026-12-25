---
name: ship
description: Take an agreed task through independent review and CI to a PR ready for me to merge.
disable-model-invocation: true
argument-hint: "[task, milestone, spec or existing PR]"
---

# Ship

Take the requested task or our work in progress to a merge-ready PR.
Make routine decisions yourself. Involve me only for a consequential
choice you can't resolve from context, missing authority or a blocker
you can't clear.

Before pushing, verify the agreed behavior and have a fresh read-only
subagent review the full change against the requirements. Resolve
confirmed blockers. Get focused rechecks of fixes, including behavior
changes made for CI.

Commit and push only the task's changes on a dedicated branch. Open or
update its PR and follow CI on the latest head. Fix failures caused by
the change. Stop if checks stall or two fix pushes fail.

Never merge, enable auto-merge or deploy. Don't force-push, push to the
base branch or update a PR that's queued to merge or has auto-merge on.

Report the PR URL, what changed, verification, review and CI results,
and anything still needed before I can merge.
