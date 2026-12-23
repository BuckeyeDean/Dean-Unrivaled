# Dean Family Unrivaled 3v3 — League Spec

- **App Name:** Dean Family Unrivaled 3v3
- **Version Tag:** Only on the **Rules** tab (never in the top header bar).
- **Config File:** `league-config.json` in repo root (with fallback inside `index.html`).
- **Scoring:** PTS 1.0, REB 1.2, AST 1.5, STL 3.0, BLK 3.0, TO -1.0, **GW 3.0**.
- **Roster Limits:** 9 Active + 1 IR; max 3 FA adds/week.
- **Draft:** Snake draft order: **Joey, Erin, Grace, David**. Hard cap of 36 picks (9 per team).
- **Lineups:** 4 slots (`G`, `W`, `F`, `UTIL`), multi-position eligible (`W/F`, etc.), `Saved` and `Carry-over` badges, IR players blocked from lineups, per-day lock + Commish override.
- **Roster Tab:** Shows `Pre` and `Rnk` (`—` when GP = 0), no owner parentheses next to team names, **Edit name** button opens a modal with **Save** and **Cancel**.
- **Trades & Transactions:** Directional wording (`[Team] receives [Player(s)]`); draft picks excluded from Transactions.
- **Scoreboard Playoffs:** Week 7 shows `#1 Seed vs #4 Seed` and `#2 Seed vs #3 Seed`; Week 8 shows `Semi 1 Winner vs Semi 2 Winner` and `Semi 1 Loser vs Semi 2 Loser`.
- **Modals:** Custom in-app modals for Drop confirmation and Full League Reset (no browser `confirm()`).
