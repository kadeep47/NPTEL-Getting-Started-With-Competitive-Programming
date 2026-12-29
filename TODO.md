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

_No open implementation entries._

## Done

- [x] **Codebase cleanup, tech-debt removal and optimisation** (done `2026-12-29`) — clean up this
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
  - **What changed:**
    - Fixed C++17 compile error (`LONG_LONG_MAX` → `LLONG_MAX`) and `-Wparentheses` bug (`if (bb = true)` → `if (bb == true)`) in `w3/PA_Q1.cpp`.
    - Fixed C++17 `std::size` ambiguity (`size` → `comp_size`), `-Wparentheses` infinite-loop risk (`if (i = find_parent(3))` → `if (i == find_parent(3))`), and `"ranke r"` typo in `w4/union_find.cpp`.
    - Removed redundant headers (`math.h`, `algorithm`, `vector`) in `w3/inland_war.cpp`.
    - Renamed typoed filenames via `git mv`: `w2/PAA_1.cpp` → `w2/PPA_1.cpp`, `w2/PAA_2.cpp` → `w2/PPA_2.cpp`, `w4/unoin_find.cpp` → `w4/union_find.cpp`.
    - Fixed invalid JSONC in `.vscode/nptelcp.code-snippets` to match `.vscode/base.cpp`.
    - Added `.gitignore`, `CLAUDE.md`, `GEMINI.md`, `CHANGELOG.md`, `docs/decisions.md`, `docs/prompts/README.md`, and `docs/prompts/2026-12-29_codebase-cleanup-tech-debt.md`.
    - Updated `README.md` to accurately reflect solved files vs starter-template placeholders (unchecking Week 7, where all 4 files are blank templates) and added local compile instructions.
  - **Verified:**
    - All 44 `.cpp` files pass `clang++ -std=c++17 -fsyntax-only` (with a temporary `<bits/stdc++.h>` shim header) with 0 errors.
    - `.vscode/nptelcp.code-snippets` parses as valid JSON after stripping `//` comment lines.
    - Workflow scripts (`check-branch-name.sh`, `check-large-files.sh`, `check-tracking.sh origin/master`) pass after commit.
