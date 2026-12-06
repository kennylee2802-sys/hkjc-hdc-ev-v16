# HKJC Asian Handicap Expected Value Framework v16.0

A rigorous quantitative analysis engine for Hong Kong Jockey Club (HKJC) Asian Handicap (HDC) Expected Value.

## Key Features

- B-level dual-baseline multiplicative model (home/away μ from FootyStats)
- Smooth Bayesian shrinkage (`w = n / (n + 8)`)
- Dixon-Coles low-score correction (ρ = -0.06)
- 2D market anchoring (HiLo + HAD)
- Five-point sensitivity stress test
- Strict risk controls (GD difference ≤ 0.30, μ difference ≤ 0.50, edge cap, full-season consistency lock)
- Tiered EV thresholds (VAL8 > 3.5%, TOP5 > 4.5%)
- Complete five-state probability engine with algebraic validation

## Usage

Requires Python 3 with `numpy` and `scipy`.

Fill the `MATCHES` list in `engine_v16.py` with match data, then run:

```bash
python engine_v16.py
