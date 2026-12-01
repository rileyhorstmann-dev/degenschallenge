# Retired points system — restore reference

Points are paused by Riley's request, not replaced with a different scoring competition. The active app should not calculate or display challenge points, rankings, point-earned badges, or scoring rules. Preserve underlying habit and participant logs.

## Last working scoring version

- Git commit: `b91826e05662adf7e4a33e69860d82b1d6fcc73b`
- This version includes the original scoring engine, Today goal checklists, leaderboard, weekly points, badges, and Rules UI.
- Inspect selectively with `git show b91826e:index.html`; do NOT restore the whole file over newer UI or roster changes. Never paste DEFAULT_PINS or Firebase credentials into documentation/chat.

## Original goal weights and weekly targets

- Strength training: 3 points per day checked; at least 30 minutes; target 2 times/week.
- Cardio: 3 points per day checked; at least 30 minutes medium-high effort; target 3 times/week.
- Water: 2 points per day checked; 64 oz; target 7 days/week.
- Clean eating: 5 points per day checked; target 6 days/week.
- Monday weigh-in: 2 points, Mondays only; target once/week.
- Daily bonus challenge: 1 point per day; target 7 days/week.
- Recovery and no-screen reminders earned zero points and had no checkboxes.

## Storage and scoring behavior

- Firestore: `challenge_state/spicy_sweaty_2026`, dated logs keyed `Person|YYYY-MM-DD`.
- Goal booleans: strength, cardio, water, clean, weigh, bonus.
- Scores were derived from log booleans, not stored totals. Overall totals filtered by CHALLENGE_START/CHALLENGE_END.
- Last configured scoring window: 2026-10-05 through 2026-11-03. Do not reactivate this stale window silently.
- Weeks ran Sunday–Saturday, anchored to selected date. Streaks remained alive through yesterday until today's first check-in.
- Old achievements included first check-in, 3/7-day streaks, per-habit weekly achievements, 40+ weekly points and 100 total points.
- Calendar tracking-only fields `_habitMove`, `_habitRecover`, `_habitAccountability` never earned points. Move could reflect legacy strength/cardio; water and clean shared booleans.

## If Riley asks to restore

1. Confirm intended round dates and whether old logs count.
2. Retrieve only needed calculations/goal definitions from the commit above.
3. Integrate scoring without silently reverting the two-tab UI, current roster, PIN flow, or calendar saves.
4. Test Monday-only scoring, weekly/date boundaries, no double counting, member isolation and legacy data compatibility.
5. Document the explicit decision before shipping.
