---
name: skel
description: Give a new repository the agent docs base. Copies AGENTS.md, ./check, and docs/spec and docs/design with their link checker, then fills in what is particular to the project.
disable-model-invocation: true
argument-hint: "[project name; default: the directory's name]"
---

# Project skeleton

Set up the repository in the working directory with the docs base: a short
`AGENTS.md`, one gate `./check`, a spec with one file per feature in
`docs/spec/`, and the decisions that cut across features in `docs/design/`.

## Steps

1. From the top of the repository, run `init` from this skill's directory,
   with the name from the arguments if one was given. It copies the files
   in `template/` and lists the lines to fill in. When it refuses, because
   a file is already there or the directory is not a git repository, show
   the user what it said and stop.
2. Fill in each `TODO(skel)`:
   - From the repository where it shows the answer: the build files, the
     directory layout, the test runner.
   - From the user where it does not: what the project is and who it is
     for. Ask once, for everything missing.
   - Where there is no answer yet, as in a repository with no code,
     delete the TODO's lines. Never fill one with a guess.
3. Add the project's gates that exist today to `check`, after the link
   check.
4. Run `./check`, and `grep -rn 'TODO(skel)' .`, which must find
   nothing.

## Rules

- Leave the copied conventions as they are: "Keeping this spec" and
  "Engineering decisions" in `docs/spec/README.md`, and "Specs and
  decisions" and "Comments" in `AGENTS.md`. Other files link to their
  headings.
- Write no spec file and no design file. Each is written with the first
  feature or decision that needs it.
- `AGENTS.md` stays short. What only some tasks need goes in a file it
  links to, or in a skill of the project's own.
- Do not commit.
