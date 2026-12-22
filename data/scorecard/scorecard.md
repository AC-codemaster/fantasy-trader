# Fantasy Trader — projection scorecard

Updated 2026-12-22T12:45:26Z.
Frozen, waiting for games: 2026 week 16 (499 players, frozen 2026-12-22T12:45:17Z).
Model parameters: version 4; 123 changes tested, 6 adopted, 0 reverted.

## Where we stand

- Model goal (vs FantasyPros Tuesday, same information): 8 of 6 weeks; miss lead 1.0% vs 3.0% target — not met yet
- Product goal (our page right before kickoff vs FantasyPros final, all the week's news): 8 of 6 weeks; miss lead -0.5% vs 3.0% target — not met yet
- vs FantasyPros Tuesday: average miss 5.59 vs 5.64 (-0.06 ± 0.06, n=1315) → even (not significant); start/sit 55.9% vs 54.9% (+1.0 ± 0.9) → even (not significant)
- vs FantasyPros final, our page right before kickoff: average miss 5.55 vs 5.53 (+0.03 ± 0.06, n=1337) → even (not significant); start/sit 55.5% vs 57.0% (-1.5 ± 0.9) → even (not significant)
- vs FantasyPros final, our model with hindsight availability: average miss 5.51 vs 5.53 (-0.02 ± 0.05, n=1337) → even (not significant); start/sit 56.0% vs 57.0% (-1.0 ± 0.8) → even (not significant)
- News after Tuesday: knowing who played would have changed our miss by -0.09 pts (5.51 vs 5.60)

## Cumulative (fantasy-relevant players who played, PPR)

| Source | n | Avg miss | Actual − proj | RMSE | r | Rank corr | Start/sit % |
|---|---|---|---|---|---|---|---|
| Our page (Tuesday) | 1338 | 5.60 | 1.25 | 7.25 | 0.50 | 0.413 | 55.5 |
| Our page right before kickoff | 1338 | 5.55 | 1.11 | 7.16 | 0.51 | 0.421 | 55.5 |
| Our usage model (no expert blend) | 1338 | 5.64 | 1.24 | 7.30 | 0.49 | 0.409 | 55.6 |
| Our page with hindsight availability | 1338 | 5.51 | 0.76 | 7.07 | 0.52 | 0.420 | 56.0 |
| FantasyPros, Tuesday | 1315 | 5.64 | -0.13 | 7.16 | 0.50 | 0.421 | 54.9 |
| FantasyPros, final | 1337 | 5.53 | -0.21 | 6.94 | 0.54 | 0.447 | 57.0 |

## Kickers and defenses (ESPN standard scoring; not in the numbers above)

| Position | Weeks | n | Our miss | FP Tue | FP final | Rank corr ours vs FP final | Start/sit ours vs FP final |
|---|---|---|---|---|---|---|---|
| K | 6 | 101 | 3.29 | 3.20 | 3.13 | 0.234 vs 0.168 | 59.4 vs 55.6 |
| D/ST | 6 | 95 | 4.18 | 4.25 | 4.33 | 0.066 vs -0.026 | 52.3 vs 49.1 |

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

## Rest of season (what trade values run on)

| Weeks ahead | n | Avg miss | Actual − proj | Rank corr ours | Rank corr FP ROS rank |
|---|---|---|---|---|---|
| 0 | 1137 | 5.74 | 1.03 | 0.385 | 0.330 |
| 1 | 987 | 5.91 | 1.40 | 0.355 | 0.342 |
| 2 | 822 | 5.87 | 1.32 | 0.351 | 0.345 |
| 3 | 682 | 5.99 | 1.46 | 0.366 | 0.373 |
| 4 | 528 | 5.59 | 1.09 | 0.434 | 0.435 |
| 5 | 378 | 5.97 | 1.17 | 0.391 | 0.417 |
| 6 | 381 | 5.76 | 0.75 | 0.359 | 0.375 |
| 7 | 385 | 6.16 | 1.39 | 0.322 | 0.260 |
| 8 | 387 | 5.92 | 1.15 | 0.313 | 0.297 |
| 9 | 270 | 5.82 | 1.54 | 0.336 | 0.353 |
| 10 | 142 | 6.07 | 0.97 | 0.284 | 0.404 |

Rest-of-season average so far (909 player-freezes with 3+ games): miss 3.43, rank corr ours 0.537 vs FantasyPros 0.551

## Expert weights (rebuilt from the frozen parts, 1338 players)

Current 0.20 / 0.25: miss 5.600. Best 0.35 / 0.60: 5.589 (-0.011 ± 0.013).

## Diagnostics (hindsight; actual − projection, + = projected too low)

- QB: 0.35 ± 0.53 (n=204; our miss 6.23 vs FP 6.25)
- RB: 1.32 ± 0.35 (n=408; our miss 5.35 vs FP 5.20)  ← flag
- WR: 0.76 ± 0.30 (n=521; our miss 5.60 vs FP 5.74)  ← flag
- TE: 0.07 ± 0.41 (n=205; our miss 4.86 vs FP 4.92)
- K: -0.38 ± 0.40 (n=101; our miss 3.18 vs FP 3.13)
- DST: -0.91 ± 0.52 (n=95; our miss 4.18 vs FP 4.33)
- first game back: 1.34 ± 0.80 (n=64; our miss 4.88 vs FP 5.33)
- teammate out: role up 1+ pt: 0.82 ± 0.41 (n=321; our miss 5.62 vs FP 5.76)
- injury tag (Q/limited/DNP): 0.48 ± 0.52 (n=142; our miss 4.93 vs FP 5.12)
- 0-1 games this season: 0.20 ± 1.49 (n=15; our miss 4.73 vs FP 4.39)
- rookie (no NFL history): 0.79 ± 0.64 (n=121; our miss 5.35 vs FP 5.46)
- backup QB (depth 2+): 1.47 ± 1.86 (n=8; our miss 4.01 vs FP 3.77)
- veteran (RB 28+, WR/TE 30+, QB 35+): 0.43 ± 0.40 (n=253; our miss 4.53 vs FP 4.66)
- team expected 8%+ above its usual score: 1.08 ± 0.39 (n=462; our miss 5.85 vs FP 5.82)
- team expected 8%+ below its usual score: -0.01 ± 0.39 (n=354; our miss 5.00 vs FP 5.01)
- favored by 6+: 0.74 ± 0.47 (n=279; our miss 5.57 vs FP 5.53)
- underdog by 6+: 0.83 ± 0.45 (n=238; our miss 4.92 vs FP 4.83)
- we're 3+ pts above FantasyPros final: -2.79 ± 2.16 (n=16; our miss 6.71 vs FP 5.86)
- we're 3+ pts below FantasyPros final: 2.33 ± 0.59 (n=198; our miss 6.30 vs FP 6.09)  ← flag
- QB opportunities: actual − projected -0.21 ± 0.61; miss from volume 3.43 vs per-play 6.24 pts
- RB opportunities: actual − projected 1.66 ± 0.29; miss from volume 3.61 vs per-play 3.79 pts
- WR opportunities: actual − projected 0.39 ± 0.14; miss from volume 4.10 vs per-play 4.23 pts
- TE opportunities: actual − projected 0.25 ± 0.18; miss from volume 3.83 vs per-play 3.46 pts
- calibration: actual rises 0.90 per projected point (± 0.04; 1.00 = calibrated)

## Leans the improvement loop will test

- **RB level**: actual − projection +1.32 pts/player (±0.35, n=408) — parameters: team_prior, prior_games, K_ypc, K_rtd
- **WR level**: actual − projection +0.76 pts/player (±0.30, n=521) — parameters: prior_games, K_ypt, K_rectd, decay
- **we're 3+ pts below FantasyPros final**: actual − projection +2.33 (±0.59, n=198); FantasyPros -1.05 — parameters: none mapped
- **RB opportunities**: actual − projected carries+targets +1.66 (±0.29) — parameters: team_prior, decay, damp, prior_games

## Recent improvement-loop decisions

- 2026-12-22 promoted: expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3: -0.0056 (z -2.14)
- 2026-12-22 rejected: k_pvol 20 → 16: +0.0001 ± 0.0001 (z 0.93)
- 2026-12-22 rejected: k_pvol 20 → 25: -0.0001 ± 0.0001 (z -0.87)
- 2026-12-22 rejected: decay 0.9 → 0.875: +0.0007 ± 0.0008 (z 0.83)
- 2026-12-22 rejected: decay 0.9 → 0.925: +0.0002 ± 0.0008 (z 0.26)
- 2026-12-22 rejected: K_rectd 120 → 96: +0.0003 ± 0.0003 (z 0.99)
- 2026-12-22 rejected: K_rectd 120 → 150: -0.0002 ± 0.0003 (z -0.62)
- 2026-12-22 rejected: K_ypt 60 → 48: -0.0001 ± 0.0003 (z -0.34)

## Biggest misses, 2026 week 15

| Player | Ours | Hindsight | FP final | Actual | Opps proj → actual | Notes |
|---|---|---|---|---|---|---|
| Tetairoa McMillan (WR CAR) | 14.9 | 15.3 | 14.8 | 34.1 | 8.2 → 6 | teammate out: role up 1+ pt |
| DJ Moore (WR BUF) | 10.4 | 11.0 | 13.5 | 29.3 | 5.8 → 8 |  |
| Sean Tucker (RB TB) | 2.4 | 4.0 | 14.4 | 21.3 | 2.8 → 23 |  |
| Khalil Shakir (WR BUF) | 9.9 | 10.5 | 12.1 | 25.0 | 5.6 → 6 |  |
| Fernando Mendoza (QB LV) | 13.7 | 14.8 | 15.0 | 28.0 | 31.8 → 24 | rookie (no NFL history) |
| Jahmyr Gibbs (RB DET) | 15.9 | 20.8 | 21.8 | 30.2 | 15.8 → 30 | first game back, injury tag (Q/limited/DNP) |
| Jordan Addison (WR MIN) | 9.5 | 9.7 | 10.7 | 23.6 | 5.8 → 10 |  |
| Caleb Williams (QB CHI) | 18.8 | 19.4 | 20.5 | 32.5 | 33.5 → 36 |  |
| Pat Bryant (WR DEN) | 7.6 | 7.7 | 11.9 | 21.4 | 3.8 → 9 |  |
| Drake London (WR ATL) | 13.4 | 13.9 | 15.2 | 0.0 | 7.9 → 1 |  |
| Braelon Allen (RB NYJ) | 8.0 | 8.0 | 12.5 | 20.6 | 10.5 → 27 |  |
| CeeDee Lamb (WR DAL) | 16.6 | 18.0 | 18.9 | 4.1 | 9.3 → 4 |  |
| Elic Ayomanor (WR TEN) | 6.6 | 7.3 | 8.4 | 19.0 | 3.8 → 6 |  |
| Konata Mumpfield (WR LA) | 4.6 | 6.2 | 11.4 | 16.9 | 2.4 → 7 |  |
| Blake Corum (RB LA) | 11.3 | 12.2 | 20.4 | 23.4 | 13.0 → 29 |  |
