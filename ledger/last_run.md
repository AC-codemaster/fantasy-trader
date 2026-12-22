# Improvement loop, 2026-12-22 (2026-w16)

Live parameters v4. Backtest weeks: 2024 wk 3–18, 2025 wk 3–18, 2026 wk 2–15.
- Live parameters on the backtest: average miss 5.186 over 10,354 player-games (calibration slope 0.976).
- Backtest vs live engine (2026-w15, hindsight): r 0.986, mean difference 0.62 pts — OK.
- Tested K_rtd 150 → 188 (lean: RB level): +0.0002 ± 0.0003 pts (z 0.75) → rejected: overall z 0.75 (needs ≤ -2.5); gain -0.0002 pts (needs ≥ 0.002); worse in 2024 (z 1.61)
- Tested K_rtd 150 → 120 (lean: RB level): -0.0001 ± 0.0003 pts (z -0.39) → rejected: overall z -0.39 (needs ≤ -2.5); gain 0.0001 pts (needs ≥ 0.002); worse for TE (z 2.55); worse for WR (z 2.1)
- Tested K_ypt 60 → 75 (lean: WR level): +0.0002 ± 0.0003 pts (z 0.8) → rejected: overall z 0.8 (needs ≤ -2.5); gain -0.0002 pts (needs ≥ 0.002); worse in 2024 (z 2.55)
- Tested K_ypt 60 → 48 (lean: WR level): -0.0001 ± 0.0003 pts (z -0.34) → rejected: overall z -0.34 (needs ≤ -2.5); gain 0.0001 pts (needs ≥ 0.002); worse in 2026 (z 1.1)
- Tested K_rectd 120 → 150 (lean: WR level): -0.0002 ± 0.0003 pts (z -0.62) → rejected: overall z -0.62 (needs ≤ -2.5); gain 0.0002 pts (needs ≥ 0.002); worse in 2024 (z 2.08)
- Tested K_rectd 120 → 96 (lean: WR level): +0.0003 ± 0.0003 pts (z 0.99) → rejected: overall z 0.99 (needs ≤ -2.5); gain -0.0003 pts (needs ≥ 0.002); worse in 2025 (z 1.81); worse in 2026 (z 1.79)
- Tested decay 0.9 → 0.925 (lean: WR level): +0.0002 ± 0.0008 pts (z 0.26) → rejected: overall z 0.26 (needs ≤ -2.5); gain -0.0002 pts (needs ≥ 0.002); worse in 2025 (z 1.49)
- Tested decay 0.9 → 0.875 (lean: WR level): +0.0007 ± 0.0008 pts (z 0.83) → rejected: overall z 0.83 (needs ≤ -2.5); gain -0.0007 pts (needs ≥ 0.002); worse in 2026 (z 2.03)
- Expert defaults expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3 on 8 graded weeks: -0.0056 ± 0.0026 (z -2.14) → passes
- Kickers and D/ST on their replay: average miss 4.146 over 2,743 player-games (D/ST 4.545, K 3.744).
- Tested k_pvol 20 → 25 (kickers and D/ST, rotation): -0.0001 ± 0.0001 pts (z -0.87) → rejected: overall z -0.87 (needs ≤ -2.5); gain 0.0001 pts (needs ≥ 0.002)
- Tested k_pvol 20 → 16 (kickers and D/ST, rotation): +0.0001 ± 0.0001 pts (z 0.93) → rejected: overall z 0.93 (needs ≤ -2.5); gain -0.0001 pts (needs ≥ 0.002); worse in 2025 (z 1.06); worse in 2026 (z 1.02)

**Adopted:** expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3 (parameters v5).

**Withdrawn:** tests failed with v5 (`trade_engine_regressions`, same as 2026-11-24 and 2026-12-15); parameters stay at v4.
