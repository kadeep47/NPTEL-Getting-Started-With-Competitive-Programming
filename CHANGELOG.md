# Changelog

Newest first. Headings: Added, Changed, Fixed, Hotfix, Removed. Rejected ideas go in `docs/decisions.md`.

## 2026-12-29
### Added
- `.gitignore` for compiled C++ artifacts (`*.out`, `*.exe`, `*.o`, `*.dSYM/`), local test I/O files, `.env*`, and OS/editor noise while keeping `.vscode/base.cpp` and `.vscode/nptelcp.code-snippets`.
- Project memory and agent-entrypoint files: `CLAUDE.md`, `GEMINI.md`, `CHANGELOG.md`, `docs/decisions.md`, `docs/prompts/README.md`, and session prompt log `docs/prompts/2026-12-29_codebase-cleanup-tech-debt.md`.

### Changed
- Renamed typoed filenames with `git mv` to match repo conventions: `w2/PAA_1.cpp` → `w2/PPA_1.cpp`, `w2/PAA_2.cpp` → `w2/PPA_2.cpp`, and `w4/unoin_find.cpp` → `w4/union_find.cpp`.
- Updated `README.md` checklist to accurately reflect which weeks contain implemented solutions vs unimplemented starter templates (notably unchecking Week 7, where all 4 files are copies of `.vscode/base.cpp`), and added local C++17 compile instructions.
- Completed and moved the codebase cleanup task in `TODO.md` with verification results.

### Fixed
- `w3/PA_Q1.cpp`: replaced non-standard GCC macro `LONG_LONG_MAX` with portable `LLONG_MAX`, and fixed `if (bb = true)` assignment-in-condition to `if (bb == true)`.
- `w4/union_find.cpp`: renamed global `size` to `comp_size` to resolve C++17 `std::size` ambiguity, fixed `if (i = find_parent(3))` assignment-in-condition (potential infinite loop) to `if (i == find_parent(3))`, and corrected the `"ranke r"` output typo.
- `w3/inland_war.cpp`: removed redundant `#include <math.h>`, `#include <algorithm>`, and `#include <vector>` already covered by `<bits/stdc++.h>`.
- `.vscode/nptelcp.code-snippets`: converted raw C++ comment lines inside the snippet `body` array into valid JSONC string literals matching `.vscode/base.cpp`.
