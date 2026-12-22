---
name: repo-docs
description: Set up or refresh a repository's documentation for users and contributors, from a new idea to an established project.
disable-model-invocation: true
argument-hint: "[scope or focus]"
---

# Repository documentation

Help a stranger use the project and make a first contribution. Work on the
requested scope, or the whole repository by default. Judge the result by
what someone can do, not which files exist.

Edit only human-facing documentation and issue or PR templates. Don't
change the product, tests, tooling, CI, repository settings or licenses,
even to make a documented step work. Leave edits uncommitted.

## Walk the two paths

Read the project instructions and inspect the working tree. Start where
readers land, including linked guides and package READMEs. Follow the links
and instructions rather than assuming readers know where to look.

- **User:** Who is this for? Show the shortest path from installation to
  one useful result and how to recognize success. Surface prerequisites,
  important limitations and risks before the relevant step. Where can
  someone get help or report a problem?
- **Contributor:** What changes are welcome, and what needs discussion
  first? Trace a small change from a fresh checkout to the relevant code,
  a focused test and submission. Keep development setup distinct from
  installing a release.

Check claims against the implementation, manifests, scripts, tests and CI.
Look for steps that depend on the maintainer's machine, conflicting copies
and broken links. Use recent changes and recurring questions or review
feedback when available to find friction the docs miss.

## Fix what gets in the way

If both paths already work well, leave the repository alone.

- On a new project, start with a short `README.md` and `CONTRIBUTING.md`.
  If there's no code yet, explain the idea, its current state and how to
  participate now. Omit steps that don't exist. No placeholders or filler.
- In an existing project, keep what works, including its voice and layout.
  Give each instruction one home and link to it where needed. Edit sources,
  not generated copies. Split a guide only when it helps a reader find or
  finish a task. Preserve existing links when moving material.
- Add a template only when it would elicit useful project-specific evidence,
  such as the input, exact command and unexpected output for a CLI bug.
- Make routine fixes directly. If essential facts or policy decisions are
  missing, ask the maintainer in one pass. Don't invent a project purpose,
  contribution rules or support commitments. Before a major restructure,
  explain the concrete problem and agree on the change.

## Verify and hand off

Retrace both paths. Check links and anchors, run existing documentation
checks and try safe examples when practical. Inspect the diff for unrelated
changes. Distinguish what you ran from what you inferred or couldn't verify.

Report changes and verification briefly. For each significant obstacle
that needs engineering work, give the affected step, evidence (path or
reproduction), impact and a recommended next step so another session can
pick it up.
