---
name: handoff
description: Extract conversation context to paste into a new chat, optionally limited to one topic.
disable-model-invocation: true
argument-hint: "[what to hand off, e.g. 'the auth refactor']"
---

Extract the relevant context from this conversation so I can paste it into a new chat.

If arguments are supplied, focus on that topic. Otherwise cover the whole conversation.

Make it self-contained. Preserve relevant details, decisions, reasoning and findings. Reference files by path rather than pasting their contents.

Don't include instructions for what to do next unless I ask for them.

Output only the context in chat. Don't publish it as an Artifact or write it to a file.
