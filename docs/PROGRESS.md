# Progress — where things stand

Newest entry first. One entry per session, added at "wrap up" (see `CLAUDE.md`). Say what was done, what was and wasn't verified, and what the next session picks up. Remaining work is in [`PLAN.md`](PLAN.md); how each feature was built is in [`ELECTRICAL_FORK.md`](ELECTRICAL_FORK.md).

## 2026-12-06 — PR #9 merged; legend autocount on the branch, waiting on a hand count

**Merged today:** #9 (these project docs; opened by another session, merged on the estimator's word). **On branch `ccr-e8c0892e-w7l1b4`, not yet a PR** (merged up to `main` after #9): legend autocount v1 — `legendReader.ts`, `LegendReview.jsx`, `LegendStep.jsx`; symbol search in a worker (`symbol.worker.js`); the `labelPlacements` freeze fix (a real power plan went from over 5 minutes to 26 ms); sheet numbers like `PRJ01-E-E-142-4` and `E0-000`, "Sheet Title/Number" captions, four-line titles. 1778 tests (1775 pass, 3 skipped) under `npm run check` before the merge with `main`.

**Verified on the estimator's real sheets (kept out of the repo):** a hospital symbols sheet's Receptacles section read 39 items (Emergency | Normal named right); "Duplex receptacle 120V — Normal" proposed a plan copy at 79% and counted 55 across two E sheets in 13 s with the page responsive; sheet names read correctly on all six sheets sent.

**Not right yet:** the engine matches lines, not fills, so solid (Emergency) and open (Normal) symbols are confused — the 55 above are likely the solid ones. Not tested: chest matching for legend rows (not built), letter modifiers on plan copies, existing devices as separate items (not built).

**Waiting on the estimator:** a hand count of three zones on the power plan (PDF sent 2026-12-06), ideally Bluebeam count markups, unflattened, one subject per item. Also unanswered from this session: ConEst vs Accubid names, whether to keep the company name in the public repo, whether Netlify shows the merges as Published, and the overlay colors / addendum format for step 12.

**Next session:** fill-aware matching (PLAN step 2), then the comparison table against the hand count, then PR. After that, PLAN steps 11 and 12 (scale areas, addendum versions), then step 1.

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

1. Which file is the "model file" for the shape of these docs (the placeholder was never filled in)?
2. `AGENTS.md` is upstream's and wrong for the fork in places (canonical repo, production URL, protected `main`, CI). Leave it, or trim it?
3. Is `docs/ESTIMATING_ROADMAP.md` (upstream's pricing and kits plan) out of scope?
4. Is the move to ConEst still on, or should item names target Accubid?
5. The repo is public and the handbook names their employer and role. Keep, or remove the company name?
6. Does the Netlify dashboard show Published for the 2026-11-15 merge?
7. Is the step order in PLAN.md right?
8–14. The seven questions at the end of PLAN.md, in that order.

Then PLAN.md step 1 (layout step 3), unless they reorder the plan.
