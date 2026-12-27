# TODO

## Basic information

This file tracks what this project still needs: features to build and
implementation work to do. Every entry, in either section, must say:

- **Why** — why this is needed at all.
- **When** — when it is needed (the trigger, milestone or date that makes it due).
- **Timeline** — the expected timeline to do it once it is due.

Add new entries under the right section, keep the checkboxes honest, and move
finished entries to the bottom with the date they were done. Record the work in
the commits and in `CHANGELOG.md` where this repo has one.

## Features

Feature work: new capabilities this project should gain. One entry per feature.

<!--
### <Feature name>

- [ ] <What to build, in one or two lines.>
  - **Why:** <why this feature is needed>
  - **When:** <when it is needed — trigger, milestone or date>
  - **Timeline:** <expected timeline once due>
-->

_No feature entries yet._

## Implementation

Implementation work: building, fixing, cleaning up and improving what exists.
One entry per piece of work, each with why, when and timeline as above.

- [ ] **Codebase cleanup, tech-debt removal and optimisation** — clean up this
  codebase end to end: remove dead code, duplication and accumulated technical
  debt from past iterations; check that everything still works and is aligned
  (build, tests, lint, docs vs behaviour); optimise for better and faster
  running where it is safe to do so. Record what was changed and verified in
  this file and `CHANGELOG.md`, tick this box, and only then merge the pull
  request that introduced this task. Do not merge it before the cleanup is done.
  - **Why:** every idea here has gone through multiple iterations and changes
    without a dedicated cleanup pass, so debt and misalignment accumulate.
  - **When:** before the next feature iteration on this repo, or whenever an
    agent next picks this repo up — whichever comes first.
  - **Timeline:** one focused pass; small repos in a single sitting, larger
    ones split into reviewed commits on the same branch.
