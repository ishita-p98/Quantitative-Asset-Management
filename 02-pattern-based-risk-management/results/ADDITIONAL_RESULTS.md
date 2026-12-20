# Experiment log excerpts and additional findings

The full 307-row experiment history was inspected locally. The main public summary is included in `results/experiment_summary.csv`; detailed security-level ledgers, trades and signal identifiers are not published as default artefacts. This avoids unnecessarily exposing per-security derived records from the licensed input universe.

## Selected additional results

### Primary stress tests

| Scenario | P4 Sharpe | P3 Sharpe | P4 − P3 |
|---|---:|---:|---:|
| Primary (10 bps) | 0.834 | 0.500 | +0.334 |
| 0 bps trading costs | 0.882 | 0.622 | +0.260 |
| 20 bps trading costs | 0.786 | 0.379 | +0.407 |
| 50 bps trading costs | 0.643 | 0.024 | +0.619 |
| 3% stop | 0.834 | 0.392 | +0.442 |
| 10% stop | 0.834 | 0.647 | +0.187 |
| Development-matched stop | 0.834 | 0.861 | −0.027 |

### Historical slices

| Period | P2 momentum | P3 stop | P4 triple top |
|---|---:|---:|---:|
| COVID selloff, Feb–Mar 2020 | −13.96% | −8.57% | −14.16% |
| 2022 bear market | −7.66% | −13.90% | −9.15% |

These short-window returns are descriptive, and no short-period Sharpe ratios are claimed.

### 52-week-high exploratory extension

| Portfolio | Net Sharpe | CAGR | Exits |
|---|---:|---:|---:|
| P5 52-week high | 0.699 | 9.93% | 0 |
| P6 52-week high + stop | 0.495 | 6.95% | 1,017 |
| P7 52-week high + triple top | 0.665 | 9.45% | 44 |

These variants were introduced after observing the main final period and are exploratory, not independent confirmation.
