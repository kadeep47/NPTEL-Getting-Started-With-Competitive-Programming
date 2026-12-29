# Solutions for NPTEL Course: Getting Started with Competitive Programming

**Course URL:** [Getting Started with Competitive Programming](https://onlinecourses.nptel.ac.in/noc23_cs103/course)

> Please use these solutions only after trying the problems on your own.

## Progress

Status verified against actual file contents on `2026-12-29` (`✅` = has implemented solution(s), template-only placeholders are noted explicitly).

- [x] **Week 1** (`w1/`) — `PA_Q1.cpp`, `PA_Q2.cpp`, `PPA_1.cpp`, `PPA_2.cpp`, `reverseSort.cpp` implemented; `engineeringReverseSort.cpp`, `numberGame.cpp`, `willItStop.cpp` are starter templates
- [x] **Week 2** (`w2/`) — `PA_Q1.cpp`, `PA_Q2.cpp`, `PPA_1.cpp`, `PPA_2.cpp` implemented (renamed `PAA_*` → `PPA_*`)
- [x] **Week 3** (`w3/`) — `PA_Q1.cpp`, `PA_Q2.cpp`, `PPA_1.cpp`, `PPA_2.cpp`, `inland_war.cpp`, `pancake_course.cpp` implemented
- [x] **Week 4** (`w4/`) — `PA_Q1.cpp`, `PA_Q2.cpp`, `union_find.cpp` implemented (renamed from `unoin_find.cpp`); `PPA_1.cpp`, `PPA_2.cpp` are starter templates
- [x] **Week 5** (`w5/`) — `PA_Q1.cpp`, `PA_Q2.cpp` implemented; `PPA_1.cpp`, `PPA_2.cpp` are starter templates
- [x] **Week 6** (`w6/`) — `PA_Q1.cpp`, `PA_Q2.cpp` implemented; `PPA_Q1.cpp`, `PPA_Q2.cpp` are starter templates
- [ ] **Week 7** (`w7/`) — all 4 files (`PA_Q1.cpp`, `PA_Q2.cpp`, `PPA_1.cpp`, `PPA_2.cpp`) are currently starter templates
- [ ] **Week 8** (`w8/`) — all 4 files (`PA_Q1.cpp`, `PA_Q2.cpp`, `PPA_1.cpp`, `PPA_2.cpp`) are currently starter templates
- [ ] **Week 9** (`w9/`) — all 4 files (`PA_Q1.cpp`, `PA_Q2.cpp`, `PPA_1.cpp`, `PPA_2.cpp`) are currently starter templates
- [ ] **Week 10** — not started
- [ ] **Week 11** — not started
- [ ] **Week 12** — not started

## Compiling locally

Solutions use C++17 and `#include <bits/stdc++.h>` (GCC's precompiled convenience header, common in competitive programming):

```bash
g++ -std=c++17 -O2 w1/PA_Q1.cpp -o /tmp/sol && /tmp/sol
```

On macOS where `g++` maps to Apple Clang (which does not ship `<bits/stdc++.h>`), compile with a GCC toolchain (e.g. `g++-14`) or pass `-I<dir>` pointing to a local `bits/stdc++.h` shim header.

## Templates and snippets

- `.vscode/base.cpp` — starter C++ competitive programming template
- `.vscode/nptelcp.code-snippets` — VS Code snippet (`nptel` prefix) matching `base.cpp`
