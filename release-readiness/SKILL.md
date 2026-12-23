---
name: release-readiness
description: Assess a first public release or an upcoming version, verify what users will receive and fix routine repository issues without publishing.
disable-model-invocation: true
argument-hint: "[release, comparison base or publication goal]"
---

# Release readiness

Can we make this material public? Can the intended audience obtain and use
what we promise? Answer separately. An experimental project can be ready
to open source without being ready to ship a supported release.

Never commit, tag, push, publish, deploy, rewrite history or change repository
visibility. Check scripts and hooks for side effects even for dry runs. Skip
unsafe steps and report what that leaves unverified.

## Identify the candidate

Read the project instructions. Identify the candidate and comparison base
from the request, working tree, tags, releases, manifests and release process.
Distinguish an intended version from an existing tag. Account for staged,
unstaged and untracked work without assuming it will ship.

Use the maintainer's stated goals and established commitments to decide
which audience, distribution channels and level of support to assess.
Going public alone doesn't imply a supported release. If an unresolved
choice would change the verdict or what you test, ask the maintainer
before relying on it. Keep checking independent areas in the meantime.

- **Going public:** Consider the whole repository and the history and refs
  that would become visible, not just the files in the latest checkout.
- **New version:** Compare with the requested base or the last relevant
  release of this package. Focus on changes, but recheck build, installation
  and basic use even if their wiring hasn't changed. If there's no reliable
  baseline, assess the candidate and state the comparison gap.

Apply both when appropriate. Keep checking independent areas after a blocker.

## Verify what ships

- Check for unintended public material, personal or internal information,
  stray build outputs and missing distribution inputs. Report sensitive
  findings by location and impact without quoting private content. Ignoring
  a file doesn't remove it from Git history or necessarily exclude it from
  a package.
- Compare licenses and package declarations. Check ownership and attribution
  for dependencies, vendored code and assets, especially new additions.
  Surface unresolved rights questions rather than making legal decisions.
- Trace the actual distribution path. Compare the intended version, package
  metadata, reported version, artifact names, CI configuration and install
  instructions. Check release notes against user-visible changes, especially
  breaking changes and required migration steps.
- Use a clean, isolated copy of the candidate where practical. Run existing
  checks, build or package locally and inspect the contents. Outside the
  developer checkout, install the candidate as documented and smoke-test
  the main advertised workflow. Confirm you're using the candidate, not a
  previously installed release. Watch for local paths, private dependencies,
  missing submodules and unpublished work that hide failures.

Match checks to the project's actual promises. Don't require a release
pipeline for a standalone script. This is not a code review or a docs
rewrite. Report bugs encountered during verification; don't hunt for more.

## Resolve and report

Fix low-risk, unambiguous maintenance issues directly, such as a missing
ignore rule for known generated output or a stale package URL with a clear
replacement. Don't flag harmless conventions like an unused ignore rule.
Preserve unrelated work. If assessing a historical release or a different
checkout, don't patch the current branch. Otherwise inspect the diff and
repeat affected checks. Leave fixes uncommitted and distinguish a verified
local fix from a change already in the candidate.

Bring decisions about tracked file removal, licensing, history, supported
platforms and distribution to the maintainer. Leave product changes, bug
fixes, build repairs and substantive tooling or CI work for a dedicated
engineering session. Even a release blocker doesn't expand this scope.

Lead with the scope and verdicts. Don't claim readiness when a critical
check remains unverified. Summarize fixes, outstanding blockers, decisions,
worthwhile improvements, what actually ran and remaining gaps. For each
unresolved issue give evidence (path or reproduction), impact and a concrete
next step. Skip empty categories. No scores or persistent reports. A clean
result needs neither edits nor recommendations.
