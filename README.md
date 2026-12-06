# Tiny Checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/liubo2002/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/liubo2002/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Tiny Checkers v3 is a deterministic 8x8 English draughts engine packed under 4 KB of stdlib Python 3.13 using 32-bit bitboards, PVS with aspiration windows, transposition tables with a pre-movegen TT-move fast path, and LMR/RFP/FP/IIR pruning. It replaces the v2 evaluation with a Texel-tuned 99-feature tapered evaluation trained on 213,772 quiet self-play positions, paired with a 40,000-node budget and a 3-tier late-game taper. On official practice/trial-0, v3 reaches 1538 Elo (up from v2's 1399 Elo) in 210.8s total think time (of 360s) with byte-for-byte replay determinism.
