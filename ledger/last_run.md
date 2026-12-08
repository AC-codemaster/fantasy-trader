# Improvement loop, 2026-12-08 (2026-w14)

Live parameters v3. Backtest weeks: 2024 wk 3–18, 2025 wk 3–18, 2026 wk 2–13.
- Probation: kept rookie_prior 0 → 0.25
- Live parameters on the backtest: average miss 5.191 over 9,879 player-games (calibration slope 0.97).
- Backtest vs live engine (2026-w13, hindsight): r 0.974, mean difference 0.66 pts — OK.
- Tested K_ypt 60 → 75 (lean: calibration): +0.0002 ± 0.0003 pts (z 0.76) → rejected: overall z 0.76 (needs ≤ -2.5); gain -0.0002 pts (needs ≥ 0.002); worse in 2024 (z 2.66)
- Tested K_rectd 120 → 150 (lean: calibration): -0.0002 ± 0.0003 pts (z -0.75) → rejected: overall z -0.75 (needs ≤ -2.5); gain 0.0002 pts (needs ≥ 0.002); worse in 2024 (z 2.0)
- Tested w1 0.7 → 0.8 (lean: calibration): +0.0024 ± 0.0006 pts (z 4.27) → rejected: overall z 4.27 (needs ≤ -2.5); gain -0.0024 pts (needs ≥ 0.002); worse in 2024 (z 1.71); worse in 2025 (z 3.3); worse in 2026 (z 2.3); worse for QB (z 2.59); worse for TE (z 2.34); worse for WR (z 2.57)
- Tested w1 0.7 → 0.6 (lean: calibration): -0.0024 ± 0.0006 pts (z -3.82) → passes
- Tested w2 0.4 → 0.5 (lean: calibration): +0.0019 ± 0.0006 pts (z 3.1) → rejected: overall z 3.1 (needs ≤ -2.5); gain -0.0019 pts (needs ≥ 0.002); worse in 2024 (z 1.42); worse in 2026 (z 3.44); worse for WR (z 2.98)
- Tested w2 0.4 → 0.3 (lean: calibration): -0.0018 ± 0.0007 pts (z -2.7) → rejected: gain 0.0018 pts (needs ≥ 0.002)
- Tested K_ypt 60 → 48 (rotation): -0.0001 ± 0.0003 pts (z -0.42) → rejected: overall z -0.42 (needs ≤ -2.5); gain 0.0001 pts (needs ≥ 0.002); worse in 2026 (z 1.3)
- Tested blend2 0.5 → 0.6 (rotation): +0.0002 ± 0.0003 pts (z 0.77) → rejected: overall z 0.77 (needs ≤ -2.5); gain -0.0002 pts (needs ≥ 0.002)
- Tested bundle w1 0.7 → 0.6, w2 0.4 → 0.3: -0.0045 ± 0.0010 pts (z -4.54) → passes
- Expert defaults expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3 on 6 graded weeks: -0.0070 ± 0.0033 (z -2.15) → passes
- Kickers and D/ST on their replay: average miss 4.152 over 2,620 player-games (D/ST 4.550, K 3.752).
- Tested k_off 10 → 12 (kickers and D/ST, rotation): -0.0002 ± 0.0004 pts (z -0.55) → rejected: overall z -0.55 (needs ≤ -2.5); gain 0.0002 pts (needs ≥ 0.002)
- Tested k_off 10 → 8 (kickers and D/ST, rotation): +0.0003 ± 0.0005 pts (z 0.67) → rejected: overall z 0.67 (needs ≤ -2.5); gain -0.0003 pts (needs ≥ 0.002); worse in 2025 (z 1.17)

**Adopted:** w1 0.7 → 0.6, w2 0.4 → 0.3 (parameters v4).
