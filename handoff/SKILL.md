---
name: handoff
description: Write a handoff prompt so another agent can continue work from this session, optionally limited to one topic.
disable-model-invocation: true
argument-hint: "[what to hand off, e.g. 'the auth refactor']"
---

Write a handoff prompt for another highly capable, trusted agent to continue work from this session. I'll copy and paste it myself.

Use any arguments appended to this request as the scope. If none were supplied, cover the whole session. Otherwise cover only that topic and omit other work unless the next agent needs it.

Include what the agent can't learn by reading the repo: the goal, decisions made and why, current state, what's left, open questions, and gotchas found. Point to files by path rather than pasting them.

Don't be overly defensive. Trust the agent.

Output the prompt in chat as one ````markdown block (four backticks, so code blocks inside it don't break it). Don't publish it as an Artifact or write it to a file.
