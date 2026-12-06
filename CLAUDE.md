<!--
  Claude Code loads this file at the start of every session and expands the
  @-imports below into context. Once a CLAUDE.md exists, AGENTS.md is no longer
  read on its own, so it is imported here (never twice). Content lives in the
  imported files; this file holds only the imports and the "How we work" block.
-->
@AGENTS.md
@docs/HANDBOOK.md

## How we work

Three files in `docs/` run the project: `HANDBOOK.md` (who it's for, decisions, traps, how this environment works; loaded above), `PLAN.md` (remaining work as numbered steps), and `PROGRESS.md` (dated log, newest first). The estimator steers with two phrases.

**"next step"**
1. Read the top entry of `docs/PROGRESS.md` and find the first step in `docs/PLAN.md` that isn't done or blocked. If an earlier session left that step half-finished, finish it first.
2. Say in two or three lines what the step is and how you'll build it. Ask only if an answer changes what gets built; otherwise start.
3. Build it on the session's branch, one step only. Follow the handbook: `npm run check` green, the flow exercised in the production build, README / `USER_GUIDE.md` / `CHANGELOG.md` updated.
4. Report measured against expected, and what was not tested. Don't open a PR or merge unless asked.

**"wrap up"**
1. Add an entry at the top of `docs/PROGRESS.md`: date, what was done, what was and wasn't verified, the test count, open PRs, what the next session should pick up.
2. Mark the step in `docs/PLAN.md` (`DONE (#PR, date)`, or what remains); add any new step or question that came up.
3. Record new decisions, traps and corrected mistakes in `docs/HANDBOOK.md` (sections 2, 4, 7); keep it under 200 lines.
4. Run `npm run check`, commit, and push the session's branch. Then say plainly what is merged, what is pushed but not merged, and what is waiting on the estimator.
