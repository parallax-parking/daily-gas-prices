# CONTEXT.md

_Regenerated 2026-12-13T05:14:40+00:00 by `forecast/score.py`. Do not hand-edit._

This file is the working state of a daily gas-price forecast calibration loop. It is written for two readers: a human skimming, and a fresh Claude session with no memory of this project. If you are the latter, read DESIGN.md next — it holds the reasoning, the rejected alternatives, and the invariants.

## What this system does

Every day a GitHub Actions job scrapes the AAA national average, scores yesterday's forecast against what actually happened, then makes a new forecast for tomorrow. The forecast is not the product — **the calibration record is**. The question being answered is 'when this system says 70%, does it happen about 70% of the time?'

The target is always the **change** in price, never the level, and thresholds are relative to the level at forecast time.

## Data on hand

- Observations: **135**
- Range: `2026-07-24` to `2026-12-13`
- Gaps: **2** — [(datetime.date(2026, 11, 30), datetime.date(2026, 12, 2)), (datetime.date(2026, 12, 4), datetime.date(2026, 12, 12))]
- Forecasts written: **129**
- Forecasts scored: **126**
- Awaiting outcome: **3**

Most recent scored call — `2026-12-13` (`prior` mode): predicted **+0.00c**, actual **-1.75c**, error **-1.75c**.

## What the model is keying on

Standardised ridge coefficients, refit on all **122** training rows available today. Units are cents of predicted next-day change per one standard deviation of the feature, so the magnitudes are directly comparable to each other.

| feature | weight | what it is |
|---|---|---|
| `d1` | +1.225 | yesterday's change |
| `d2` | -0.575 | the change 2 days ago |
| `wk` | +0.381 | 7-day change |
| `ma7` | +0.381 | mean of the last 7 daily changes |
| `ma3` | +0.202 | mean of the last 3 daily changes |
| `vol7` | -0.117 | volatility of the last 7 daily changes |
| `d3` | -0.115 | the change 3 days ago |
| `dow` | -0.052 | day of week (of the target) |

Largest: `d1` at +1.225, 2.1× the next-largest (`d2`).

DESIGN.md §10 found on weekly data that last period's change dominates everything else by roughly 3×, with the mechanism being staggered repricing — stations don't all move at once, so a shock keeps propagating for days. **If `d1` is not on top here, that is a genuine finding about daily data**, not a bug: it would mean the daily dynamics differ from the weekly ones this design was built on. Worth investigating before trusting the forecasts.

## Calibration

`prior` and `model` rows are reported separately and never pooled. Prior-mode rows are bootstrap output and say nothing about model skill.

### mode = `model` (n = 92)

- Effective n, by error correlation: **83.3** (lag-1 r = +0.05)
- Effective n, by price-change correlation: **12.4** (lag-1 r = +0.76)
- **Gating on the lower: n_eff = 12.4** (the outcome figure).

- **Nothing is concludable at n_eff = 12.4.** The numbers below are recorded so the series exists, not because they support a claim. Do not quote them as skill.

| threshold | Brier | vs 0.25 | base rate | n |
|---|---|---|---|---|
| > -2c | 0.1228 | +0.1272 | 0.74 | 92 |
| > -1c | 0.1262 | +0.1238 | 0.54 | 92 |
| > +0c **(headline)** | 0.1211 | +0.1289 | 0.32 | 92 |
| > +1c | 0.0931 | +0.1569 | 0.14 | 92 |
| > +2c | 0.0600 | +0.1900 | 0.09 | 92 |

Judge this system on the `> +0c` row, secondarily `±1c`. The ±2c thresholds routinely resolve before they are asked — a Brier near zero against a base rate of 0 or 1 measures nothing. **Do not average across the grid and quote the result as 'the Brier score'.**

**Predictive distribution**

- PIT mean: **0.470** (target 0.500)
- 80% interval coverage: **91.3%** (target 80.0%)
- Residual sd 2.06c vs claimed sigma 1.59c (ratio 1.30)
- Spread check: **held** at n_eff = 12.4 (needs 20). Errors currently look wider than the claimed sigma, but that comparison is not yet evidence.

**Reliability** (pooled across thresholds; bins with n<3 suppressed)

| bin | n | predicted | observed | gap |
|---|---|---|---|---|
| 0.0–0.1 | 126 | 0.032 | 0.016 | -1.7pp |
| 0.1–0.3 | 88 | 0.196 | 0.114 | -8.3pp |
| 0.3–0.5 | 63 | 0.386 | 0.206 | -18.0pp |
| 0.5–0.7 | 68 | 0.601 | 0.574 | -2.8pp |
| 0.7–0.9 | 64 | 0.801 | 0.828 | +2.7pp |
| 0.9–1.0 | 51 | 0.955 | 1.000 | +4.5pp |

### mode = `prior` (n = 34)

- Effective n, by error correlation: **8.6** (lag-1 r = +0.60)
- Effective n, by price-change correlation: **8.2** (lag-1 r = +0.61)
- **Gating on the lower: n_eff = 8.2** (the outcome figure).
- The two figures are close, which means the model is not yet removing much of the day-to-day overlap between consecutive forecasts.

- **Nothing is concludable at n_eff = 8.2.** The numbers below are recorded so the series exists, not because they support a claim. Do not quote them as skill.

| threshold | Brier | vs 0.25 | base rate | n |
|---|---|---|---|---|
| > -2c | 0.0320 | +0.2180 | 0.97 | 34 |
| > -1c | 0.1201 | +0.1299 | 0.85 | 34 |
| > +0c **(headline)** | 0.2575 | -0.0075 | 0.35 | 34 |
| > +1c | 0.1096 | +0.1404 | 0.12 | 34 |
| > +2c | 0.0856 | +0.1644 | 0.09 | 34 |

Judge this system on the `> +0c` row, secondarily `±1c`. The ±2c thresholds routinely resolve before they are asked — a Brier near zero against a base rate of 0 or 1 measures nothing. **Do not average across the grid and quote the result as 'the Brier score'.**

**Predictive distribution**

- PIT mean: **0.442** (target 0.500)
- 80% interval coverage: **79.4%** (target 80.0%)
- Residual sd 1.21c vs claimed sigma 1.05c (ratio 1.15)
- Spread check: **held** at n_eff = 8.2 (needs 20). Errors currently look close to the claimed sigma, but that comparison is not yet evidence.

**Reliability** (pooled across thresholds; bins with n<3 suppressed)

| bin | n | predicted | observed | gap |
|---|---|---|---|---|
| 0.0–0.1 | 39 | 0.035 | 0.103 | +6.7pp |
| 0.1–0.3 | 30 | 0.183 | 0.133 | -5.0pp |
| 0.3–0.5 | 16 | 0.421 | 0.250 | -17.1pp |
| 0.5–0.7 | 19 | 0.566 | 0.474 | -9.2pp |
| 0.7–0.9 | 35 | 0.831 | 0.857 | +2.6pp |
| 0.9–1.0 | 31 | 0.975 | 0.968 | -0.7pp |

## Flagged regime windows

Stretches the weekly review flagged as a regime the model does not cover — single-day moves past ±5c, where news rather than diffusion is driving price. Recorded in `data/regime_windows.csv` (append-only). **Annotation only:** rows inside a window are scored exactly like every other row and are never excluded or down-weighted. The point is that a reviewer reading the calibration numbers above at higher n_eff can attribute error in these stretches to a known shock instead of reading it as drift or noise.

### `2026-09-08` to `2026-09-20` — issue #9

Upward run with three single-day moves past +5c (09-09, 09-10, 09-17) after roughly nine near-flat days. Momentum picked the run up late and light rather than missing it outright, so this is the milder form of the deaf-to-news failure. Flagged by the weekly review; no model, feature, or constant was changed.

- Observed days in window: **13**
- Largest single-day move: **+7.31c** on `2026-09-09`
- Cumulative change, last close before the window to its last day: **+32.56c**
- `model` mode: 13 scored forecast(s) inside, mean absolute error 1.69c (mean error +0.64c, i.e. the model undershot on average) vs 0.75c across the 79 model-mode row(s) outside every flagged window.

## Known limitations

- **The model is deaf to news.** Its worst historical call was a +48.5c week predicted at +6.5c, driven by a geopolitical supply shock. Momentum is a lagging echo when news drives price, not a leading signal. Expect the calibration to degrade in exactly those weeks — the flagged regime windows above are where that has happened in the daily record so far.
- **The prior constants are measured on one regime.** M5 (2026-10-31) replaced the guessed `PRIOR_SIGMA_C`/`PRIOR_SHRINK` with values measured on 98 daily changes (sigma 1.60c, shrink 0.69, daily lag-1 rho +0.666) — a record that includes one news-driven window. They only matter if the bootstrap ever runs again; re-measure with `forecast/measure_prior.py` before trusting them on a new grade or series.

