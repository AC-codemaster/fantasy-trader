# Fantasy Trader — projection scorecard

Updated 2026-12-15T12:59:34Z.
Frozen, waiting for games: 2026 week 15 (501 players, frozen 2026-12-15T12:59:29Z).
Model parameters: version 4; 112 changes tested, 5 adopted, 0 reverted.

## Where we stand

- Model goal (vs FantasyPros Tuesday, same information): 7 of 6 weeks; miss lead 1.8% vs 3.0% target — not met yet
- Product goal (our page right before kickoff vs FantasyPros final, all the week's news): 7 of 6 weeks; miss lead 0.6% vs 3.0% target — not met yet
- vs FantasyPros Tuesday: average miss 5.57 vs 5.67 (-0.10 ± 0.07, n=1145) → even (not significant); start/sit 56.5% vs 54.9% (+1.6 ± 0.9) → even (not significant)
- vs FantasyPros final, our page right before kickoff: average miss 5.53 vs 5.56 (-0.03 ± 0.06, n=1166) → even (not significant); start/sit 56.1% vs 56.8% (-0.7 ± 0.9) → even (not significant)
- vs FantasyPros final, our model with hindsight availability: average miss 5.50 vs 5.56 (-0.06 ± 0.05, n=1166) → even (not significant); start/sit 56.2% vs 56.8% (-0.6 ± 0.8) → even (not significant)
- News after Tuesday: knowing who played would have changed our miss by -0.08 pts (5.50 vs 5.58)

## Cumulative (fantasy-relevant players who played, PPR)

| Source | n | Avg miss | Actual − proj | RMSE | r | Rank corr | Start/sit % |
|---|---|---|---|---|---|---|---|
| Our page (Tuesday) | 1167 | 5.58 | 1.21 | 7.28 | 0.50 | 0.420 | 56.1 |
| Our page right before kickoff | 1167 | 5.53 | 1.05 | 7.18 | 0.51 | 0.429 | 56.1 |
| Our usage model (no expert blend) | 1167 | 5.62 | 1.19 | 7.33 | 0.49 | 0.414 | 56.1 |
| Our page with hindsight availability | 1167 | 5.50 | 0.75 | 7.11 | 0.52 | 0.424 | 56.2 |
| FantasyPros, Tuesday | 1145 | 5.67 | -0.14 | 7.21 | 0.50 | 0.420 | 54.9 |
| FantasyPros, final | 1166 | 5.56 | -0.20 | 7.00 | 0.53 | 0.443 | 56.8 |

## Kickers and defenses (ESPN standard scoring; not in the numbers above)

| Position | Weeks | n | Our miss | FP Tue | FP final | Rank corr ours vs FP final | Start/sit ours vs FP final |
|---|---|---|---|---|---|---|---|
| K | 5 | 83 | 3.35 | 3.39 | 3.31 | 0.274 vs 0.201 | 60.5 vs 56.9 |
| D/ST | 5 | 80 | 4.36 | 4.49 | 4.57 | 0.121 vs 0.044 | 54.0 vs 51.3 |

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

## Rest of season (what trade values run on)

| Weeks ahead | n | Avg miss | Actual − proj | Rank corr ours | Rank corr FP ROS rank |
|---|---|---|---|---|---|
| 0 | 984 | 5.71 | 0.94 | 0.398 | 0.340 |
| 1 | 825 | 5.93 | 1.36 | 0.349 | 0.340 |
| 2 | 665 | 5.90 | 1.33 | 0.332 | 0.336 |
| 3 | 529 | 6.05 | 1.47 | 0.352 | 0.365 |
| 4 | 377 | 5.51 | 0.98 | 0.435 | 0.432 |
| 5 | 378 | 5.97 | 1.17 | 0.391 | 0.417 |
| 6 | 381 | 5.76 | 0.75 | 0.359 | 0.375 |
| 7 | 385 | 6.16 | 1.39 | 0.322 | 0.260 |
| 8 | 246 | 5.93 | 1.41 | 0.301 | 0.238 |
| 9 | 132 | 6.06 | 2.17 | 0.310 | 0.260 |

Rest-of-season average so far (738 player-freezes with 3+ games): miss 3.41, rank corr ours 0.516 vs FantasyPros 0.545

## Expert weights (rebuilt from the frozen parts, 1167 players)

Current 0.20 / 0.25: miss 5.581. Best 0.30 / 0.60: 5.569 (-0.012 ± 0.013).

## Diagnostics (hindsight; actual − projection, + = projected too low)

- QB: 0.31 ± 0.57 (n=179; our miss 6.20 vs FP 6.23)
- RB: 1.32 ± 0.38 (n=356; our miss 5.42 vs FP 5.34)  ← flag
- WR: 0.80 ± 0.32 (n=455; our miss 5.55 vs FP 5.70)  ← flag
- TE: -0.11 ± 0.44 (n=177; our miss 4.85 vs FP 4.96)
- K: -0.08 ± 0.46 (n=83; our miss 3.35 vs FP 3.31)
- DST: -1.07 ± 0.58 (n=80; our miss 4.35 vs FP 4.57)
- first game back: 1.29 ± 0.84 (n=58; our miss 4.85 vs FP 5.32)
- teammate out: role up 1+ pt: 0.92 ± 0.44 (n=295; our miss 5.67 vs FP 5.79)
- injury tag (Q/limited/DNP): 0.13 ± 0.55 (n=124; our miss 4.91 vs FP 5.15)
- 0-1 games this season: 0.20 ± 1.49 (n=15; our miss 4.73 vs FP 4.39)
- rookie (no NFL history): 0.94 ± 0.69 (n=104; our miss 5.32 vs FP 5.40)
- backup QB (depth 2+): 2.00 ± 2.05 (n=7; our miss 4.26 vs FP 4.18)
- veteran (RB 28+, WR/TE 30+, QB 35+): 0.48 ± 0.44 (n=222; our miss 4.71 vs FP 4.90)
- team expected 8%+ above its usual score: 0.89 ± 0.44 (n=376; our miss 5.81 vs FP 5.90)
- team expected 8%+ below its usual score: 0.04 ± 0.42 (n=320; our miss 5.05 vs FP 5.05)
- favored by 6+: 0.82 ± 0.51 (n=244; our miss 5.60 vs FP 5.66)
- underdog by 6+: 0.75 ± 0.50 (n=211; our miss 5.01 vs FP 4.90)
- we're 3+ pts above FantasyPros final: -2.79 ± 2.16 (n=16; our miss 6.71 vs FP 5.86)
- we're 3+ pts below FantasyPros final: 2.15 ± 0.62 (n=173; our miss 6.21 vs FP 6.17)  ← flag
- QB opportunities: actual − projected -0.17 ± 0.67; miss from volume 3.49 vs per-play 6.29 pts
- RB opportunities: actual − projected 1.49 ± 0.31; miss from volume 3.60 vs per-play 3.82 pts
- WR opportunities: actual − projected 0.47 ± 0.16; miss from volume 4.07 vs per-play 4.25 pts
- TE opportunities: actual − projected 0.11 ± 0.20; miss from volume 3.80 vs per-play 3.44 pts
- calibration: actual rises 0.90 per projected point (± 0.04; 1.00 = calibrated)

## Leans the improvement loop will test

- **RB level**: actual − projection +1.32 pts/player (±0.38, n=356) — parameters: team_prior, prior_games, K_ypc, K_rtd
- **WR level**: actual − projection +0.80 pts/player (±0.32, n=455) — parameters: prior_games, K_ypt, K_rectd, decay
- **we're 3+ pts below FantasyPros final**: actual − projection +2.15 (±0.62, n=173); FantasyPros -1.20 — parameters: none mapped
- **RB opportunities**: actual − projected carries+targets +1.49 (±0.31) — parameters: team_prior, decay, damp, prior_games

## Recent improvement-loop decisions

- 2026-12-15 promoted: expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3: -0.0058 (z -2.03)
- 2026-12-15 rejected: k_pat 20 → 16: -0.0001 ± 0.0001 (z -2.38)
- 2026-12-15 rejected: k_pat 20 → 25: +0.0001 ± 0.0001 (z 2.37)
- 2026-12-15 rejected: K_ypc 100 → 80: -0.0001 ± 0.0002 (z -0.74)
- 2026-12-15 rejected: K_ypc 100 → 125: +0.0002 ± 0.0002 (z 0.98)
- 2026-12-15 rejected: prior_games 3 → 2.5: -0.0013 ± 0.0009 (z -1.44)
- 2026-12-15 rejected: prior_games 3 → 3.5: +0.0019 ± 0.0008 (z 2.41)
- 2026-12-15 rejected: team_prior 3 → 2.5: +0.0017 ± 0.0006 (z 3.14)

## Biggest misses, 2026 week 14

| Player | Ours | Hindsight | FP final | Actual | Opps proj → actual | Notes |
|---|---|---|---|---|---|---|
| Jaxon Smith-Njigba (WR SEA) | 19.2 | 19.8 | 21.2 | 42.1 | 9.0 → 9 |  |
| Chuba Hubbard (RB CAR) | 17.2 | 17.5 | 24.6 | 39.5 | 18.9 → 33 |  |
| Raheim Sanders (RB CLE) | 2.1 | 3.0 | 5.9 | 22.7 | 2.8 → 24 |  |
| Ted Hurst III (WR TB) | 5.8 | 6.3 | 7.4 | 25.5 | 3.5 → 9 | rookie (no NFL history) |
| Jameson Williams (WR DET) | 12.1 | 13.5 | 14.0 | 31.5 | 5.8 → 11 |  |
| Justin Herbert (QB LAC) | 13.6 | 14.3 | 15.5 | 32.6 | 28.5 → 26 |  |
| DeVonta Smith (WR PHI) | 18.0 | 19.3 | 15.6 | 0.0 | 10.1 → 4 | teammate out: role up 1+ pt, injury tag (Q/limited/DNP) |
| Josh Allen (QB BUF) | 19.4 | 19.4 | 21.2 | 35.1 | 29.3 → 34 |  |
| Cade Otton (TE TB) | 6.3 | 6.8 | 7.1 | 21.5 | 4.3 → 9 |  |
| Sam Darnold (QB SEA) | 14.3 | 14.4 | 14.6 | 29.4 | 28.2 → 18 | teammate out: role up 1+ pt |
| Baker Mayfield (QB TB) | 13.4 | 13.8 | 14.9 | 28.2 | 28.9 → 47 |  |
| Travis Kelce (TE KC) | 8.9 | 9.3 | 11.6 | 23.0 | 4.6 → 10 | veteran (RB 28+, WR/TE 30+, QB 35+) |
| Drake London (WR ATL) | 12.5 | 12.7 | 14.7 | 26.6 | 7.5 → 12 |  |
| Chris Olave (WR NO) | 13.8 | 14.6 | 14.5 | 27.6 | 8.4 → 11 |  |
| Jakobi Meyers (WR JAX) | 10.6 | 12.3 | 13.9 | 23.8 | 6.6 → 12 |  |
