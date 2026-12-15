# Improvement loop, 2026-12-15 (2026-w15)

Live parameters v4. Backtest weeks: 2024 wk 3–18, 2025 wk 3–18, 2026 wk 2–14.
- Live parameters on the backtest: average miss 5.182 over 10,102 player-games (calibration slope 0.979).
- Backtest vs live engine (2026-w14, hindsight): r 0.986, mean difference 0.5 pts — OK.
- Tested rb_conc 1 → 1.1 (new parameter): +0.0022 ± 0.0019 pts (z 1.14) → rejected: overall z 1.14 (needs ≤ -2.5); gain -0.0022 pts (needs ≥ 0.002)
- Tested rb_conc 1 → 0.9 (new parameter): +0.0019 ± 0.0021 pts (z 0.89) → rejected: overall z 0.89 (needs ≤ -2.5); gain -0.0019 pts (needs ≥ 0.002); worse in 2024 (z 1.3)
- Tested team_prior 3 → 3.5 (lean: RB level): -0.0014 ± 0.0005 pts (z -2.83) → rejected: gain 0.0014 pts (needs ≥ 0.002)
- Tested team_prior 3 → 2.5 (lean: RB level): +0.0017 ± 0.0006 pts (z 3.14) → rejected: overall z 3.14 (needs ≤ -2.5); gain -0.0017 pts (needs ≥ 0.002); worse in 2024 (z 3.1); worse in 2025 (z 1.26); worse in 2026 (z 1.32); worse for QB (z 2.42); worse for TE (z 2.78)
- Tested prior_games 3 → 3.5 (lean: RB level): +0.0019 ± 0.0008 pts (z 2.41) → rejected: overall z 2.41 (needs ≤ -2.5); gain -0.0019 pts (needs ≥ 0.002); worse in 2024 (z 2.2); worse in 2025 (z 1.01); worse for RB (z 2.9)
- Tested prior_games 3 → 2.5 (lean: RB level): -0.0013 ± 0.0009 pts (z -1.44) → rejected: overall z -1.44 (needs ≤ -2.5); gain 0.0013 pts (needs ≥ 0.002)
- Tested K_ypc 100 → 125 (lean: RB level): +0.0002 ± 0.0002 pts (z 0.98) → rejected: overall z 0.98 (needs ≤ -2.5); gain -0.0002 pts (needs ≥ 0.002); worse in 2024 (z 2.65); worse for WR (z 2.0)
- Tested K_ypc 100 → 80 (lean: RB level): -0.0001 ± 0.0002 pts (z -0.74) → rejected: overall z -0.74 (needs ≤ -2.5); gain 0.0001 pts (needs ≥ 0.002); worse for TE (z 2.19)
- Expert defaults expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3 on 7 graded weeks: -0.0058 ± 0.0029 (z -2.03) → passes
- Kickers and D/ST on their replay: average miss 4.153 over 2,679 player-games (D/ST 4.554, K 3.750).
- Tested k_pat 20 → 25 (kickers and D/ST, rotation): +0.0001 ± 0.0001 pts (z 2.37) → rejected: overall z 2.37 (needs ≤ -2.5); gain -0.0001 pts (needs ≥ 0.002); worse in 2024 (z 1.24); worse in 2025 (z 2.63); worse for K (z 2.37)
- Tested k_pat 20 → 16 (kickers and D/ST, rotation): -0.0001 ± 0.0001 pts (z -2.38) → rejected: overall z -2.38 (needs ≤ -2.5); gain 0.0001 pts (needs ≥ 0.002)

**Adopted:** expertWeight 0.2 → 0.25, weeklyExpert 0.25 → 0.3 (parameters v5).

**Withdrawn:** tests failed with v5 (`trade_engine_regressions`, same as 2026-11-24); parameters stay at v4.
