# Quantitative Asset Management | The Evaluation Engine

**Independent implementation and analysis · Frankfurt School of Finance & Management · 2026**

A rolling out-of-sample portfolio evaluation framework comparing six asset-allocation rules on **30 US industry portfolios**. The project examines estimation error, transaction costs, inadvertent look-ahead bias and sample-window length.

## Research design

- **561 monthly out-of-sample observations**, January 1980–September 2026, with a 120-month trailing estimation window.
- Six strategies: equal weight, inverse volatility, plug-in mean–variance, shrinkage mean–variance, long-only constrained mean–variance and global minimum variance.
- Annualized excess return, volatility, Sharpe ratio, certainty equivalent, turnover, gross exposure and net performance after **10bp per unit traded**.
- Three experiments: deliberate one-month look-ahead, 60/120/240-month windows and **100 simulated stationary histories**.

## Main results

| Strategy | Gross Sharpe | Net Sharpe | Mean turnover | Gross exposure |
| --- | ---: | ---: | ---: | ---: |
| 1/N | 0.5553 | 0.5531 | 0.0308 | 1.0000 |
| Inverse volatility | 0.5734 | **0.5711** | 0.0294 | 1.0000 |
| Plug-in MV | 0.3364 | 0.2080 | 9.1885 | 30.4477 |
| Shrinkage MV | **0.6006** | 0.5621 | 1.1290 | 6.5346 |
| Constrained MV | 0.5255 | 0.5135 | 0.1975 | 1.0000 |
| Minimum variance | 0.5831 | 0.5400 | 0.4706 | 4.1217 |

**Interpretation:** shrinkage leads before trading costs, but inverse volatility has the highest net Sharpe. The unconstrained plug-in rule exhibits extreme turnover and leverage, which undermines its implementability.

## Estimation error and backtest integrity

The in-sample hindsight-optimal Sharpe ratio is **1.072**, compared with **0.3364** for the investable rolling plug-in strategy. A deliberate one-month look-ahead inflates the plug-in Sharpe to **2.3366**, illustrating why data alignment is a fundamental risk-control issue.

In actual data, plug-in MV Sharpe for 60/120/240-month windows is **0.2646 / 0.3364 / 0.1787**. In the stationary Monte Carlo experiment, the corresponding mean Sharpe rises **0.1863 / 0.3171 / 0.4720**. Only **9 of 100** simulated histories have worse 240-month than 120-month plug-in performance.

## Notebook, data and figures

The prepared publication package contains the submitted notebook, the two required datasets, professor-supplied shrinkage/optimization modules, detailed results and **13 original graphs**. The graphs are intended to be displayed inline beside the corresponding analysis after their binary files have been published. The original notebook retains its submitted group metadata and AI-assistance disclosure for provenance; no separate acknowledgements section is included.

**Publication status:** the full 55-file package has been prepared, but the notebook, datasets and image files are not yet all on this GitHub branch. This README intentionally does not embed broken image links or claim a clean-clone execution. See [validation notes](VALIDATION.md).

The project is an academic backtest, not investment advice.
