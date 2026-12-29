# Improvement loop, 2026-12-29 (2026-w17)

Live parameters v4. Backtest weeks: 2024 wk 3–18, 2025 wk 3–18, 2026 wk 2–16.
- Live parameters on the backtest: average miss 5.184 over 10,595 player-games (calibration slope 0.97).
- Backtest vs live engine (2026-w16, hindsight): r 0.978, mean difference 0.65 pts — OK.
- Tested K_ypa 150 → 188 (lean: calibration): -0.0001 ± 0.0002 pts (z -0.87) → rejected: overall z -0.87 (needs ≤ -2.5); gain 0.0001 pts (needs ≥ 0.002)
- Tested K_ptd 250 → 312 (lean: calibration): -0.0003 ± 0.0003 pts (z -1.01) → rejected: overall z -1.01 (needs ≤ -2.5); gain 0.0003 pts (needs ≥ 0.002)
- Tested w1 0.6 → 0.7 (lean: calibration): +0.0026 ± 0.0006 pts (z 4.2) → rejected: overall z 4.2 (needs ≤ -2.5); gain -0.0026 pts (needs ≥ 0.002); worse in 2024 (z 1.39); worse in 2025 (z 2.98); worse in 2026 (z 2.84); worse for QB (z 2.23); worse for TE (z 2.88); worse for WR (z 2.54)
- Tested w1 0.6 → 0.5 (lean: calibration): -0.0024 ± 0.0007 pts (z -3.41) → passes
- Tested w2 0.3 → 0.4 (lean: calibration): +0.0022 ± 0.0007 pts (z 3.23) → rejected: overall z 3.23 (needs ≤ -2.5); gain -0.0022 pts (needs ≥ 0.002); worse in 2024 (z 1.08); worse in 2026 (z 3.61); worse for WR (z 3.34)
- Tested w2 0.3 → 0.2 (lean: calibration): -0.0019 ± 0.0008 pts (z -2.41) → rejected: overall z -2.41 (needs ≤ -2.5); gain 0.0019 pts (needs ≥ 0.002)
- Tested damp 0.35 → 0.3 (lean: RB opportunities): +0.0022 ± 0.0007 pts (z 2.97) → rejected: overall z 2.97 (needs ≤ -2.5); gain -0.0022 pts (needs ≥ 0.002); worse in 2025 (z 2.72); worse in 2026 (z 2.6); worse for TE (z 3.04); worse for WR (z 3.58)
- Tested prior_moved 1.5 → 1.75 (rotation): +0.0007 ± 0.0004 pts (z 1.64) → rejected: overall z 1.64 (needs ≤ -2.5); gain -0.0007 pts (needs ≥ 0.002); worse in 2024 (z 2.37)
- Tested bundle w1 0.6 → 0.5, w2 0.3 → 0.2: -0.0044 ± 0.0012 pts (z -3.75) → passes
- Expert defaults expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3 on 9 graded weeks: -0.0049 ± 0.0024 (z -2.05) → passes
- Kickers and D/ST on their replay: average miss 4.140 over 2,806 player-games (D/ST 4.537, K 3.741).
- Tested k_st 40 → 50 (kickers and D/ST, rotation): -0.0001 ± 0.0001 pts (z -0.65) → rejected: overall z -0.65 (needs ≤ -2.5); gain 0.0001 pts (needs ≥ 0.002)
- Tested k_st 40 → 32 (kickers and D/ST, rotation): +0.0001 ± 0.0002 pts (z 0.71) → rejected: overall z 0.71 (needs ≤ -2.5); gain -0.0001 pts (needs ≥ 0.002); worse in 2026 (z 1.08)

**Adopted:** w1 0.6 → 0.5, w2 0.3 → 0.2 (parameters v5).
