# Working on {{name}}

TODO(skel): one or two sentences: what {{name}} is, and what it is
built on.

## Commands

- **Every gate:** `./check`. Send its output to a file to read its exit
  status: `./check | tail` exits with `tail`'s.
- TODO(skel): build and test; one module's tests; run it.

## Directory structure

- TODO(skel): a line for each top-level source directory.
- What {{name}} does, one file per feature: `docs/spec/`
- Why it is built as it is, by topic: `docs/design/`

## Specs and decisions

- Before implementing or reviewing a change, read the feature's file in
  [docs/spec](docs/spec/README.md), its "Engineering decisions" section,
  and the topics in [docs/design](docs/design/README.md) the change
  touches.
- A decision records a constraint. Keep to the constraint. The design
  that meets it today can be replaced by another that meets it.
- When a change makes a spec, a decision, or a comment untrue, correct
  it in the same change.
- Write down a new decision when it is consequential and the code cannot
  show its reason.
  [The spec's conventions](docs/spec/README.md#engineering-decisions)
  say where and how.

## Comments

Code says what it does through its names, its types, and its structure. A
comment is for what those cannot say.

- **A comment never restates the code.** Most functions need none, and
  the comments around a piece of code are no reason to give it one.
- **A comment never excuses the code.** When code needs a comment to be
  followed, rename or restructure it. When a comment explains away a
  workaround or a complication {{name}} could do without, remove that
  instead. When something outside {{name}} forces it, say what does, and
  what would let it go.
- **A constraint the code cannot show goes beside the code**, in a line
  or two: who owns a thing and how long it lives, which thread may call
  a function, an order that must hold, an invariant, a limit of an API
  {{name}} calls, what a test's case is there to prove.
- **A decision goes in the engineering documentation**, not in a
  comment. The code keeps at most a line that names the constraint, or
  points there.
- **Never invent a reason.** Where the reason for existing code is not
  known, say that it is not.
