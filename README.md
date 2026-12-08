# Tiny Checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/liubo2002/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/liubo2002/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
![license](https://img.shields.io/badge/license-MIT-blue)
![size](https://img.shields.io/badge/size-4055%2F4096B-brightgreen)
![thinking](https://img.shields.io/badge/thinking-65.1%25-brightgreen)

Tiny Checkers v5 is a deterministic 8x8 English draughts engine packed under 4 KB of stdlib Python 3.13 using 32-bit bitboards, PVS with aspiration windows, transposition tables with a pre-movegen TT-move fast path, and LMR/RFP/FP/IIR pruning.

## v5

- **Blended Texel evaluation (weights K)**: element-wise 50/50 average of Texel round 2 weights A and v3 weights across all 99 features (material man `100/81`, king `135/140`, plus all PSTs and 23 scalar terms), combining v4's equal-position conversion strength with v3's handicap/underdog resilience.
- **Engine & deterministic node pacing**: retains v4's v20 search engine, 46,000-node base budget, and deterministic 2.0M nodes/game allowance (`3/4` and `3/8` tiers plus 4-tier late-game ply taper at `gp > 210`), never reading `clock_left_ms` or any wall clock.
- **Validation (InstaBox)**: 4-trial mean **1529.5 Elo** (90% CI `1509.1..1549.9` vs v4 same-methodology 4-trial mean `1530 Elo`, CI `1441..1619`), thinking share `65.1% / 58.9% / 64.3% / 61.3%`, 0 timeouts, 0 nondeterministic, byte-for-byte replay match. Arena: **77.1%** vs `nodes-125k` (`13W 11D 0L`, 24g) and **54.2%** vs `nodes-32k+1` handicap (`5W 16D 3L`, 24g; best among candidates vs v4 `41.7%` and v3 `52.1%`). 48-game H2H vs v4: **47.9%** (`2W 42D 4L`).
- **Packaging check**: `main.py` compresses to 4,055 B (41 B under the 4,096 B cap, matching InstaBox build SHA-256 `08977de8...`) and passed repeated 1-move HTTP determinism smoke tests (`c3d4`).

## v4

- **Texel round 2 evaluation (weights A)** trained on 454,562 quiet self-play positions (prior-anchored L2, 13 sign/range clamps, 3x endgame oversampling), paired with deterministic 2.0M nodes/game pacing and +28% `ev()` / +13% NPS speedups.
- **Validation**: F2 2-trial mean 1513 Elo (`t0` 63.9%, `t1` 50.7%; 4-trial same-methodology mean 1530 Elo); arena 77.1% vs `nodes-125k` (`13W 11D 0L`) and 41.7% vs `nodes-32k+1` (`2W 16D 6L`).
