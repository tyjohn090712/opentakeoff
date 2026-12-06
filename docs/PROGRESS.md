# Progress — where things stand

Newest entry first. One entry per session, added at "wrap up" (see `CLAUDE.md`). Say what was done, what was and wasn't verified, and what the next session picks up. Remaining work is in [`PLAN.md`](PLAN.md); how each feature was built is in [`ELECTRICAL_FORK.md`](ELECTRICAL_FORK.md).

## 2026-12-06 — project docs reorganized; no app changes

**State of `main`** (`ce0fdb8`):

| | |
|---|---|
| Merged | #1 Wave 1 seed conditions · #2 RFP breakdown in Project info · #3 Waves 2 and 3.1 (in-canvas agent counts devices and measures runs) · #4 panel schedule import (text layer + on-device OCR) · #5 `OCP SIZE` / no-POLES templates · #6 raceway builder (conduit and MC cable, line `mult` and `waste_pct`) · #7 tool chest, ~120 starter devices, Est. code column · #8 item list, `Space` item search, items arm their tool, run points / adders / `G` jumps, "number - title" sheet names, autocount options and breakout areas (merged 2026-11-15) |
| Open PRs | None before this session |
| Tests | 1772 (1769 pass, 3 skipped, 0 fail). `npm run check` green on Node 24, run today on `main`'s code. One lint warning (`TakeoffCanvas.jsx`, unused `eslint-disable`), as before |
| CI | GitHub Actions has never run on the fork (0 runs); the local check is the gate |

**This session:** docs only. `FORK_HANDBOOK.md` renamed `HANDBOOK.md`; its state table moved here and its "not built yet" list moved to the new `PLAN.md`; `CLAUDE.md` gained the "How we work" block ("next step", "wrap up"); the "next" lists in `ELECTRICAL_FORK.md` now point at `PLAN.md`, and its intro no longer says ×N is the conductor count.

**Not verified:** that merging to `main` publishes the Netlify site (never seen the dashboard); the app itself wasn't opened in a browser this session (no app code changed).

**Next session, first thing (the estimator asked for this):** before building, ask them the open questions **one at a time**, one per message, waiting for each answer and recording it (HANDBOOK section 2, PLAN.md) before the next. In order:

1. Which file is the "model file" for the shape of these docs (the placeholder was never filled in)? **Answered 2026-12-06: none; keep the current layout.**
2. `AGENTS.md` is upstream's and wrong for the fork in places (canonical repo, production URL, protected `main`, CI). Leave it, or trim it? **Answered 2026-12-06: leave it; the banner and the handbook override it.**
3. Is `docs/ESTIMATING_ROADMAP.md` (upstream's pricing and kits plan) out of scope? **Answered 2026-12-06: keep it; added to PLAN.md as L5.**
4. Is the move to ConEst still on, or should item names target Accubid? **Answered 2026-12-06: neither exactly. The goal is a new takeoff platform; names follow Accubid's conventions (preferred). HANDBOOK section 2 and PLAN B1 updated.**
5. The repo is public and the handbook names their employer and role. Keep, or remove the company name?
6. Does the Netlify dashboard show Published for the 2026-11-15 merge?
7. Is the step order in PLAN.md right?
8–14. The seven questions at the end of PLAN.md, in that order.

Then PLAN.md step 1 (layout step 3), unless they reorder the plan.
