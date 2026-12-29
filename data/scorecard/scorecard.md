# Fantasy Trader — projection scorecard

Updated 2026-12-29T12:46:23Z.
Frozen, waiting for games: 2026 week 17 (503 players, frozen 2026-12-29T12:46:16Z).
Model parameters: version 5; 135 changes tested, 7 adopted, 0 reverted.

## Where we stand

- Model goal (vs FantasyPros Tuesday, same information): 9 of 6 weeks; miss lead 1.4% vs 3.0% target — not met yet
- Product goal (our page right before kickoff vs FantasyPros final, all the week's news): 9 of 6 weeks; miss lead 0.0% vs 3.0% target — not met yet
- vs FantasyPros Tuesday: average miss 5.56 vs 5.64 (-0.08 ± 0.06, n=1484) → even (not significant); start/sit 55.6% vs 54.7% (+1.0 ± 0.9) → even (not significant)
- vs FantasyPros final, our page right before kickoff: average miss 5.52 vs 5.52 (-0.00 ± 0.05, n=1507) → even (not significant); start/sit 55.2% vs 56.9% (-1.7 ± 0.8) → behind
- vs FantasyPros final, our model with hindsight availability: average miss 5.50 vs 5.52 (-0.03 ± 0.05, n=1507) → even (not significant); start/sit 55.4% vs 56.9% (-1.5 ± 0.8) → even (not significant)
- News after Tuesday: knowing who played would have changed our miss by -0.07 pts (5.50 vs 5.57)

## Cumulative (fantasy-relevant players who played, PPR)

| Source | n | Avg miss | Actual − proj | RMSE | r | Rank corr | Start/sit % |
|---|---|---|---|---|---|---|---|
| Our page (Tuesday) | 1508 | 5.57 | 1.19 | 7.22 | 0.49 | 0.401 | 55.3 |
| Our page right before kickoff | 1508 | 5.52 | 1.03 | 7.13 | 0.50 | 0.410 | 55.2 |
| Our usage model (no expert blend) | 1508 | 5.61 | 1.19 | 7.27 | 0.48 | 0.395 | 55.3 |
| Our page with hindsight availability | 1508 | 5.50 | 0.68 | 7.06 | 0.51 | 0.405 | 55.4 |
| FantasyPros, Tuesday | 1484 | 5.64 | -0.23 | 7.13 | 0.49 | 0.411 | 54.7 |
| FantasyPros, final | 1507 | 5.52 | -0.31 | 6.93 | 0.52 | 0.440 | 56.9 |

## Kickers and defenses (ESPN standard scoring; not in the numbers above)

| Position | Weeks | n | Our miss | FP Tue | FP final | Rank corr ours vs FP final | Start/sit ours vs FP final |
|---|---|---|---|---|---|---|---|
| K | 7 | 118 | 3.38 | 3.27 | 3.22 | 0.211 vs 0.180 | 57.8 vs 56.1 |
| D/ST | 7 | 111 | 4.24 | 4.28 | 4.33 | 0.062 vs 0.003 | 51.8 vs 49.9 |

## By week

| Season-week | Status | Ours | Hindsight | FP Tue | FP final | Start/sit ours vs FP final |
|---|---|---|---|---|---|---|
| 2026-5 | final | 6.01 | 6.03 | 6.30 | 6.09 | 56.2 vs 56.2 |
| 2026-6 | final | 5.27 | 5.22 | 5.60 | 5.46 | 56.5 vs 56.7 |
| 2026-7 | final | 5.61 | 5.44 | 5.48 | 5.52 | 56.7 vs 56.7 |
| 2026-11 | final | 4.86 | 4.88 | 5.12 | 5.06 | 54.9 vs 57.4 |
| 2026-12 | final | 6.32 | 6.17 | 6.26 | 6.06 | 56.3 vs 56.7 |
| 2026-13 | final | 5.51 | 5.44 | 5.50 | 5.31 | 54.5 vs 57.7 |
| 2026-14 | final | 5.45 | 5.34 | 5.48 | 5.40 | 57.2 vs 56.4 |
| 2026-15 | final | 5.73 | 5.54 | 5.45 | 5.31 | 51.4 vs 58.4 |
| 2026-16 | final | 5.34 | 5.42 | 5.62 | 5.50 | 53.6 vs 55.8 |

## Rest of season (what trade values run on)

| Weeks ahead | n | Avg miss | Actual − proj | Rank corr ours | Rank corr FP ROS rank |
|---|---|---|---|---|---|
| 0 | 1292 | 5.69 | 0.92 | 0.385 | 0.341 |
| 1 | 1137 | 5.83 | 1.30 | 0.355 | 0.334 |
| 2 | 971 | 5.79 | 1.22 | 0.348 | 0.332 |
| 3 | 833 | 5.89 | 1.33 | 0.362 | 0.349 |
| 4 | 675 | 5.53 | 0.97 | 0.429 | 0.407 |
| 5 | 524 | 5.79 | 0.98 | 0.384 | 0.379 |
| 6 | 381 | 5.76 | 0.75 | 0.359 | 0.375 |
| 7 | 385 | 6.16 | 1.39 | 0.322 | 0.260 |
| 8 | 387 | 5.92 | 1.15 | 0.313 | 0.297 |
| 9 | 408 | 5.70 | 1.02 | 0.329 | 0.344 |
| 10 | 275 | 5.74 | 0.48 | 0.305 | 0.365 |
| 11 | 138 | 5.54 | 0.02 | 0.348 | 0.275 |

Rest-of-season average so far (1088 player-freezes with 3+ games): miss 3.29, rank corr ours 0.551 vs FantasyPros 0.531

## Expert weights (rebuilt from the frozen parts, 1508 players)

Current 0.20 / 0.25: miss 5.571. Best 0.40 / 0.60: 5.561 (-0.011 ± 0.013).

## Diagnostics (hindsight; actual − projection, + = projected too low)

- QB: -0.01 ± 0.49 (n=229; our miss 6.03 vs FP 6.09)
- RB: 1.28 ± 0.33 (n=459; our miss 5.38 vs FP 5.20)  ← flag
- WR: 0.79 ± 0.29 (n=588; our miss 5.67 vs FP 5.81)  ← flag
- TE: -0.08 ± 0.38 (n=232; our miss 4.77 vs FP 4.88)
- K: -0.38 ± 0.38 (n=118; our miss 3.29 vs FP 3.22)
- DST: -0.41 ± 0.49 (n=111; our miss 4.24 vs FP 4.33)
- first game back: 1.16 ± 0.75 (n=70; our miss 4.90 vs FP 5.22)
- teammate out: role up 1+ pt: 0.85 ± 0.39 (n=345; our miss 5.60 vs FP 5.73)
- injury tag (Q/limited/DNP): 0.32 ± 0.49 (n=164; our miss 4.99 vs FP 5.18)
- 0-1 games this season: 0.20 ± 1.49 (n=15; our miss 4.73 vs FP 4.39)
- rookie (no NFL history): 0.96 ± 0.59 (n=142; our miss 5.36 vs FP 5.50)
- backup QB (depth 2+): 2.02 ± 1.73 (n=9; our miss 4.28 vs FP 4.16)
- veteran (RB 28+, WR/TE 30+, QB 35+): 0.31 ± 0.39 (n=276; our miss 4.65 vs FP 4.79)
- team expected 8%+ above its usual score: 1.00 ± 0.37 (n=500; our miss 5.79 vs FP 5.80)
- team expected 8%+ below its usual score: -0.04 ± 0.38 (n=372; our miss 5.03 vs FP 5.03)
- favored by 6+: 0.72 ± 0.43 (n=308; our miss 5.50 vs FP 5.50)
- underdog by 6+: 0.78 ± 0.42 (n=260; our miss 4.99 vs FP 4.93)
- we're 3+ pts above FantasyPros final: -2.92 ± 2.03 (n=17; our miss 6.60 vs FP 5.56)
- we're 3+ pts below FantasyPros final: 2.19 ± 0.52 (n=234; our miss 6.21 vs FP 6.02)  ← flag
- QB opportunities: actual − projected -0.24 ± 0.56; miss from volume 3.31 vs per-play 6.06 pts
- RB opportunities: actual − projected 1.80 ± 0.27; miss from volume 3.69 vs per-play 3.81 pts
- WR opportunities: actual − projected 0.44 ± 0.14; miss from volume 4.16 vs per-play 4.27 pts
- TE opportunities: actual − projected 0.25 ± 0.17; miss from volume 3.74 vs per-play 3.51 pts
- calibration: actual rises 0.87 per projected point (± 0.04; 1.00 = calibrated)

## Leans the improvement loop will test

- **RB level**: actual − projection +1.28 pts/player (±0.33, n=459) — parameters: team_prior, prior_games, K_ypc, K_rtd
- **WR level**: actual − projection +0.79 pts/player (±0.29, n=588) — parameters: prior_games, K_ypt, K_rectd, decay
- **we're 3+ pts below FantasyPros final**: actual − projection +2.19 (±0.52, n=234); FantasyPros -1.18 — parameters: none mapped
- **calibration**: actual rises 0.87 pts per projected pt (±0.04) — parameters: K_ypa, K_ptd, K_ypc, K_rtd, K_ypt, K_rectd, w1, w2
- **RB opportunities**: actual − projected carries+targets +1.80 (±0.27) — parameters: team_prior, decay, damp, prior_games

## Recent improvement-loop decisions

- 2026-12-29 passed, not adopted: expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3: -0.0049 (z -2.05)
- 2026-12-29 rejected: k_st 40 → 32: +0.0001 ± 0.0002 (z 0.71)
- 2026-12-29 rejected: k_st 40 → 50: -0.0001 ± 0.0001 (z -0.65)
- 2026-12-29 promoted: w1 0.6 → 0.5, w2 0.3 → 0.2: -0.0044 ± 0.0012 (z -3.75)
- 2026-12-29 rejected: prior_moved 1.5 → 1.75: +0.0007 ± 0.0004 (z 1.64)
- 2026-12-29 rejected: damp 0.35 → 0.3: +0.0022 ± 0.0007 (z 2.97)
- 2026-12-29 rejected: w2 0.3 → 0.2: -0.0019 ± 0.0008 (z -2.41)
- 2026-12-29 rejected: w2 0.3 → 0.4: +0.0022 ± 0.0007 (z 3.23)

## Biggest misses, 2026 week 16

| Player | Ours | Hindsight | FP final | Actual | Opps proj → actual | Notes |
|---|---|---|---|---|---|---|
| Samaje Perine (RB CIN) | 6.3 | 9.2 | 9.0 | 31.6 | 7.6 → 24 | injury tag (Q/limited/DNP), veteran (RB 28+, WR/TE 30+, QB 35+) |
| Pat Bryant (WR DEN) | 8.3 | 8.3 | 14.2 | 27.1 | 4.1 → 11 |  |
| Sean Tucker (RB TB) | 3.3 | 5.7 | 16.1 | 21.9 | 3.8 → 34 |  |
| Audric Estime (RB NO) | 5.4 | 5.4 | 8.3 | 23.7 | 7.0 → 18 |  |
| Savion Williams (WR GB) | 4.9 | 5.5 | 8.5 | 22.5 | 3.4 → 8 |  |
| George Pickens (WR DAL) | 14.0 | 14.9 | 14.7 | 31.3 | 7.9 → 15 |  |
| Brock Purdy (QB SF) | 19.0 | 19.3 | 20.4 | 2.6 | 29.5 → 33 |  |
| Caleb Douglas (WR MIA) | 10.1 | 9.2 | 10.4 | 26.0 | 6.1 → 13 | teammate out: role up 1+ pt, rookie (no NFL history) |
| Antonio Williams (WR WAS) | 6.6 | 7.4 | 9.3 | 21.3 | 4.0 → 6 | rookie (no NFL history) |
| Garrett Wilson (WR NYJ) | 11.7 | 11.7 | 14.4 | 25.6 | 6.8 → 8 |  |
| Emeka Egbuka (WR TB) | 9.1 | 9.7 | 10.3 | 22.9 | 5.7 → 9 |  |
| Khalil Shakir (WR BUF) | 9.7 | 10.3 | 12.4 | 23.3 | 5.4 → 10 |  |
| Jacory Croskey-Merritt (RB WAS) | 8.0 | 8.6 | 8.8 | 21.2 | 11.7 → 24 |  |
| Marvin Harrison Jr. (WR HOU) | 6.7 | 8.0 | 8.7 | 18.6 | 3.9 → 8 |  |
| Parker Washington (WR JAX) | 13.3 | 13.5 | 16.5 | 1.4 | 7.1 → 7 |  |
