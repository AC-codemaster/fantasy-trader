# Fantasy Trader — projection scorecard

Updated 2026-12-08T12:46:10Z.
Frozen, waiting for games: 2026 week 14 (464 players, frozen 2026-12-08T12:46:05Z).
Model parameters: version 4; 101 changes tested, 4 adopted, 0 reverted.

## Where we stand

- Model goal (vs FantasyPros Tuesday, same information): 6 of 6 weeks; miss lead 2.0% vs 3.0% target — not met yet
- Product goal (our page right before kickoff vs FantasyPros final, all the week's news): 6 of 6 weeks; miss lead 0.8% vs 3.0% target — not met yet
- vs FantasyPros Tuesday: average miss 5.59 vs 5.71 (-0.12 ± 0.07, n=973) → even (not significant); start/sit 56.4% vs 55.1% (+1.3 ± 1.1) → even (not significant)
- vs FantasyPros final, our page right before kickoff: average miss 5.54 vs 5.59 (-0.04 ± 0.06, n=994) → even (not significant); start/sit 55.9% vs 56.9% (-1.0 ± 0.9) → even (not significant)
- vs FantasyPros final, our model with hindsight availability: average miss 5.53 vs 5.59 (-0.06 ± 0.05, n=994) → even (not significant); start/sit 56.0% vs 56.9% (-0.9 ± 0.9) → even (not significant)
- News after Tuesday: knowing who played would have changed our miss by -0.07 pts (5.53 vs 5.60)

## Cumulative (fantasy-relevant players who played, PPR)

| Source | n | Avg miss | Actual − proj | RMSE | r | Rank corr | Start/sit % |
|---|---|---|---|---|---|---|---|
| Our page (Tuesday) | 995 | 5.60 | 1.05 | 7.27 | 0.49 | 0.418 | 55.9 |
| Our page right before kickoff | 995 | 5.54 | 0.87 | 7.16 | 0.51 | 0.428 | 55.9 |
| Our usage model (no expert blend) | 995 | 5.65 | 1.03 | 7.33 | 0.48 | 0.408 | 55.7 |
| Our page with hindsight availability | 995 | 5.53 | 0.61 | 7.10 | 0.52 | 0.423 | 56.0 |
| FantasyPros, Tuesday | 973 | 5.71 | -0.30 | 7.22 | 0.49 | 0.422 | 55.1 |
| FantasyPros, final | 994 | 5.59 | -0.33 | 7.01 | 0.53 | 0.446 | 56.9 |

## Kickers and defenses (ESPN standard scoring; not in the numbers above)

| Position | Weeks | n | Our miss | FP Tue | FP final | Rank corr ours vs FP final | Start/sit ours vs FP final |
|---|---|---|---|---|---|---|---|
| K | 4 | 66 | 3.21 | 3.18 | 3.08 | 0.321 vs 0.229 | 62.1 vs 58.4 |
| D/ST | 4 | 64 | 4.32 | 4.54 | 4.62 | 0.171 vs 0.064 | 55.9 vs 52.2 |

## By week

| Season-week | Status | Ours | Hindsight | FP Tue | FP final | Start/sit ours vs FP final |
|---|---|---|---|---|---|---|
| 2026-5 | final | 6.01 | 6.03 | 6.30 | 6.09 | 56.2 vs 56.2 |
| 2026-6 | final | 5.27 | 5.22 | 5.60 | 5.46 | 56.5 vs 56.7 |
| 2026-7 | final | 5.61 | 5.44 | 5.48 | 5.52 | 56.7 vs 56.7 |
| 2026-11 | final | 4.86 | 4.88 | 5.12 | 5.06 | 54.9 vs 57.4 |
| 2026-12 | final | 6.32 | 6.17 | 6.26 | 6.06 | 56.3 vs 56.7 |
| 2026-13 | final | 5.51 | 5.44 | 5.50 | 5.31 | 54.5 vs 57.7 |

## Rest of season (what trade values run on)

| Weeks ahead | n | Avg miss | Actual − proj | Rank corr ours | Rank corr FP ROS rank |
|---|---|---|---|---|---|
| 0 | 848 | 5.77 | 0.80 | 0.397 | 0.350 |
| 1 | 682 | 5.98 | 1.13 | 0.341 | 0.350 |
| 2 | 526 | 5.95 | 1.02 | 0.330 | 0.349 |
| 3 | 389 | 6.19 | 1.16 | 0.355 | 0.389 |
| 4 | 378 | 5.51 | 0.96 | 0.438 | 0.432 |
| 5 | 380 | 5.96 | 1.14 | 0.395 | 0.419 |
| 6 | 383 | 5.75 | 0.72 | 0.364 | 0.378 |
| 7 | 256 | 6.28 | 1.01 | 0.337 | 0.284 |
| 8 | 120 | 6.26 | 0.66 | 0.295 | 0.224 |

Rest-of-season average so far (576 player-freezes with 3+ games): miss 3.37, rank corr ours 0.539 vs FantasyPros 0.579

## Expert weights (rebuilt from the frozen parts, 995 players)

Current 0.20 / 0.25: miss 5.604. Best 0.40 / 0.60: 5.589 (-0.016 ± 0.018).

## Diagnostics (hindsight; actual − projection, + = projected too low)

- QB: 0.01 ± 0.59 (n=155; our miss 5.95 vs FP 6.03)
- RB: 1.39 ± 0.41 (n=301; our miss 5.50 vs FP 5.36)  ← flag
- WR: 0.57 ± 0.34 (n=388; our miss 5.61 vs FP 5.79)
- TE: -0.25 ± 0.48 (n=151; our miss 4.94 vs FP 5.07)
- K: -0.25 ± 0.49 (n=66; our miss 3.15 vs FP 3.08)
- DST: -1.08 ± 0.65 (n=64; our miss 4.32 vs FP 4.62)
- first game back: 2.00 ± 0.95 (n=48; our miss 5.12 vs FP 5.21)
- teammate out: role up 1+ pt: 1.01 ± 0.45 (n=265; our miss 5.77 vs FP 5.88)
- injury tag (Q/limited/DNP): 0.45 ± 0.59 (n=102; our miss 4.90 vs FP 5.12)
- 0-1 games this season: 0.28 ± 1.59 (n=14; our miss 5.00 vs FP 4.32)
- rookie (no NFL history): 0.85 ± 0.77 (n=87; our miss 5.39 vs FP 5.48)
- backup QB (depth 2+): 2.00 ± 2.05 (n=7; our miss 4.26 vs FP 4.18)
- veteran (RB 28+, WR/TE 30+, QB 35+): 0.67 ± 0.49 (n=190; our miss 4.82 vs FP 4.91)
- team expected 8%+ above its usual score: 0.82 ± 0.44 (n=340; our miss 5.81 vs FP 5.89)
- team expected 8%+ below its usual score: 0.01 ± 0.47 (n=282; our miss 5.14 vs FP 5.16)
- favored by 6+: 0.63 ± 0.54 (n=220; our miss 5.55 vs FP 5.60)
- underdog by 6+: 0.61 ± 0.52 (n=190; our miss 5.10 vs FP 5.01)
- we're 3+ pts above FantasyPros final: -2.51 ± 2.57 (n=13; our miss 7.22 vs FP 5.52)
- we're 3+ pts below FantasyPros final: 2.06 ± 0.68 (n=139; our miss 6.13 vs FP 6.07)  ← flag
- QB opportunities: actual − projected -0.23 ± 0.74; miss from volume 3.59 vs per-play 6.04 pts
- RB opportunities: actual − projected 1.56 ± 0.33; miss from volume 3.67 vs per-play 3.87 pts
- WR opportunities: actual − projected 0.43 ± 0.17; miss from volume 4.11 vs per-play 4.32 pts
- TE opportunities: actual − projected -0.10 ± 0.21; miss from volume 3.71 vs per-play 3.47 pts
- calibration: actual rises 0.88 per projected point (± 0.05; 1.00 = calibrated)

## Leans the improvement loop will test

- **RB level**: actual − projection +1.39 pts/player (±0.41, n=301) — parameters: team_prior, prior_games, K_ypc, K_rtd
- **we're 3+ pts below FantasyPros final**: actual − projection +2.06 (±0.68, n=139); FantasyPros -1.29 — parameters: none mapped
- **calibration**: actual rises 0.88 pts per projected pt (±0.05) — parameters: K_ypa, K_ptd, K_ypc, K_rtd, K_ypt, K_rectd, w1, w2
- **RB opportunities**: actual − projected carries+targets +1.56 (±0.33) — parameters: team_prior, decay, damp, prior_games

## Recent improvement-loop decisions

- 2026-12-08 passed, not adopted: expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3: -0.0070 (z -2.15)
- 2026-12-08 rejected: k_off 10 → 8: +0.0003 ± 0.0005 (z 0.67)
- 2026-12-08 rejected: k_off 10 → 12: -0.0002 ± 0.0004 (z -0.55)
- 2026-12-08 promoted: w1 0.7 → 0.6, w2 0.4 → 0.3: -0.0045 ± 0.0010 (z -4.54)
- 2026-12-08 rejected: blend2 0.5 → 0.6: +0.0002 ± 0.0003 (z 0.77)
- 2026-12-08 rejected: K_ypt 60 → 48: -0.0001 ± 0.0003 (z -0.42)
- 2026-12-08 rejected: w2 0.4 → 0.3: -0.0018 ± 0.0007 (z -2.7)
- 2026-12-08 rejected: w2 0.4 → 0.5: +0.0019 ± 0.0006 (z 3.1)

## Biggest misses, 2026 week 13

| Player | Ours | Hindsight | FP final | Actual | Opps proj → actual | Notes |
|---|---|---|---|---|---|---|
| Justin Jefferson (WR MIN) | 14.3 | 15.8 | 18.5 | 40.9 | 8.0 → 19 | teammate out: role up 1+ pt |
| Pat Bryant (WR DEN) | 5.4 | 5.4 | 7.9 | 31.5 | 2.9 → 8 |  |
| Shedeur Sanders (QB CLE) | 0.7 | 14.0 | 13.8 | 21.9 | 0.5 → 21 |  |
| Jayden Daniels (QB WAS) | 21.2 | 21.7 | 19.6 | 0.4 | 32.7 → 4 |  |
| Rome Odunze (WR CHI) | 10.0 | 11.6 | 11.9 | 29.9 | 5.8 → 7 |  |
| Jaxon Smith-Njigba (WR SEA) | 23.2 | 24.2 | 26.2 | 5.2 | 10.1 → 3 |  |
| Keenan Allen (WR SF) | 6.4 | 6.9 | 9.0 | 22.9 | 3.8 → 7 | veteran (RB 28+, WR/TE 30+, QB 35+) |
| Tyler Allgeier (RB ARI) | 5.6 | 7.0 | 11.7 | 21.8 | 5.9 → 31 | teammate out: role up 1+ pt |
| Carnell Tate (WR TEN) | 15.1 | 14.6 | 12.8 | 30.7 | 8.7 → 9 | teammate out: role up 1+ pt, rookie (no NFL history) |
| Saquon Barkley (RB PHI) | 9.1 | 10.7 | 11.4 | 23.8 | 11.7 → 14 | veteran (RB 28+, WR/TE 30+, QB 35+) |
| Zach Charbonnet (RB SEA) | 12.8 | 15.2 | 15.3 | 26.5 | 15.2 → 25 |  |
| Michael Penix Jr. (QB ATL) | 13.6 | 13.6 | 14.4 | 0.0 | 29.8 → 1 |  |
| Matthew Golden (WR GB) | 12.2 | 14.0 | 15.3 | 25.6 | 6.6 → 9 |  |
| Ja'Marr Chase (WR CIN) | 16.0 | 18.6 | 18.8 | 29.2 | 8.1 → 23 |  |
| Spencer Rattler (QB NO) | 0.2 | 8.3 | 13.6 | 13.1 | 0.6 → 24 | 0-1 games this season, backup QB (depth 2+) |
