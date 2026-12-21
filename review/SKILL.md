---
name: review
description: Get an independent review of the task, fix confirmed issues and verify the result locally.
disable-model-invocation: true
argument-hint: "[scope or base ref]"
---

# Review

Review the requested scope or the current task. Identify the base and
inspect the full change: task commits since the branch point, staged and
unstaged edits, and new files. Exclude unrelated work. Reconstruct the
requirements and decisions from the conversation and project docs.

## Independent review

Delegate to a fresh read-only subagent. Supply the requirements, decisions,
scope, and access to the complete change. If the reviewer can't run Git,
give it the diff directly or via a private temporary file, including new
files. Remove any temporary file after review.
Don't prime it with the implementer's assessment. Give it the following
brief, not the job of fixing its findings:

> Check the implementation against the requirements and decisions. Read
> the surrounding code and callers. Look for missing or unintended behavior,
> invalid assumptions, edge cases, regressions, integration problems, stale
> remnants of earlier iterations and meaningful gaps in test coverage.
>
> Look for simpler ways to meet the same requirements. Consider redundant
> checks where upstream guarantees suffice or natural failure is acceptable,
> premature abstractions, needless indirection, duplication, single-use
> helpers clearer inline and tests that add little confidence. Prefer
> straightforward code over clever brevity.
>
> For each finding, give the location, evidence and consequence. A blocker
> is a concrete correctness problem, unmet requirement or material gap in
> verification. Simplifications and other improvements are advisory.
> Say so if nothing warrants a change. Don't edit files.

## Resolve findings

Check each finding yourself. Reject unsupported claims. Fix confirmed
blockers and apply worthwhile simplifications within scope. Verify the
final result with checks proportional to the risk.

If you fixed a blocker or changed behavior, have the reviewer check only
the fixes and regressions they might introduce. Supply the updated changes.
Don't restart the general review or run another simplification pass.
Advisories never require another round.

Continue fixing confirmed blockers and independently rechecking the fixes
until no blockers or required rechecks remain. There's no round limit.

Don't reopen rejected findings without new evidence. If the same defect
keeps returning or fixes undo one another, reassess the cause instead of
repeating the cycle. If you can't make further progress or a required
independent review can't run, report the review as incomplete and explain
what remains.

Report fixes, verification and remaining concerns. Leave edits uncommitted
and don't push.
