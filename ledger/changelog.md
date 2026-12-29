# Model changelog

Every change to the live model's parameters, newest last. Written by the weekly improvement loop
(improve/improve.py) when a change passes the gate or is reverted after probation; structural changes
made by the improvement agent are logged here too. The full record of every experiment, including the
rejected ones, is ledger/experiments.jsonl.

## 2026-10-09 — parameters v1: starting point

Constants as of Oct 9, 2026 (backtested Oct 5 and Oct 8): prior_games 3, prior_moved 1.5, vet_prior 0.6,
team_prior 3, decay 0.9, blend2 0.5, w1 0.8, w2 0.4, low_target 2, shrinkage K as before, damp 0.3,
ret_disc 0.85, env_scale 1, expertWeight 0.2, weeklyExpert 0.25. Backtest: average miss 5.200 on 7,931
player-games (2024 wk 3–18, 2025 wk 3–18, 2026 wk 2–4).

## 2026-10-10 — parameters v2: damp 0.3 → 0.35, env_scale 1 → 1.1, w1 0.8 → 0.7, low_target 2 → 2.25

Backtest: average miss 5.200 → 5.190 on 7,931 player-games (-0.0091 ± 0.0017, z -5.52; by season 2024 -0.005, 2025 -0.013, 2026 -0.012). Source: bundle of significant single steps. On probation: re-checked on the weeks played from 2026-w05 on.

## 2026-10-12 — structural: rookie_prior (not active until the gate adopts it)

Drafted rookies had no usage or efficiency prior (QBs: depth chart only). New rookie-prior model
(`docs/rookie-model.md`): share of team carries/targets and per-opportunity efficiency from draft slot, fitted on
earlier classes only (college production, combine, age and landing spot were tested and did not beat draft slot).
Holdout 2019–25: rookie PPR/G miss 3.02 (pick-only points curve 2.96). New builder parameter `rookie_prior`, value 0
(= the old model: neutral check OK, db.json identical), marked new. Dry run: 0 → 0.25 −0.0093 ± 0.0028 (z −3.31),
passes; the Tuesday loop decides. Also: constants moved to `params/annual.json` (version 1 = old values, identical
output), and improve.py now saves the live parameters' champion predictions after an adoption.

## 2026-10-13 — parameters v3: rookie_prior 0 → 0.25

Backtest: average miss 5.208 → 5.199 on 8,117 player-games (-0.0095 ± 0.0028, z -3.44; by season 2024 -0.009, 2025 -0.004, 2026 -0.034). Source: new parameter. On probation: re-checked on the weeks played from 2026-w06 on.

## 2026-10-17 — repo sync: the Oct 13 run's commit never reached GitHub

The Tuesday run of Oct 13 adopted v3, published the page (version 1791900897-3d9a) and the scorecard and mirrored the
changelog to the project, but its commit was never pushed, so main stayed on v2 and had no Week 6 freeze (the Saturday
run of Oct 17 stopped for that reason). Restored from the published page: params/params.json v3 (identical to the
page's embedded parameter file), the entry above, the probation entry in ledger/state.json, and one recovered row in
ledger/experiments.jsonl for the adoption (that run's other experiment rows are lost). The Week 6 Tuesday freeze was
rebuilt from the same published page with its original freeze time (`freeze --now`), which reproduces exactly what
that page showed; the FantasyPros snapshot is the one DynastyProcess had at that time. Runbooks now check that the
push landed.

## 2026-10-17 — structural (projections unchanged): start/sit distributions, NFL injury report, pre-kickoff refreshes

Asked for by the user: a start/sit tool on the weekly points model and a floor-vs-ceiling tool, refreshed with the
best injury news right before Thursday night and Sunday games.
- Weekly points distributions: a simulation of each game on the projection's own expected stat line (shared
  passing environment and script, team volume and efficiency, role shocks re-split inside the team, early exits,
  Poisson plays, gamma yards with per-play spread measured from box scores, a QB's passing = his receivers'
  receiving). `dist/` (reference simulation, fit, checks), `params/dist.json` v1, engine `simWeek` / `startSit` /
  `needCalc`, page tab Start/Sit, `docs/start-sit.md`. Holdout (fit 2024, test 2025-26): CRPS 3.654 vs 3.700 for a
  role-blind baseline, better at every position and in standard scoring (not fitted on); actual scores below the
  simulated 10/50/90th percentiles 9.4/52.4/90.2% of the time. Chance he plays from 2023-25 injury reports
  (Questionable: 94% full practice, 75% limited, 55% none; QBs far lower). Finding: at the same position and
  projection, usage style doesn't reliably change a player's real spread (under 5%), so the page shows floors and
  ceilings but no "high floor / high ceiling" labels. Projections unchanged: neutral check OK (13,701 player-weeks,
  max difference 0.00005); `data/backtest/champion.*` refreshed for parameters v3.
- Builder (db v6): this week's game status `gs`, last practice `pr`, game-day `gd` from a new `gameday.json`
  (inactives), `DB.opp`, `DB.kick`, `DB.gameday`. The NFL's own Out and Doubtful designations for the current week
  now count as missing the game even without a CBS row (news, not formula: the backtest takes availability from
  who played). Every existing field identical otherwise (checked on the Oct 17 build).
- Scorecard: several pre-kickoff snapshots per week (`freeze --tag late-thu|late-sun|...`); the "late" view uses,
  for each player, the latest snapshot frozen before his kickoff.
- Runbooks: `gameday.md` (Thursday ~6:52 pm and Sunday ~11:37 am ET, after inactives) replaces the Saturday run;
  `weekly.md` recalibrates the distribution means after the improvement loop (5b) and checks the push landed;
  `annual-refit.md` refits the distributions (7b).
- Scheduled pre-kickoff runs: Thursday 6:52 pm, Sunday 8:07 am (international weeks only), Sunday 11:37 am ET,
  plus one-time runs for this season's other game days (Wed Nov 25, Thanksgiving daytime, Fri Nov 27, Sat Dec 19,
  Christmas); `weekly.md` step 10b creates any that are missing (flexed Saturday games, later seasons). On Oct 17 the
  Sunday task was also fired once as a Saturday catch-up (`late-sat`) to publish the new page.

## 2026-10-19 — added (user request): kickers and team defenses; offense projections unchanged

Asked for by the user: kickers and D/ST in the model. Notes in `docs/kdst.md`.
- Model (`pipeline/kdst.py`, one implementation for the builder, the backtest and grading): per team-week expected
  stat lines from the Vegas lines and shrunk team/kicker/defense histories (kicker: PAT and field-goal volume on the
  implied total and spread, distance mix and make rates per distance; D/ST: sacks/INT/fumble recoveries on the
  opponent's implied total and spread with both sides' factors, return TDs, blocked kicks, defensive TDs from
  takeaways, points-allowed tier chances from the empirical spread around the line, yards-allowed tiers). Backtest
  2024-26 (2,163 player-games, ESPN standard): D/ST miss 4.62 vs 5.10 for each defense's season average, kickers
  3.76 vs 3.90 (3.81 league average).
- Builder (db v7): 32 D/ST (`DST-<team>`, ESPN id −16000 − team id) and each team's kicker, `kw` weekly lines,
  `s`/`f`/`s25`/`s24`, FantasyPros ROS / weekly / overall / preseason ranks and roster % (defenses matched by team),
  `DB.kdst`. Bug fix found on the way: the roster came from the newest weekly-roster file's week only, and teams on
  bye have no rows that week, so every player on a team on bye was dropped (the Oct 13 page had no CAR or KC
  players; Oct 18's no CIN, DET, MIA, MIN). Each team's newest roster week is used now. Every other player's `m`,
  `a`, `s`, `f`, `sh`, `mx`, `ij` identical on the Oct 19 inputs; only the bye teams' "other" buckets change.
- Engine and page: K and D/ST lineup slots (default 1 each; never flex or superflex), league scoring for both
  (ESPN import reads the league's rules), trade value from the QB/TE rank ladder (near zero: the overall rankings
  list few kickers and defenses), left out of the trade finder, start/sit simulation (`simKd`: PATs follow the
  offense's simulated TDs, points and yards allowed follow the opposing offense; spreads and links fitted on
  2022-25 box scores, `params/dist.json` kdst), K/D-ST breakdowns, League-tab scoring and slots, Method section 1b.
  Saved leagues get K and D/ST slots and ESPN standard scoring until re-imported; ESPN imports kept as slotsK/slotsDST
  migrate.
- Scorecard: kickers and defenses frozen and graded (ESPN standard) from the Week 7 freeze on, in their own section;
  headline metrics and goals stay QB/RB/WR/TE.
- Improvement loop: twelve K/DST settings (`params.json`, `"eval": "kdst"`, at the values a sweep on the backtest
  chose) tested on `backtest/kdst_backtest.py` with the same gate, up to 3 a run; still at most one adopted change a
  week. Offense neutral check OK (13,701 player-weeks, max difference 0.00005); K/DST champion saved
  (`data/backtest/kdst_champion.*`).
- Tests: 16 (new: engine K/DST behaviour on a fixed build `tests/fixtures/db-kdst-w06.json`, builder output, the
  K/DST replay vs naive references).

## 2026-10-20 — fix (user report): ESPN import of kicker and D/ST scoring; projections unchanged

A league imported from ESPN showed the Chiefs D/ST at 0.7 and Will Reichard at 6.7 for Week 7. The model's
projections were right (ESPN standard: 5.7 and 9.8); the import was not. ESPN keeps D/ST rules as an override on
the D/ST lineup slot (`pointsOverrides["16"]`, `points` 0) and FG 50–59 as stat 198; `parseKdScoring` read
`points` only and knew 74 (50+), so the league scored defenses on touchdowns alone and 50–59-yard kicks at 0.
Now the slot override comes first, 198/199/200, 201–203, 75/78/81/84/87 and the D/ST points-allowed tiers
188–196 are read, and overlapping rules add up. The test uses ESPN's real shape (fetched from the league). The
saved league (espn-1647180066) had its K/DST rules corrected to the league's; other imported leagues: re-import.

## 2026-10-20 — structural: Waivers tab (no change to projections or trade values)

New tab ranking free agents for one team (`docs/waivers.md`): lineup points added this week (against the lineup you
have) and the rest of the season (against the streamer, with him off the wire), against the best drop; upside from a
bank of past free agents' projection paths (2022–25, the live model replayed weekly through a new per-team hook in
`backtest_core.project`, which leaves its output unchanged: week 8 of 2025 matches the champion to 5e-5); week weights
from a season simulation of your title chances; a hold horizon from roster room and upcoming fill-ins; FAAB bids.
Held out: breakout chances calibrated; stash-zone rank correlation 0.28 vs 0.22 for the projection. New engine
settings `bench`, `ir`, `playoffTeams` (ESPN import fills them); `usageModel` also returns each player's week-0 pool
denominators. Projections, trade values and the archived engines are unchanged (tests: page parity with the Week 5
engine, trade regressions).

## 2026-11-24 — parameters v4: expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3

Graded live weeks: -0.0090 ± 0.0044 pts (z -2.03, 4 weeks). Leagues that follow the model's expert defaults pick this up.

**Withdrawn the same day:** `tests/run_tests.py` failed with v4 (`trade_engine_regressions`: the trade finder's sample
league found 6 deals that help both teams, needs 10, and no lopsided deals when asked). Parameters stay at v3; the
change is not on probation.

## 2026-12-08 — parameters v4: w1 0.7 → 0.6, w2 0.4 → 0.3

Backtest: average miss 5.191 → 5.187 on 9,879 player-games (-0.0045 ± 0.0010, z -4.54; by season 2024 -0.003, 2025 -0.003, 2026 -0.009). Source: bundle of significant single steps. On probation: re-checked on the weeks played from 2026-w14 on.

## 2026-12-15 — structural: rb_conc (not active until the gate adopts it)

Lean: **RB level** flagged on the hindsight basis in each of the last 3 graded weeks (actual − projection +1.65 ± 0.46
after week 12, +1.39 ± 0.41 after week 13, +1.32 ± 0.38 after week 14 pts/player), with **RB opportunities** alongside it
(+1.58, +1.56, +1.49 carries+targets). Its mapped parameters (team_prior, prior_games, K_ypc, K_rtd; also decay and damp)
were tested in both directions on 2026-11-17 and 2026-11-24 without an adoption. Since team pools are fixed and the
lean is on fantasy-relevant backs who played, the work looks too evenly spread inside backfields.
Idea: `rb_conc`, an exponent on each team's RB carry and target share weights, rescaled so the backs' total share is
unchanged (1 = as fitted; > 1 moves work from backups to the lead back). In `pipeline/build_db.py` and
`backtest/backtest_core.py` (same `rb_concentrate`), mapped in `tools/ftlib.py`. Checks: tests 18/18; neutral check OK
for both replays (after refreshing the stale offense champion with a dry run of the unchanged code: nflverse had
revised past weeks); db.json identical (m, a, s, f) for all 501 players; `--only rb_conc --dry-run` ran (1.1: +0.0022,
z 1.14; 0.9: +0.0019, z 0.89 — neither passes yet).

## 2026-12-15 — parameters v5: expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3

Graded live weeks: -0.0058 ± 0.0029 pts (z -2.03, 7 weeks). Leagues that follow the model's expert defaults pick this up.

**Withdrawn the same day:** `tests/run_tests.py` failed with v5 (`trade_engine_regressions`: the trade finder's sample
league found 6 deals that help both teams, needs 10, and no lopsided deals when asked — the same failure as on
2026-11-24). Parameters stay at v4; the change is not on probation.

## 2026-12-22 — parameters v5: expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3

Graded live weeks: -0.0056 ± 0.0026 pts (z -2.14, 8 weeks). Leagues that follow the model's expert defaults pick this up.

Withdrawn the same day: tests failed with v5 (`trade_engine_regressions`: trade finder, sample league, 6 deals that
help both teams, needs 10; same as 2026-11-24 and 2026-12-15). Parameters stay at v4.

## 2026-12-29 — parameters v5: w1 0.6 → 0.5, w2 0.3 → 0.2

Backtest: average miss 5.184 → 5.179 on 10,595 player-games (-0.0044 ± 0.0012, z -3.75; by season 2024 -0.002, 2025 -0.003, 2026 -0.009). Source: bundle of significant single steps. On probation: re-checked on the weeks played from 2026-w17 on.
