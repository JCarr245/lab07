# Lab 07 Team

## Pull Requests
- **BradleyWilliams313 (`feature/dark-mode`):** [PR #1 — Add dark mode toggle](https://github.com/JCarr245/lab07/pull/1)
- **JCarr245 (`feature/-`):** [PR #2 — Add current and solved problem counters at top](https://github.com/JCarr245/lab07/pull/2)

## Merge Conflict & Resolution
The merge conflict happened in `index.html` because `main` (via `feature/dark-mode`) wrapped the header pill with a dark-mode toggle button while keeping the `Chore Problem Tracker` heading, whereas `feature/-` modified the same `<header>` block to rename the heading to `Chore Journal`. I resolved it by merging `main` into `feature/-` and editing the conflicted `<header>` block to keep the `.header-top` wrapper and `#theme-toggle` button alongside the `Chore Journal` heading, then committed, pushed, and merged `feature/-` into `main`.
