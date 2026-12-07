# Tiny Checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/liubo2002/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/liubo2002/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
![license](https://img.shields.io/badge/license-MIT-blue)
![size](https://img.shields.io/badge/size-4029%2F4096B-brightgreen)
![thinking](https://img.shields.io/badge/thinking-63.9%25-brightgreen)

Tiny Checkers v4 is a deterministic 8x8 English draughts engine packed under 4 KB of stdlib Python 3.13 using 32-bit bitboards, PVS with aspiration windows, transposition tables with a pre-movegen TT-move fast path, and LMR/RFP/FP/IIR pruning.

## v4

- **Texel round 2 evaluation (weights A)**: 99-feature tapered evaluation trained on 454,562 quiet self-play positions with prior-anchored L2 regularization, 13 sign/range clamps, and 3x endgame oversampling (`tot <= 10`).
- **Deterministic node pacing**: tracks cumulative searched nodes across the trial against a 2.0M nodes/game allowance (`3/4` and `3/8` tiers) plus a 4-tier late-game ply taper (`gp > 210` at `1/4`). Completely deterministic and never reads `clock_left_ms` or any wall clock (per RULES.txt, which forbids clock-based search sizing to keep replays byte-identical).
- **Budget & speed**: base budget raised to 46,000 nodes/move, backed by behavior-identical `ev()` and search optimizations (+28% `ev()` throughput, +13% NPS).
- **Validation (InstaBox, F2 2.0M pacing)**: 1513 Elo mean over 2 official trials (`t0` think 63.9%, `t1` think 50.7%; 0 timeouts, 0 nondeterministic, byte-for-byte replay match), improving over v3's 1502 Elo same-box 2-trial mean (same-weight 2.4M pacing variant F averaged 1530 Elo over 4 trials). Arena: 77.1% vs `nodes-125k` (13W 11D 0L) and 41.7% vs `nodes-32k+1` (2W 16D 6L).
- **Packaging check**: `main.py` compresses to 4,029 B (67 B under the 4,096 B cap, matching InstaBox build SHA-256 `be6b1eeb...`) and passed repeated 1-move HTTP determinism smoke tests (`c3d4`).
