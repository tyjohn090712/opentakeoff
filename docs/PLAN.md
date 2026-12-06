# Plan — remaining work, in order

The only list of what's left. "Next step" means the first step below that isn't done or blocked. One step is one PR. When a step ships, mark it `DONE (#PR, date)` here and move the detail into [`ELECTRICAL_FORK.md`](ELECTRICAL_FORK.md); don't renumber. Who this is for and what's already decided: [`HANDBOOK.md`](HANDBOOK.md). Where things stand today: [`PROGRESS.md`](PROGRESS.md).

Each step is done when: `npm run check` is green, the flow is exercised in the production build, and README, `USER_GUIDE.md` and `CHANGELOG.md` say what changed.

## Steps

1. **Layout step 3.** One top row; a status bar with the snap toggles; a labeled right drawer; flooring tools hidden, not deleted (roll goods, grout calculator, cove-base presets, so a conduit run never offers "roll setup"). Agreed 2026-11-14; steps 1–2 shipped in #8.
2. **Legend-driven autocount.** Pick a discipline (electrical first), read the project's symbol legend, and count every legend symbol across that discipline's sheets, reusing the per-symbol pass (options window, review, breakout areas) that exists. Anything the legend reader can't resolve is withheld, never guessed.
3. **Per-panel breaker setting.** "Breakers: in vendor package / loose" on each imported panel, default package. Loose breakers carry as a budget unless the drawings or spec show them.
4. **Panel and gear list by floor and area.** The bullet-list deliverable, from a header-only read of each schedule plus breakout areas. Shows in the Report and exports.
5. **One marquee, many panels.** A sheet usually carries 4–6 schedules; today it is one box per panel.
6. **Suggested raceway per circuit, and a homerun checklist.** From the imported schedules: breaker size and poles → wire; 3 circuits per homerun; homeruns always EMT. A suggestion the estimator accepts, never an automatic takeoff.
7. **Circuit-tag matching.** Match the plan's homerun tags to schedule rows (text-layer plans only). Rows no plan tag references are flagged for a look, never taken off.
8. **Chest CSV import and export,** plus a chest-wide "set a label on every item" edit. The fast way for the estimator to replace the starter catalog with their own device list.
9. **Docs in electrical terms.** README and `USER_GUIDE.md` prose still says "finish" and describes flooring materials; write up the autocount workflow (box one device → options → review → repeat) for the estimator.
10. **Highlight the source row** on the sheet from the panel-import dialog (region and row position are already stored).

## Blocked (waiting on something outside the repo)

- **B1. Accubid-style item names.** Not an exact match to any system (2026-12-06): the goal is a standalone takeoff platform whose names follow Accubid's conventions. Needs a sample of Accubid item or assembly names (conduit, MC, wire, devices) to copy the convention from. `racewayName` in `web/src/lib/raceway.ts` is the one place to change.
- **B2. Est. code pick-list import.** Needs an export of the estimating system's item or assembly list. Read-only pick list into the Est. code column.
- **B3. Physically scanned panel schedule** (skew, noise) of the `OCP SIZE` template. Needs a real scanned copy.

## Later, only if the earlier steps prove the need

- **L1. Circuit tracing** (`trace_circuit`): derive routing and homerun length from device shapes and a panel location. Read `web/src/lib/transitions.ts` first.
- **L2. OTS zone split:** split a run into EMT inside OTS zones and MC outside. Optional now that homeruns are always conduit.
- **L3. Saved symbol library** keyed to device types, so a symbol boxed once is reused across projects.
- **L4. Feeder and homerun link:** panel ↔ raceway runs and fixture counts by circuit.
- **L5. Pricing, kits and the estimate sheet** from upstream's [`ESTIMATING_ROADMAP.md`](ESTIMATING_ROADMAP.md) (item material and labor costs, reusable kits, a priced estimate with markup, a proposal PDF). The estimator chose to keep it (2026-12-06). Before building, settle how it sits beside "Not building: a price database" and the Est. code seam; the estimating system still owns prices.

## Not building

- An NEC conduit-fill check (Chapter 9 tables couldn't be verified against the code text).
- An item, assembly, labor or price database (the estimating system owns those; the seam is Est. code).
- MC cable larger than #1 in the raceway builder (feeders run in conduit; use "+ condition").

## Open questions for the estimator

Each one changes a step above; none blocks step 1.

1. Should counted points on a run feed a separate count item, or stay as EA on the run's own item (today)?
2. Should `Space` while counting do anything besides open the item search?
3. Does "20A SW duplex" mean a switched (half-hot) duplex? (Catalog item `REC-20-SW` assumes yes.)
4. Should conduit lengths carry line waste, like wire and MC do? (Today: no.)
5. Must a project be shared between estimators? (Today: one project per browser.)
6. Your own device list: candela variants, fixture types by schedule letter (feeds step 8).
7. A sample of Accubid item names (unblocks B1), and whether ConEst or Accubid can export an item list (unblocks B2). Names no longer need to match ConEst (2026-12-06).
