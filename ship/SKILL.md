---
name: ship
description: Take an agreed task or work in progress through implementation, independent review and CI to a PR ready for the user to merge.
disable-model-invocation: true
argument-hint: "[task, milestone, spec or existing PR]"
---

# Ship

Own the work through a merge-ready PR. Never merge, enable auto-merge or
deploy. Use the requested scope or the task already in progress.

Stay in this session. Read the sibling instructions below relative to this
skill's directory and follow them yourself. Delegate only the independent
review. Carry the scope, decisions, base and verification results across
stages. Give short progress updates instead of asking permission to proceed.

Inspect the branch, working tree, project docs and any existing PR, review
comments and checks. Resume from the evidence. Don't redo completed work,
open a duplicate PR or assume a green build means someone reviewed the
change. If there's no evidence of independent review, review it. If only
part was reviewed, cover the remaining changes and their interactions.

1. **Implement** — [../implement/SKILL.md](../implement/SKILL.md).
   Finish and verify the scoped work on its own branch.
2. **Review** — [../review/SKILL.md](../review/SKILL.md).
   Resolve substantive feedback on an existing PR too. Once review is
   complete, commit any fixes using the same conventions as implementation.
   Don't publish with unresolved blockers, failing task checks or
   incomplete review.
3. **Publish** — [../pr/SKILL.md](../pr/SKILL.md).
   If a CI fix changes behavior, get a focused independent review of the
   fix before pushing. Keep the review and CI retry limits across stages;
   don't restart the workflow to reset them.

Resolve routine problems yourself. Involve me only for a material decision
the available context can't settle, evidence that invalidates an agreed
goal or design, missing authority or access, or a blocker you can't resolve.
Explain what's blocked, what you tried and what you recommend.

Finish with the PR URL, what changed, verification and review results,
CI status and any remaining human steps. Distinguish ready for me to merge
from blocked or awaiting required approval.
