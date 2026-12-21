# 01 | The Evaluation Engine

**Quantitative Asset Management · Assignment 1 · Frankfurt School of Finance & Management**

A rolling out-of-sample evaluation framework comparing six portfolio-allocation rules on 30 US industry portfolios. The analysis examines estimation error, turnover, transaction costs, look-ahead bias, estimation-window choice and Monte Carlo evidence under a stationary data-generating process.

## Research design

- 30 US industry portfolios and monthly returns.
- 120-month trailing estimation window and 561 out-of-sample monthly decisions.
- Six strategies: equal weight, inverse volatility, plug-in mean–variance, shrinkage mean–variance, constrained mean–variance and global minimum variance.
- Performance measures include excess return, volatility, Sharpe ratio, certainty equivalent, turnover and gross exposure.
- Transaction costs are modelled at 10 basis points per unit traded.

## Main results

| Strategy | Gross Sharpe | Net Sharpe | Mean turnover | Gross exposure |
|---|---:|---:|---:|---:|
| Equal weight | 0.5553 | 0.5531 | 0.0308 | 1.0000 |
| Inverse volatility | 0.5734 | **0.5711** | 0.0294 | 1.0000 |
| Plug-in mean–variance | 0.3364 | 0.2080 | 9.1885 | 30.4477 |
| Shrinkage mean–variance | **0.6006** | 0.5621 | 1.1290 | 6.5346 |
| Constrained mean–variance | 0.5255 | 0.5135 | 0.1975 | 1.0000 |
| Minimum variance | 0.5831 | 0.5400 | 0.4706 | 4.1217 |

Shrinkage has the highest gross Sharpe, while inverse volatility has the highest net Sharpe in the submitted backtest. The plug-in strategy's high turnover and gross exposure materially reduce its net result.

## Portfolio performance and implementation

![Gross and net Sharpe ratios](figures/A4_sharpe_comparison.png)

![Out-of-sample risk-return comparison](figures/A4_risk_return_scatter.png)

![Turnover and gross exposure](figures/A4_turnover_and_exposure.png)

![Plug-in mean-variance portfolio weights](figures/A4_plugin_weight_heatmap.png)

![Cumulative wealth paths](figures/A4_cumulative_total_wealth.png)

## Estimation error and backtest integrity

The hindsight-optimal Sharpe ratio is 1.072 versus 0.3364 for rolling out-of-sample plug-in mean–variance. Deliberately adding a one-month look-ahead raises the plug-in Sharpe to 2.3366. This is an invalid information set and is included as a diagnostic, not as a performance result.

![In-sample versus out-of-sample performance](figures/A5_in_sample_vs_oos.png)

![Sharpe inflation from look-ahead](figures/B1_lookahead_sharpe.png)

## Estimation-window sensitivity and Monte Carlo

In the historical data, plug-in mean–variance Sharpe for 60, 120 and 240-month windows is 0.2646, 0.3364 and 0.1787, respectively. Shrinkage mean–variance records 0.4767, 0.6006 and 0.5047.

In 100 simulated stationary histories, mean plug-in Sharpe rises from 0.1863 at 60 months to 0.3171 at 120 months and 0.4720 at 240 months. The contrast illustrates how a longer estimation window can help in a stationary setting while hurting in a changing historical environment.

![Historical window-length sensitivity](figures/B2_real_window_sharpes.png)

![Monte Carlo mean Sharpe and dispersion](figures/B3_simulation_mean_sd.png)

![Monte Carlo Sharpe distribution](figures/B3_simulation_boxplot.png)

![Stationary-world estimation-window effect](figures/B3_simulated_window_effect.png)

![Paired 120-month and 240-month Monte Carlo outcomes](figures/B3_240_vs_120_scatter.png)

## Risk aversion

The certainty-equivalent sensitivity shows how risk aversion changes the scale of unconstrained mean–variance allocations and the trade-off between expected excess return and variance.

![Certainty equivalent under alternative risk-aversion coefficients](figures/A6_gamma_ce.png)

## Files

| Path | Contents |
|---|---|
| `notebooks/evaluation_engine.ipynb` | Executable notebook and analysis narrative |
| `src/` | Course-provided shrinkage and optimization modules |
| `data/` | The two course data files used in the assignment |
| `results/` | Performance, weights, gross/net returns and Monte Carlo outputs |
| `figures/` | All 13 original charts |
| `VALIDATION.md` | Execution evidence and methodological limitations |

## Reproduction

From this project folder:

```bash
python -m pip install -r requirements.txt
jupyter lab notebooks/evaluation_engine.ipynb
```

The notebook has passed the repository's clean-checkout GitHub Actions workflow. See [validation notes](VALIDATION.md) and the [successful run](https://github.com/ishita-p98/Quantitative-Asset-Management/actions/runs/46451602556).

## Limitations

- The industry portfolios are historical test assets, not a fully investable universe with realistic financing and shorting constraints.
- Annualized Sharpe differences among stable rules should not be overinterpreted without uncertainty estimates.
- Trading costs are simplified to a fixed 10bp per unit traded.
- The stationary Gaussian Monte Carlo design omits regime shifts and time-varying parameters.
- The look-ahead experiment intentionally violates implementable information timing.

*Individual assignment; academic portfolio research, not investment advice.*
