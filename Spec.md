# Dean Family Unrivaled 3v3 — League Spec

- **App Name:** Dean Family Unrivaled 3v3
- **Version Tag:** Only on the **Rules** tab (never in the top header bar).
- **Config File:** `league-config.json` in repo root (with fallback inside `index.html`).
- **Scoring:** PTS 1.0, REB 1.2, AST 1.5, STL 3.0, BLK 3.0, TO -1.0, **GW 3.0**.
- **Roster Limits:** 9 Active + 1 IR; max 3 FA adds/week.
- **Draft:** Snake draft order: **Joey, Erin, Grace, David**. Hard cap of 36 picks (9 per team).
- **Lineups:** 4 slots (`G`, `W`, `F`, `UTIL`), multi-position eligible (`W/F`, etc.), `Saved` and `Carry-over` badges, IR players blocked from lineups, per-day lock + Commish override.
- **Roster Tab:** Shows `Pre` and `Rnk` (`—` when GP = 0), no owner parentheses next to team names, **Edit name** button opens a modal with **Save** and **Cancel**.
- **Trades & Transactions:** Directional wording (`[Team] receives [Player(s)]`); draft picks excluded from Transactions; Free Agent adds/drop-adds use added.
- **Scoreboard Playoffs:** Week 7 shows `#1 Seed vs #4 Seed` and `#2 Seed vs #3 Seed`; Week 8 shows `Semi 1 Winner vs Semi 2 Winner` and `Semi 1 Loser vs Semi 2 Loser`.
- **Modals:** Custom in-app modals for Drop confirmation and Full League Reset (no browser `confirm()`).
## UI & Transaction Copy Updates
- **IR Activation Transaction Log:** Format as `<Team> Activates <Player> from IR`.
- **Free Agents Header:** Remove the `Immediate add to ...` prefix; keep `Current Week <N> add limit: <Used>/<Max>`.
- **Lineup Lock Rule:** All games on a given day lock at that day's first game tip-off.
## Box Scores Tab Controls & Import Behavior
- **Controls:** Retain the `Game Date` picker for batch stat imports (`state.stats[dateStr]`) alongside a separate `Week` selector (`1`–`6`) and **Calculate Week Wins** button for finalizing regular-season W/L records (`state.weekResults`).
- **Batch Import & Retry:** Full-day box scores are pasted in one batch. Successfully matched players are removed from the input box; unmatched or malformed lines remain for immediate correction and re-import (leaving the box blank when all lines succeed).
- **Name Matching:** Strip accents/diacritics and ignore case when matching player names (e.g., `Marine Johannes` matches `Marine Johannès`; `Temi Fagbenle` matches `Temi Fágbénlé`).
- **Date Validation:** Validate `dateStr` against scheduled season game dates and warn/confirm or block off-day dates before importing.
## Week Finalization, Standings & Tiebreakers
- **Standings W/L Finalization:** Regular-season W/L records are derived exclusively from finalized entries in `state.weekResults` (never automatically from live/partial scores). Points For (`PF`) and Points Against (`PA`) continue updating live from `getTeamWeekScore`.
- **Calculate Week Wins Action:** Validates that every scheduled day in the selected week has stats in `state.stats`, resolves ties using the 6-step tiebreaker, saves the result to `state.weekResults`, and overwrites the prior result if re-run after a stat correction.
- **Matchup Tiebreaker Order:** Tied matchups resolve in strict order:
  1. Most `GW` (game-winning shots)
  2. Most Stocks (`STL + BLK`)
  3. Most `AST`
  4. Most `REB`
  5. Most `PTS`
  6. Owner priority: `Grace` → `Erin` → `Joey` → `David` *(enforced in code; hidden from the Rules tab display)*
