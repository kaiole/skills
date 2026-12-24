---
name: save-idea
description: Save the idea worked out in this conversation as a standalone document in ~/vault/ideas/active. Use only when the user asks to save, keep or write up the idea; never on your own.
---

# Save idea

Write the idea from this conversation to one Markdown file in
`~/vault/ideas/active/`. The file is a blueprint: a new agent with no other
context may later read it once to start the work, and the user browses these
files to compare ideas.

## Rules

- Save only when the user asks.
- Never read a file under `~/vault/ideas/` unless the user gave you that file
  in this conversation. Earlier ideas must not influence this one.
- You may list the filenames in `active/`, `archive/` and `started/`, only to
  choose a name that isn't taken in any of them. If the name you wanted is
  taken, choose another and say so; don't open the existing file.
- Never overwrite, move or delete a file there. The one exception is a file
  the user gave you to refine: rewrite it in place, in the folder it is in. If
  that folder is `archive/` or `started/`, tell the user to run `keep NAME` in
  `~/vault/ideas` to bring it back to `active/`.
- The folder is the status. Put no status, date, tags or frontmatter in the
  file.

## Name

Lowercase kebab-case, short, ending in `.md`: `feed-handler-replay.md`.
Create `~/vault/ideas/active/` if it doesn't exist.

## Contents

The reader has not seen this conversation. Write so the file stands alone: no
"as discussed", and define any term the conversation invented.

```markdown
# <Title>

## Purpose

What it is, who it is for and why it is worth doing.

## Direction

The decisions that were settled, each with its reason.

## Considerations

Relevant findings, constraints and technical insights that informed the idea
but aren't settled decisions. Explain why they matter. Omit this section if
there are none.

## Rejected alternatives

Only alternatives actually considered and dropped, each with its reason.
Don't infer rejections by reversing a design decision.

## Open questions

What is unresolved, and what would settle it.
```

- Don't invent content to fill a required section; write "None yet" instead.
- Leave out the implementation plan: steps, file layout, task lists. Whoever
  starts the work plans it with the code in front of them. A technical choice
  that was a decision belongs under Direction.
- Leave out the story of how the conversation went.

## After saving

Give the file's path and nothing else about the folder.
