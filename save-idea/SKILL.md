---
name: save-idea
description: Save or refine a rough idea in the user's private idea collection, only when the user asks. Don't save a brainstorm automatically.
---

# Save idea

Write for the person coming back to this idea without the conversation.
Capture what makes it worth revisiting, the reasoning that mattered and
what's still uncertain. A sketch can stay a sketch. Let the idea determine
the length, structure and level of technical detail.

For a new idea, run `idea new SLUG` from the conversation's working directory
with a short, descriptive kebab-case name. It reserves a folder under
`~/mem/ideas/<project>/` and prints the path for `README.md`. If the name is
taken, choose another without inspecting the existing folder. If the private
workspace is unavailable, ask rather than saving elsewhere.

Make the README stand alone. Add as many supporting Markdown files as help,
linking them from the README with relative paths. Don't store secrets.

Only read or refine an existing idea when the user specifically selected it
in this conversation. Work in that folder; don't browse other ideas, change
lifecycle metadata, or create development memory. Starting an idea is the
user's decision.

Return the README path.
