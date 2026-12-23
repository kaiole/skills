---
name: repo-docs
description: Agree on the audience and purpose with the maintainer, then write or refresh the repository's documentation.
disable-model-invocation: true
argument-hint: "[scope or focus]"
---

# Repository documentation

Work on the requested scope, or the whole repository by default. Judge the
result by what intended readers can understand and do, not which files exist.

Edit only human-facing documentation and issue or PR templates. Don't
change the product, tests, tooling, CI, repository settings or licenses,
even to make a documented step work. Leave edits uncommitted.

## Agree on the direction

Read the project instructions and inspect the working tree first. Look at
what the project does, how it's distributed and what the existing docs tell
readers. Distinguish established decisions from your interpretation.

For first-time documentation or substantial revisions, discuss the direction
with the maintainer before editing. Share your read of the project. Ask
questions specific to it, recommend options and explain the trade-offs.
Follow up when an answer changes the picture. Don't reopen settled choices.

Propose who you're writing for, what readers should take away, the voice
and level of detail, and what to include or leave out. Get agreement before
drafting unless you've already reached it together. No separate plan file.

Make routine fixes directly. Never invent a project purpose, contribution
policy or support commitment. Ask before extending a new invitation, even
implicitly: sharing a personal tool doesn't mean seeking contributors, and
suggesting a good first change tells people which patches are welcome.

## Follow the intended readers

Start where readers land, including linked guides and package READMEs.
Follow the links and instructions. Choose paths that fit the agreed goals,
for example:

- **Understanding the project:** Show what it does, why it exists and where
  its scope ends. A short demonstration may tell readers more than a feature list.
- **Using the project:** Show the shortest path from installation to
  one useful result and how to recognize success. Surface prerequisites,
  important limitations and risks before the relevant step. Point to
  available help or reporting channels where appropriate.
- **Contributing:** What changes are welcome, and what needs discussion
  first? Trace a small change from a fresh checkout to the relevant code,
  a focused test and submission. Keep development setup distinct from
  installing a release.

Check claims against the implementation, manifests, scripts, tests and CI.
Look for steps that depend on the maintainer's machine, conflicting copies
and broken links. Use recent changes and recurring questions or review
feedback when available to find friction the docs miss.

## Fix what gets in the way

If the docs already serve the agreed goals, leave the repository alone.

- If there's no code yet, explain the idea and its current state. Omit
  steps that don't exist. No placeholders or filler.
- In an existing project, keep what works, including its voice and layout.
  Give each instruction one home and link to it where needed. Edit sources,
  not generated copies. Split a guide only when it helps a reader find or
  finish a task. Preserve existing links when moving material.
- Add a template only for feedback the maintainer wants and when it would
  elicit useful evidence, such as the input, command and output for a CLI bug.

## Verify and hand off

Retrace the relevant paths. Check links and anchors, run existing docs
checks and try safe examples when practical. Inspect the diff for unrelated
changes and unintended promises. Distinguish what you ran from what you
inferred or couldn't verify.

Report changes and verification briefly. For each significant obstacle
that needs engineering work, give the affected step, evidence (path or
reproduction), impact and a recommended next step so another session can
pick it up.
