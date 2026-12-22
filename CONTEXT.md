# CONTEXT.md

_Regenerated 2026-12-22T19:55:13+00:00 by `forecast/score.py`. Do not hand-edit._

This file is the working state of a daily gas-price forecast calibration loop. It is written for two readers: a human skimming, and a fresh Claude session with no memory of this project. If you are the latter, read DESIGN.md next — it holds the reasoning, the rejected alternatives, and the invariants.

## What this system does

Every day a GitHub Actions job scrapes the AAA national average, scores yesterday's forecast against what actually happened, then makes a new forecast for tomorrow. The forecast is not the product — **the calibration record is**. The question being answered is 'when this system says 70%, does it happen about 70% of the time?'

The target is always the **change** in price, never the level, and thresholds are relative to the level at forecast time.

## Data on hand

- Observations: **145**
- Range: `2026-07-24` to `2026-12-22`
- Gaps: **2** — [(datetime.date(2026, 12, 5), datetime.date(2026, 12, 10)), (datetime.date(2026, 12, 12), datetime.date(2026, 12, 16))]
- Forecasts written: **136**
- Forecasts scored: **133**
- Awaiting outcome: **3**

Most recent scored call — `2026-12-22` (`prior` mode): predicted **-0.54c**, actual **+1.03c**, error **+1.57c**.

## What the model is keying on

Standardised ridge coefficients, refit on all **127** training rows available today. Units are cents of predicted next-day change per one standard deviation of the feature, so the magnitudes are directly comparable to each other.

| feature | weight | what it is |
|---|---|---|
| `d1` | +1.209 | yesterday's change |
| `d2` | -0.575 | the change 2 days ago |
| `wk` | +0.361 | 7-day change |
| `ma7` | +0.361 | mean of the last 7 daily changes |
| `ma3` | +0.203 | mean of the last 3 daily changes |
| `vol7` | -0.107 | volatility of the last 7 daily changes |
| `d3` | -0.097 | the change 3 days ago |
| `dow` | -0.065 | day of week (of the target) |

Largest: `d1` at +1.209, 2.1× the next-largest (`d2`).

DESIGN.md §10 found on weekly data that last period's change dominates everything else by roughly 3×, with the mechanism being staggered repricing — stations don't all move at once, so a shock keeps propagating for days. **If `d1` is not on top here, that is a genuine finding about daily data**, not a bug: it would mean the daily dynamics differ from the weekly ones this design was built on. Worth investigating before trusting the forecasts.

## Calibration

`prior` and `model` rows are reported separately and never pooled. Prior-mode rows are bootstrap output and say nothing about model skill.

### mode = `model` (n = 93)

- Effective n, by error correlation: **84.3** (lag-1 r = +0.05)
- Effective n, by price-change correlation: **12.6** (lag-1 r = +0.76)
- **Gating on the lower: n_eff = 12.6** (the outcome figure).

- **Nothing is concludable at n_eff = 12.6.** The numbers below are recorded so the series exists, not because they support a claim. Do not quote them as skill.

| threshold | Brier | vs 0.25 | base rate | n |
|---|---|---|---|---|
| > -2c | 0.1225 | +0.1275 | 0.74 | 93 |
| > -1c | 0.1266 | +0.1234 | 0.54 | 93 |
| > +0c **(headline)** | 0.1201 | +0.1299 | 0.31 | 93 |
| > +1c | 0.0921 | +0.1579 | 0.14 | 93 |
| > +2c | 0.0594 | +0.1906 | 0.09 | 93 |

Judge this system on the `> +0c` row, secondarily `±1c`. The ±2c thresholds routinely resolve before they are asked — a Brier near zero against a base rate of 0 or 1 measures nothing. **Do not average across the grid and quote the result as 'the Brier score'.**

**Predictive distribution**

- PIT mean: **0.469** (target 0.500)
- 80% interval coverage: **91.4%** (target 80.0%)
- Residual sd 2.06c vs claimed sigma 1.59c (ratio 1.29)
- Spread check: **held** at n_eff = 12.6 (needs 20). Errors currently look wider than the claimed sigma, but that comparison is not yet evidence.

**Reliability** (pooled across thresholds; bins with n<3 suppressed)

| bin | n | predicted | observed | gap |
|---|---|---|---|---|
| 0.0–0.1 | 128 | 0.032 | 0.016 | -1.7pp |
| 0.1–0.3 | 89 | 0.196 | 0.112 | -8.4pp |
| 0.3–0.5 | 64 | 0.386 | 0.203 | -18.3pp |
| 0.5–0.7 | 69 | 0.603 | 0.580 | -2.3pp |
| 0.7–0.9 | 64 | 0.801 | 0.828 | +2.7pp |
| 0.9–1.0 | 51 | 0.955 | 1.000 | +4.5pp |

### mode = `prior` (n = 40)

- Effective n, by error correlation: **10.0** (lag-1 r = +0.60)
- Effective n, by price-change correlation: **9.2** (lag-1 r = +0.63)
- **Gating on the lower: n_eff = 9.2** (the outcome figure).
- The two figures are close, which means the model is not yet removing much of the day-to-day overlap between consecutive forecasts.

- **Nothing is concludable at n_eff = 9.2.** The numbers below are recorded so the series exists, not because they support a claim. Do not quote them as skill.

| threshold | Brier | vs 0.25 | base rate | n |
|---|---|---|---|---|
| > -2c | 0.0355 | +0.2145 | 0.97 | 40 |
| > -1c | 0.1297 | +0.1203 | 0.82 | 40 |
| > +0c **(headline)** | 0.2374 | +0.0126 | 0.33 | 40 |
| > +1c | 0.1114 | +0.1386 | 0.12 | 40 |
| > +2c | 0.0729 | +0.1771 | 0.07 | 40 |

Judge this system on the `> +0c` row, secondarily `±1c`. The ±2c thresholds routinely resolve before they are asked — a Brier near zero against a base rate of 0 or 1 measures nothing. **Do not average across the grid and quote the result as 'the Brier score'.**

**Predictive distribution**

- PIT mean: **0.463** (target 0.500)
- 80% interval coverage: **82.5%** (target 80.0%)
- Residual sd 1.16c vs claimed sigma 1.14c (ratio 1.02)
- Spread check: **held** at n_eff = 9.2 (needs 20). Errors currently look close to the claimed sigma, but that comparison is not yet evidence.

**Reliability** (pooled across thresholds; bins with n<3 suppressed)

| bin | n | predicted | observed | gap |
|---|---|---|---|---|
| 0.0–0.1 | 46 | 0.037 | 0.087 | +5.0pp |
| 0.1–0.3 | 38 | 0.182 | 0.132 | -5.1pp |
| 0.3–0.5 | 21 | 0.412 | 0.238 | -17.4pp |
| 0.5–0.7 | 24 | 0.570 | 0.542 | -2.8pp |
| 0.7–0.9 | 40 | 0.823 | 0.900 | +7.7pp |
| 0.9–1.0 | 31 | 0.975 | 0.968 | -0.7pp |

## Flagged regime windows

Stretches the weekly review flagged as a regime the model does not cover — single-day moves past ±5c, where news rather than diffusion is driving price. Recorded in `data/regime_windows.csv` (append-only). **Annotation only:** rows inside a window are scored exactly like every other row and are never excluded or down-weighted. The point is that a reviewer reading the calibration numbers above at higher n_eff can attribute error in these stretches to a known shock instead of reading it as drift or noise.

### `2026-09-08` to `2026-09-20` — issue #9

Upward run with three single-day moves past +5c (09-09, 09-10, 09-17) after roughly nine near-flat days. Momentum picked the run up late and light rather than missing it outright, so this is the milder form of the deaf-to-news failure. Flagged by the weekly review; no model, feature, or constant was changed.

- Observed days in window: **13**
- Largest single-day move: **+7.31c** on `2026-09-09`
- Cumulative change, last close before the window to its last day: **+32.56c**
- `model` mode: 13 scored forecast(s) inside, mean absolute error 1.69c (mean error +0.64c, i.e. the model undershot on average) vs 0.75c across the 80 model-mode row(s) outside every flagged window.

## Known limitations

- **The model is deaf to news.** Its worst historical call was a +48.5c week predicted at +6.5c, driven by a geopolitical supply shock. Momentum is a lagging echo when news drives price, not a leading signal. Expect the calibration to degrade in exactly those weeks — the flagged regime windows above are where that has happened in the daily record so far.
- **The prior constants are measured on one regime.** M5 (2026-10-31) replaced the guessed `PRIOR_SIGMA_C`/`PRIOR_SHRINK` with values measured on 98 daily changes (sigma 1.60c, shrink 0.69, daily lag-1 rho +0.666) — a record that includes one news-driven window. They only matter if the bootstrap ever runs again; re-measure with `forecast/measure_prior.py` before trusting them on a new grade or series.

