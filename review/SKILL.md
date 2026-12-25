---
name: review
description: Get an independent review of the task, fix confirmed issues and verify the result locally.
disable-model-invocation: true
argument-hint: "[scope or base ref]"
---

# Review

Have a fresh read-only subagent review the requested scope or our current
work. Give it the requirements, decisions and full change, including new
and uncommitted files, without the implementer's conclusions.

Ask for concrete regressions, unmet requirements, gaps in verification
and worthwhile simplifications. Each finding needs a location, evidence
and impact. A clean review is fine.

Check the findings yourself. Fix confirmed blockers, apply worthwhile
simplifications within scope and verify the result. Have the reviewer
recheck only fixes for blockers and changes in behavior. If review can't
run or stops making progress, say what's still unverified.

Report fixes, checks and remaining concerns. Leave edits uncommitted
and don't push.
