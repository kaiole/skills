---
name: open-source
description: Prepare a repository for open source by aligning documentation with the maintainer's goals, then verifying publication and release readiness without publishing.
disable-model-invocation: true
argument-hint: "[scope or publication goal]"
---

# Open source

Use the requested scope or the whole repository by default.
Read both sibling skills relative to this directory and follow them yourself
in this session. Respect each stage's limits. Leave edits uncommitted and
never publish or change visibility. Don't invoke `implement`, `review` or
`ship`.

Carry decisions, changes and verification results across stages. Resume
from existing work where the evidence still applies to this candidate.
Ask only about new or unresolved choices that materially affect the work.
Continue independent work when something is blocked.

1. **Documentation** — [../repo-docs/SKILL.md](../repo-docs/SKILL.md).
   Use the documentation discussion to settle any open questions about
   the publication goal, audience, distribution and support that affect
   both stages. Note what the docs promise and what needs verification.
2. **Readiness** — [../release-readiness/SKILL.md](../release-readiness/SKILL.md).
   Apply the same decisions without repeating discovery. Test the promises
   against what will actually ship. Distinguish local edits from changes
   included in the publication candidate.
3. **Reconcile** — Correct documentation discrepancies exposed by the checks
   or fixes. Don't hide a product failure by weakening a promise. Recheck
   only the affected steps instead of restarting either stage.

Give one consolidated report for the final state. Separate publication
readiness from usability, cover contributions when relevant and summarize
changes, verification and gaps. Report each blocker or decision once. Hand
engineering work off with evidence, impact and a concrete next step.
