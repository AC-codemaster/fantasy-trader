# Improvement loop, 2026-12-01 (2026-w13)

Live parameters v3. Backtest weeks: 2024 wk 3–18, 2025 wk 3–18, 2026 wk 2–12.
- Probation: kept damp 0.3 → 0.35, env_scale 1 → 1.1, w1 0.8 → 0.7, low_target 2 → 2.25
- Probation: probation rookie_prior 0 → 0.25: 7 later weeks so far (old − new +0.008, z 1.05)
- Live parameters on the backtest: average miss 5.193 over 9,668 player-games (calibration slope 0.974).
- Backtest vs live engine (2026-w12, hindsight): r 0.986, mean difference 0.53 pts — OK.
- Tested K_ypa 150 → 188 (rotation): -0.0001 ± 0.0002 pts (z -0.87) → rejected: overall z -0.87 (needs ≤ -2.5); gain 0.0001 pts (needs ≥ 0.002)
- Tested K_ypa 150 → 120 (rotation): +0.0001 ± 0.0001 pts (z 0.71) → rejected: overall z 0.71 (needs ≤ -2.5); gain -0.0001 pts (needs ≥ 0.002); worse in 2026 (z 1.52)
- Expert defaults expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3 on 5 graded weeks: -0.0068 ± 0.0038 (z -1.79) → rejected
- Kickers and D/ST on their replay: average miss 4.167 over 2,564 player-games (D/ST 4.572, K 3.759).
- Tested k_mix 30 → 38 (kickers and D/ST, rotation): +0.0001 ± 0.0001 pts (z 1.97) → rejected: overall z 1.97 (needs ≤ -2.5); gain -0.0001 pts (needs ≥ 0.002); worse in 2025 (z 1.41); worse in 2026 (z 1.63)
- Tested k_mix 30 → 24 (kickers and D/ST, rotation): -0.0001 ± 0.0001 pts (z -1.79) → rejected: overall z -1.79 (needs ≤ -2.5); gain 0.0001 pts (needs ≥ 0.002)

No change adopted this week.
