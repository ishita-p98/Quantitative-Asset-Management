# Quantitative Asset Management | The Evaluation Engine

**Independent implementation and analysis · Frankfurt School of Finance & Management · 2026**

A rolling out-of-sample portfolio evaluation framework comparing six asset-allocation rules on **30 US industry portfolios**. The project tests how estimation error, transaction costs, inadvertent look-ahead and sample-window length change apparently optimal investment decisions.

This repository documents the work I implemented for a course submission. The original notebook retains its submitted group metadata and AI-assistance disclosure for provenance; this portfolio does not include a separate acknowledgements section.

## At a glance

- **561 monthly out-of-sample decisions** from January 1980 to September 2026, using trailing 120-month estimation windows.
- Six rules: 1/N, inverse volatility, unconstrained mean–variance, shrinkage mean–variance, long-only constrained mean–variance, and global minimum variance.
- Portfolio returns, volatility, Sharpe, certainty equivalent, turnover, gross exposure, and net performance at **10 basis points per unit traded**.
- Three experiments: deliberate look-ahead, 60/120/240-month windows, and **100 simulated stationary histories**.

## Key empirical results

| Strategy | Gross Sharpe | Net Sharpe | Mean turnover | Gross exposure |
| --- | ---: | ---: | ---: | ---: |
| 1/N | 0.5553 | 0.5531 | 0.0308 | 1.0000 |
| Inverse volatility | 0.5734 | **0.5711** | 0.0294 | 1.0000 |
| Plug-in MV | 0.3364 | 0.2080 | 9.1885 | 30.4477 |
| Shrinkage MV | **0.6006** | 0.5621 | 1.1290 | 6.5346 |
| Constrained MV | 0.5255 | 0.5135 | 0.1975 | 1.0000 |
| Minimum variance | 0.5831 | 0.5400 | 0.4706 | 4.1217 |

**Interpretation:** shrinkage leads before trading costs, but inverse volatility has the strongest *net Sharpe* in the submitted backtest. The plug-in strategy exhibits extreme leverage and turnover and has a substantially negative certainty equivalent. Differences among nearby Sharpe ratios should not be overinterpreted without uncertainty estimates.

## Portfolio performance and implementation costs

![Gross and net Sharpe ratios across six rules](figures/A4_sharpe_comparison.png)

*Gross and net Sharpe ratios across six rules. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

![Out-of-sample risk-return comparison](figures/A4_risk_return_scatter.png)

*Out-of-sample risk-return comparison. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

![Turnover and gross exposure reveal implementation costs](figures/A4_turnover_and_exposure.png)

*Turnover and gross exposure reveal implementation costs. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

![Unconstrained plug-in MV weights and instability](figures/A4_plugin_weight_heatmap.png)

*Unconstrained plug-in MV weights and instability. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

![Illustrative cumulative wealth paths](figures/A4_cumulative_total_wealth.png)

*Illustrative cumulative wealth paths. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

## In-sample hindsight versus investable performance

The hindsight-optimal Sharpe ratio is **1.072**, versus **0.3364** for the rolling out-of-sample plug-in mean–variance strategy. The gap illustrates the costs of noisy expected-return estimation, especially when optimization amplifies errors.

![Hindsight Sharpe versus rolling out-of-sample Sharpe](figures/A5_in_sample_vs_oos.png)

*Hindsight Sharpe versus rolling out-of-sample Sharpe. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

## Look-ahead bias: one month is enough

A one-month look-ahead moves the plug-in MV Sharpe from **0.3364 to 2.3366**, and shrinkage MV from **0.6006 to 1.2446**. Equal weighting is unchanged because it does not estimate returns from the window. This is a deliberately invalid experiment, not an investable performance result.

![Sharpe inflation from a one-month look-ahead](figures/B1_lookahead_sharpe.png)

*Sharpe inflation from a one-month look-ahead. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

## Estimation-window sensitivity

In the actual data, plug-in MV Sharpe is **0.2646 / 0.3364 / 0.1787** for 60 / 120 / 240 months; shrinkage MV is **0.4767 / 0.6006 / 0.5047**. Longer estimation is not guaranteed to help in nonstationary markets.

![Out-of-sample Sharpe by estimation-window length](figures/B2_real_window_sharpes.png)

*Out-of-sample Sharpe by estimation-window length. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

## Stationary-world Monte Carlo

Across **100 simulated 801-month histories**, the mean plug-in MV Sharpe increases from **0.1863** (60 months) to **0.3171** (120) and **0.4720** (240). A longer window improves estimation in this stationary world. In only **9 of 100** histories does the 240-month plug-in strategy underperform its 120-month counterpart, contrasting with the historical data.

![Mean Sharpe and dispersion across 100 histories](figures/B3_simulation_mean_sd.png)

*Mean Sharpe and dispersion across 100 histories. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

![Distribution of simulated out-of-sample Sharpe ratios](figures/B3_simulation_boxplot.png)

*Distribution of simulated out-of-sample Sharpe ratios. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

![Estimation-window effect in a stationary world](figures/B3_simulated_window_effect.png)

*Estimation-window effect in a stationary world. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

![Paired simulated Sharpe outcomes at 120 and 240 months](figures/B3_240_vs_120_scatter.png)

*Paired simulated Sharpe outcomes at 120 and 240 months. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

## Risk aversion and certainty equivalent

Unconstrained mean–variance portfolio scaling changes as risk aversion changes; the Sharpe ratio is scale-invariant before costs under the idealized unconstrained setup, while certainty equivalent reflects the trade-off between expected excess return and variance. The submitted sensitivity results are preserved in `results/A6_gamma_sensitivity.csv`.

![Certainty equivalent under alternative risk-aversion coefficients](figures/A6_gamma_ce.png)

*Certainty equivalent under alternative risk-aversion coefficients. Source: original submitted notebook; results are conditional on the assignment data and conventions.*

## Repository map

| Location | Purpose |
| --- | --- |
| [`notebooks/evaluation_engine.ipynb`](notebooks/evaluation_engine.ipynb) | Original analysis, narrative, calculations and inline figures; reorganized import paths |
| [`src/`](src/) | Professor-supplied shrinkage and constrained-optimization implementations (not claimed as original authorship) |
| [`data/`](data/) | The two course-supplied data files used in Assignment 1 |
| [`results/`](results/) | Saved performance tables, weights, gross/net returns, simulation summaries and written answers |
| [`figures/`](figures/) | All **13** original submitted PNG figures |
| [`VALIDATION.md`](VALIDATION.md) | Source verification, portability and limitations |

## Reproducing the notebook

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open `notebooks/evaluation_engine.ipynb` and run all cells from the repository root or notebook folder. The original analysis uses only local files; no API key or internet connection is needed once dependencies are installed. **The reorganized notebook has not yet been rerun from top to bottom**, so the committed results remain those of the original submission.


## Group Project — Pattern-Based Risk Management for Momentum Portfolios

**Individual research, implementation and analysis by Ishita Pandey; historical data collection was collaborative.**

Does a daily triple-top breakdown exit overlay improve a monthly 12–2 momentum portfolio? This project compares equal weight, unmodified momentum, momentum with a 5% trailing stop and momentum with a triple-top exits using historical S&P 100 constituents.

The final point estimate is favourable against the stop-loss comparator, but the six-month paired block bootstrap does not reject equal Sharpe at 5% (P4−P3: +0.3341; p=0.0738). P4 is significantly below unmodified momentum (P4−P2: −0.0590; p=0.0036). The study therefore does not establish incremental value beyond both benchmarks.

**[Explore the pattern-based risk-management project](02-pattern-based-risk-management/README.md)** · **[Validation and data limitations](02-pattern-based-risk-management/VALIDATION.md)**

## Important limitations

- The 30 industries are historical value-weighted portfolios, not directly tradable assets with frictionless borrowing and shorting.
- Annualized Sharpe differences among stable rules may not be statistically distinguishable.
- Transaction costs are fixed at 10 bps per unit traded, an idealized historical assumption.
- The stationary Gaussian simulation deliberately excludes regime shifts and time-varying parameters.
- The look-ahead results intentionally violate implementable information timing.

**Academic portfolio research, not investment advice.**
