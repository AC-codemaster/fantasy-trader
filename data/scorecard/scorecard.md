# Fantasy Trader — projection scorecard

Updated 2026-12-01T12:44:31Z.
Frozen, waiting for games: 2026 week 13 (436 players, frozen 2026-12-01T12:44:27Z).
Model parameters: version 3; 88 changes tested, 3 adopted, 0 reverted.

## Where we stand

- Model goal (vs FantasyPros Tuesday, same information): 5 of 6 weeks; miss lead 2.5% vs 3.0% target (significant) — not met yet
- Product goal (our page right before kickoff vs FantasyPros final, all the week's news): 5 of 6 weeks; miss lead 1.2% vs 3.0% target — not met yet
- vs FantasyPros Tuesday: average miss 5.61 vs 5.75 (-0.14 ± 0.07, n=809) → ahead; start/sit 56.7% vs 54.8% (+1.9 ± 1.0) → even (not significant)
- vs FantasyPros final, our page right before kickoff: average miss 5.57 vs 5.64 (-0.07 ± 0.06, n=828) → even (not significant); start/sit 56.0% vs 56.7% (-0.7 ± 1.0) → even (not significant)
- vs FantasyPros final, our model with hindsight availability: average miss 5.55 vs 5.64 (-0.09 ± 0.06, n=828) → even (not significant); start/sit 56.5% vs 56.7% (-0.2 ± 0.8) → even (not significant)
- News after Tuesday: knowing who played would have changed our miss by -0.07 pts (5.55 vs 5.62)

## Cumulative (fantasy-relevant players who played, PPR)

| Source | n | Avg miss | Actual − proj | RMSE | r | Rank corr | Start/sit % |
|---|---|---|---|---|---|---|---|
| Our page (Tuesday) | 829 | 5.62 | 1.07 | 7.25 | 0.51 | 0.420 | 56.1 |
| Our page right before kickoff | 829 | 5.58 | 0.91 | 7.17 | 0.52 | 0.429 | 56.0 |
| Our usage model (no expert blend) | 829 | 5.67 | 1.04 | 7.30 | 0.50 | 0.410 | 55.9 |
| Our page with hindsight availability | 829 | 5.55 | 0.69 | 7.10 | 0.53 | 0.428 | 56.5 |
| FantasyPros, Tuesday | 809 | 5.75 | -0.22 | 7.24 | 0.50 | 0.425 | 54.8 |
| FantasyPros, final | 828 | 5.64 | -0.26 | 7.04 | 0.53 | 0.446 | 56.7 |

## Kickers and defenses (ESPN standard scoring; not in the numbers above)

| Position | Weeks | n | Our miss | FP Tue | FP final | Rank corr ours vs FP final | Start/sit ours vs FP final |
|---|---|---|---|---|---|---|---|
| K | 3 | 50 | 3.15 | 3.11 | 3.02 | 0.307 vs 0.246 | 58.8 vs 58.8 |
| D/ST | 3 | 48 | 4.57 | 4.93 | 5.08 | 0.264 vs 0.143 | 59.1 vs 54.5 |

## By week

| Season-week | Status | Ours | Hindsight | FP Tue | FP final | Start/sit ours vs FP final |
|---|---|---|---|---|---|---|
| 2026-5 | final | 6.01 | 6.03 | 6.30 | 6.09 | 56.2 vs 56.1 |
| 2026-6 | final | 5.27 | 5.22 | 5.60 | 5.46 | 56.5 vs 56.7 |
| 2026-7 | final | 5.61 | 5.44 | 5.48 | 5.52 | 56.7 vs 56.7 |
| 2026-11 | final | 4.86 | 4.88 | 5.12 | 5.06 | 54.9 vs 57.4 |
| 2026-12 | final | 6.32 | 6.17 | 6.26 | 6.06 | 56.3 vs 56.7 |

## Rest of season (what trade values run on)

| Weeks ahead | n | Avg miss | Actual − proj | Rank corr ours | Rank corr FP ROS rank |
|---|---|---|---|---|---|
| 0 | 696 | 5.78 | 0.76 | 0.408 | 0.352 |
| 1 | 549 | 5.98 | 1.19 | 0.356 | 0.363 |
| 2 | 392 | 5.93 | 1.05 | 0.346 | 0.372 |
| 3 | 390 | 6.19 | 1.15 | 0.357 | 0.390 |
| 4 | 379 | 5.50 | 0.95 | 0.439 | 0.434 |
| 5 | 381 | 5.96 | 1.12 | 0.396 | 0.421 |
| 6 | 262 | 5.58 | 0.91 | 0.385 | 0.404 |
| 7 | 139 | 6.39 | 1.33 | 0.302 | 0.283 |

Rest-of-season average so far (469 player-freezes with 3+ games): miss 3.19, rank corr ours 0.584 vs FantasyPros 0.638

## Expert weights (rebuilt from the frozen parts, 829 players)

Current 0.20 / 0.25: miss 5.622. Best 0.30 / 0.60: 5.608 (-0.014 ± 0.017).

## Diagnostics (hindsight; actual − projection, + = projected too low)

- QB: 0.23 ± 0.64 (n=129; our miss 5.81 vs FP 5.90)
- RB: 1.65 ± 0.46 (n=251; our miss 5.72 vs FP 5.59)  ← flag
- WR: 0.51 ± 0.36 (n=323; our miss 5.48 vs FP 5.73)
- TE: -0.27 ± 0.55 (n=126; our miss 5.13 vs FP 5.26)
- K: -0.14 ± 0.55 (n=50; our miss 3.14 vs FP 3.02)
- DST: -1.46 ± 0.77 (n=48; our miss 4.57 vs FP 5.08)
- first game back: 2.56 ± 1.08 (n=36; our miss 5.23 vs FP 5.48)
- teammate out: role up 1+ pt: 0.97 ± 0.49 (n=234; our miss 5.80 vs FP 6.00)
- injury tag (Q/limited/DNP): 0.57 ± 0.64 (n=86; our miss 4.98 vs FP 5.22)
- 0-1 games this season: -0.07 ± 1.68 (n=13; our miss 5.02 vs FP 4.61)
- rookie (no NFL history): 0.98 ± 0.89 (n=72; our miss 5.63 vs FP 5.64)
- backup QB (depth 2+): 1.54 ± 2.37 (n=6; our miss 4.18 vs FP 4.78)
- veteran (RB 28+, WR/TE 30+, QB 35+): 0.73 ± 0.54 (n=159; our miss 4.84 vs FP 4.99)
- team expected 8%+ above its usual score: 0.85 ± 0.44 (n=286; our miss 5.66 vs FP 5.79)
- team expected 8%+ below its usual score: 0.27 ± 0.57 (n=218; our miss 5.29 vs FP 5.31)
- favored by 6+: 0.10 ± 0.57 (n=171; our miss 5.33 vs FP 5.47)
- underdog by 6+: 0.83 ± 0.63 (n=143; our miss 5.16 vs FP 5.20)
- we're 3+ pts above FantasyPros final: -2.30 ± 2.80 (n=12; our miss 7.41 vs FP 5.83)
- we're 3+ pts below FantasyPros final: 2.14 ± 0.76 (n=114; our miss 6.19 vs FP 6.07)  ← flag
- QB opportunities: actual − projected 0.33 ± 0.77; miss from volume 3.48 vs per-play 6.16 pts
- RB opportunities: actual − projected 1.58 ± 0.35; miss from volume 3.66 vs per-play 4.03 pts
- WR opportunities: actual − projected 0.47 ± 0.19; miss from volume 4.13 vs per-play 4.31 pts
- TE opportunities: actual − projected -0.06 ± 0.23; miss from volume 3.80 vs per-play 3.45 pts
- calibration: actual rises 0.91 per projected point (± 0.05; 1.00 = calibrated)

## Leans the improvement loop will test

- **RB level**: actual − projection +1.65 pts/player (±0.46, n=251) — parameters: team_prior, prior_games, K_ypc, K_rtd
- **we're 3+ pts below FantasyPros final**: actual − projection +2.14 (±0.76, n=114); FantasyPros -1.33 — parameters: none mapped
- **RB opportunities**: actual − projected carries+targets +1.58 (±0.35) — parameters: team_prior, decay, damp, prior_games

## Recent improvement-loop decisions

- 2026-12-01 rejected: expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3: -0.0068 (z -1.79)
- 2026-12-01 rejected: k_mix 30 → 24: -0.0001 ± 0.0001 (z -1.79)
- 2026-12-01 rejected: k_mix 30 → 38: +0.0001 ± 0.0001 (z 1.97)
- 2026-12-01 rejected: K_ypa 150 → 120: +0.0001 ± 0.0001 (z 0.71)
- 2026-12-01 rejected: K_ypa 150 → 188: -0.0001 ± 0.0002 (z -0.87)
- 2026-12-01 on probation: probation rookie_prior 0 → 0.25: 7 later weeks so far (old − new +0.008, z 1.05)
- 2026-12-01 kept: kept damp 0.3 → 0.35, env_scale 1 → 1.1, w1 0.8 → 0.7, low_target 2 → 2.25
- 2026-11-24 promoted: expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3: -0.0090 (z -2.03)

## Biggest misses, 2026 week 12

| Player | Ours | Hindsight | FP final | Actual | Opps proj → actual | Notes |
|---|---|---|---|---|---|---|
| Rhamondre Stevenson (RB NE) | 10.6 | 10.3 | 11.5 | 42.0 | 16.0 → 23 | teammate out: role up 1+ pt, veteran (RB 28+, WR/TE 30+, QB 35+) |
| Chuba Hubbard (RB CAR) | 13.2 | 15.5 | 15.9 | 44.0 | 16.0 → 30 |  |
| Jahmyr Gibbs (RB DET) | 19.2 | 22.8 | 25.4 | 48.2 | 17.6 → 26 |  |
| DeVonta Smith (WR PHI) | 16.8 | 16.1 | 13.6 | 43.0 | 10.3 → 14 | teammate out: role up 1+ pt |
| Joe Milton III (QB PHI) | 9.0 | 13.3 | 16.0 | 30.7 | 25.2 → 31 | teammate out: role up 1+ pt |
| Javonte Williams (RB DAL) | 14.2 | 15.0 | 16.5 | 33.3 | 17.0 → 32 | teammate out: role up 1+ pt |
| Jalen Coker (WR CAR) | 9.3 | 9.8 | 11.0 | 28.2 | 5.4 → 7 |  |
| Blake Corum (RB LA) | 10.1 | 9.6 | 14.3 | 28.5 | 11.6 → 35 | teammate out: role up 1+ pt |
| Jonathan Taylor (RB IND) | 14.9 | 17.8 | 14.3 | 32.9 | 19.3 → 25 |  |
| Malachi Fields (WR NYG) | 6.4 | 7.0 | 7.7 | 24.0 | 3.8 → 8 | rookie (no NFL history) |
| Mac Jones (QB SF) | 0.2 | 8.1 | 12.3 | 16.8 | 0.5 → 35 | injury tag (Q/limited/DNP), backup QB (depth 2+) |
| Josh Allen (QB BUF) | 20.0 | 20.0 | 22.4 | 3.5 | 29.7 → 21 |  |
| D'Andre Swift (RB CHI) | 13.3 | 13.7 | 14.6 | 29.2 | 14.3 → 17 |  |
| Ja'Marr Chase (WR CIN) | 18.1 | 21.9 | 22.9 | 2.5 | 8.8 → 5 |  |
| Chris Rodriguez Jr. (RB JAX) | 6.4 | 10.1 | 13.2 | 21.8 | 8.1 → 13 |  |
