---
name: open-source
description: Prepare a repository for open source by improving user and contributor docs, then verifying publication and release readiness without publishing.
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
Ask only about material decisions the available context can't settle.
Continue independent work when something is blocked.

1. **Documentation** — [../repo-docs/SKILL.md](../repo-docs/SKILL.md).
   Follow the user and contributor paths. Note what the resulting docs
   promise and which steps still need verification.
2. **Readiness** — [../release-readiness/SKILL.md](../release-readiness/SKILL.md).
   Test those promises against what users will actually receive. Distinguish
   local edits from changes included in the publication candidate.
3. **Reconcile** — Correct documentation discrepancies exposed by the checks
   or fixes. Don't hide a product failure by weakening a promise. Recheck
   only the affected steps instead of restarting either stage.

Give one consolidated report for the final state. Separate publication
readiness from usability, cover the contributor experience and summarize
changes, verification and gaps. Report each blocker or decision once. Hand
engineering work off with evidence, impact and a concrete next step.
