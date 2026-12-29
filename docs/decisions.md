# Decisions

Append-only, newest first. Features added, changed, rejected or removed, pivots and design choices. Read this before proposing a feature. To reverse a decision, add a new entry; don't edit the old one.

## 2026-12-29: Keep unimplemented starter template files and document them accurately in README
- **Status:** changed
- **Context:** Audit during the cleanup pass ([docs/prompts/2026-12-29_codebase-cleanup-tech-debt.md](prompts/2026-12-29_codebase-cleanup-tech-debt.md)) found 14 files identical to `.vscode/base.cpp`, 3 identical template-only files in `w1/` (`engineeringReverseSort.cpp`, `numberGame.cpp`, `willItStop.cpp`), and 4 identical template-only files across `w6/`–`w9/` (`w6/PPA_Q1.cpp`, `w7/PA_Q1.cpp`, `w8/PA_Q1.cpp`, `w9/PA_Q1.cpp`). Notably, `README.md` previously marked Week 7 as complete even though all 4 files in `w7/` are unimplemented templates.
- **Options considered:**
  1. Delete all unimplemented template files to leave only solved problems. Trade-off: loses planned problem placeholders for future work.
  2. Keep the placeholder files as-is and update `README.md` to accurately distinguish implemented solutions from starter templates. Trade-off: repo retains template files, but zero work/structure is lost and the checklist is honest.
- **Decision:** Option 2 — keep all course `.cpp` placeholder files and document their status honestly in `README.md`.
- **Why:** Deleting planned placeholders risks removing structure the author intentionally created; documenting them honestly removes the real misalignment without losing anything.
- **Revisit when:** The author finishes solving Weeks 7–9 or decides to prune unsolved weeks from the repo.

## 2026-12-29: Fix C++17 portability and assignment-in-condition bugs without altering solution algorithms
- **Status:** added
- **Context:** Syntax/compile checking all 44 `.cpp` files under `clang++ -std=c++17` surfaced 2 compile errors and 2 `-Wparentheses` bugs (`w3/PA_Q1.cpp` and `w4/unoin_find.cpp`).
- **Options considered:**
  1. Rewrite all solutions to replace `#include <bits/stdc++.h>` with individual standard headers. Trade-off: large diff across 44 files, deviates from standard competitive-programming style.
  2. Make minimal, surgical fixes only for actual compile errors, undefined/buggy assignments in conditions, and redundant includes. Trade-off: macOS Apple Clang still needs GCC or a `bits/stdc++.h` shim, which is documented in `README.md`.
- **Decision:** Option 2 — minimal targeted fixes (`LLONG_MAX`, `comp_size`, `==` comparisons, removing redundant headers in `w3/inland_war.cpp`) and document the `<bits/stdc++.h>` note in `README.md`.
- **Why:** Keeps the PR small and focused while achieving 44/44 clean C++17 compilation.
- **Revisit when:** Automated cross-platform CI or test harness is added for this repo.

## 2026-12-29: Rename typoed filenames (`PAA_*` and `unoin_find.cpp`) using `git mv`
- **Status:** changed
- **Context:** `w2/PAA_1.cpp` and `w2/PAA_2.cpp` deviated from `PPA_*` used across the rest of the repo, and `w4/unoin_find.cpp` misspelled `union`.
- **Options considered:**
  1. Leave filenames unchanged to avoid breaking external links. Trade-off: keeps typos permanently.
  2. Rename via `git mv` so git history is preserved. Trade-off: small chance an external link points to the old path.
- **Decision:** Option 2 — rename to `w2/PPA_1.cpp`, `w2/PPA_2.cpp`, and `w4/union_find.cpp`.
- **Why:** No internal references exist, and `git mv` preserves full blame/history while cleaning up naming consistency.
- **Revisit when:** N/A (one-time cleanup).
