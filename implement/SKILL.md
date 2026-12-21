---
name: implement
description: Implement the agreed task or milestone, verify it and commit it locally on a task branch.
disable-model-invocation: true
argument-hint: "[task, milestone or spec]"
---

# Implement

Use the scope given, or the work we agreed on in this session. Read the
relevant project instructions, spec and decisions. Establish what must be
true when you're done. Don't turn one milestone into the whole roadmap.

1. Inspect the branch, history and working tree, including staged and
   untracked files. Identify the intended base and any work already done.
   Reuse a branch dedicated to this task or create a descriptively named
   one from the right base before editing. Never commit on the base branch.
   Preserve unrelated work, including what's staged.
2. Implement what's missing. Make routine engineering decisions yourself.
   If new evidence invalidates the goal or an agreed decision, stop before
   making changes that depend on it and recommend a way forward.
3. Update tests and docs alongside the behavior they describe. Check the
   result against the requirements, not just the existing tests. Run the
   project's checks and any targeted verification the risk warrants.
4. Inspect the diff and commit only the task's changes in coherent units.
   Follow the project's commit conventions. Otherwise use a short imperative
   subject and explain non-obvious reasons in the body. Don't rewrite
   existing commits or push.

Report the branch, commits, what you verified and any remaining gaps.
