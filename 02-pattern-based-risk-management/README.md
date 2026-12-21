# Pattern-Based Risk Management for Momentum Portfolios

**Quantitative Asset Management · Frankfurt School of Finance & Management · 2026**  
**Individual research, implementation and analysis: Ishita Pandey**  
*Historical data collection was undertaken collaboratively as part of the course group.*

## Research question

**Does a triple-top breakdown exit overlay improve the risk-adjusted performance of a conventional momentum portfolio?**

The project tests a daily, pattern-based risk-management overlay on a monthly 12–2 momentum strategy using historical S&P 100 constituents. The central comparison is the triple-top portfolio (P4) against a conventional 5% trailing-stop portfolio (P3), with unmodified momentum (P2) and equal-weight (P1) as additional benchmarks.

The hypothesis is motivated by momentum research and computational pattern recognition, not by the observed backtest results. A triple-top breakdown is treated as a potential signal of weakening demand near a prior price ceiling; the analysis does **not** claim that the pattern necessarily predicts negative returns.

## Main findings

<figure>
<img src="figures/primary_sharpe.svg" alt="Net annualized Sharpe ratios for the four primary portfolios"/>
<figcaption>Net annualized Sharpe ratios, January 2016–December 2025. All portfolios use the same common daily accounting engine and transaction-cost convention.</figcaption>
</figure>

| Portfolio | Rule | Net Sharpe | CAGR | Max drawdown | Annual turnover | Average liquid equity |
|---|---|---:|---:|---:|---:|---:|
| P1 | Equal-weight eligible S&P 100 | 0.8045 | 13.53% | −33.30% | 0.69× | 95.93% |
| P2 | 12–2 momentum | 0.8929 | 13.65% | −26.80% | 5.63× | 91.81% |
| P3 | Momentum + 5% trailing stop | 0.4998 | 7.56% | −20.12% | 13.65× | 67.74% |
| **P4** | **Momentum + triple-top exit** | **0.8339** | **12.81%** | **−26.96%** | **6.01×** | **90.53%** |

**The key conclusion is deliberately qualified:** P4 has a higher point-estimate Sharpe than the 5% stop comparator P3 (+0.3341), but the paired six-month circular block bootstrap does not reject equal Sharpe at the 5% level (95% interval −0.0512 to +0.6802; p = 0.0738). P4 underperforms unmodified momentum P2 by 0.0590 Sharpe units, a statistically significant difference in the submitted bootstrap (95% interval −0.0946 to −0.0179; p = 0.0036). The study therefore does **not** establish that the triple-top overlay adds value beyond both benchmarks.

## Statistical evidence

<figure>
<img src="figures/paired_bootstrap.svg" alt="Paired block bootstrap confidence intervals for Sharpe differences"/>
<figcaption>Paired circular moving-block bootstrap, 10,000 draws, seed 2026. Six-month blocks are primary; 3- and 12-month blocks are sensitivity checks.</figcaption>
</figure>

| Contrast | Sharpe difference | 95% basic interval | p-value |
|---|---:|---:|---:|
| P4 − P3 (primary) | +0.3341 | [−0.0512, +0.6802] | 0.0738 |
| P4 − P2 (secondary) | −0.0590 | [−0.0946, −0.0179] | 0.0036 |
| P4 − P3, development-frequency-matched stop | −0.0275 | [−0.0814, +0.0341] | 0.3550 |

The frequency-matched stop is calibrated on the 2010–2015 development period to approximate P4's development-period exit count. Its final-period Sharpe is 0.8614 versus 0.8339 for P4. This comparison weakens the claim that the triple-top pattern contributes unique information beyond a stop rule with similar exit frequency. Matching exit counts does not match timing, security selection or risk, so this is exploratory rather than a causal decomposition.

## Strategy construction

### Data and sample

- 152 historical S&P 100 securities identified by permanent FIGI.
- 4,425 daily sessions, June 2008–December 2025.
- Annual December constituent snapshots, used for the following calendar year.
- Bloomberg-derived adjusted closes and total-return indices; Yahoo Finance recovery data; Kenneth French and course risk-free/factor series.
- Initialization: June 2008–December 2009.
- Development and calibration: January 2010–December 2015.
- Final evaluation: January 2016–December 2025 (120 months).

### Portfolios

- **P1 — Equal weight:** equally weight all eligible securities.
- **P2 — Momentum:** equally weight the top 20% by 12–2 total-return momentum.
- **P3 — Trailing stop:** P2 with a 5% drawdown from the running high since rebalance.
- **P4 — Triple top:** P2 with a confirmed triple-top breakdown exit.

Monthly momentum uses the total-return index at month-end t−2 divided by the index at t−13, minus one. The ranking is formed at the prior month-end and positions are entered at the first session close of the holding month. Daily risk-management signals execute only on the next available close.

### Triple-top detector

The primary detector uses:
- 20-session trailing highs;
- a 3% confirmation decline from a candidate peak;
- at least 10 sessions between confirmed peaks;
- 2.5% tolerance around the mean of the three peaks;
- valleys at least 3% below adjacent peaks;
- a 120-session maximum pattern span.

The lower of the two valleys defines support. A signal is generated only after a close breaks support; execution occurs at the next available session close. A real development-period example is included in the original submitted notebook.

### Daily portfolio accounting

The monthly course backtest engine was replaced with a daily self-financing ledger because intramonth exits and missing observations require daily accounting. Positions are valued using total-return indices; cash earns the daily risk-free rate. Actual purchases and sales incur 10 basis points per dollar traded, including initial purchases. Risk-management exits take priority over scheduled monthly rebalances. Proceeds remain in cash until the next rebalance.

The main metric is net annualized Sharpe. The analysis also reports excess return, excess volatility, certainty equivalent, CAGR, maximum drawdown, annualized turnover and cost burden, liquid equity, locked-claim exposure and exit counts.

## Additional evidence and robustness

<figure>
<img src="figures/portfolio_exposure.svg" alt="Average portfolio allocation by primary strategy"/>
<figcaption>Average daily closing allocation. Locked claims are retained as risky claims but are excluded from liquid allocation and cannot be traded until valuation resumes.</figcaption>
</figure>

P3's frequent stop exits (1,270) reduce average liquid equity to 67.74% and increase annualized turnover to 13.65×. P4 records 61 exits, with 90.53% average liquid equity and 6.01× annualized turnover. P4's advantage over P3 is therefore not a pure pattern effect: the strategies spend materially different amounts of time invested in liquid equities and incur different trading costs.

The primary P4–P3 Sharpe difference remains positive in 9 of 10 one-at-a-time parameter/cost sensitivity scenarios. However, the development-frequency-matched stop comparison reverses the point estimate. At higher trading costs (20 and 50 bps), P4 continues to have a higher Sharpe than P3 in the submitted stress grid, but those comparisons do not substitute for inference.

Historical crisis slices are descriptive:
- COVID selloff (February–March 2020): P4 −14.16%, P3 −8.57%.
- 2022 bear market: P4 −9.15%, P3 −13.90%.

P3's lower drawdowns in some parts of the sample must be interpreted alongside its lower equity exposure and high exit frequency.

## Exploratory extension: 52-week-high momentum

An additional ranking score replaces 12–2 momentum with adjusted price divided by its preceding 252-session high. This extension was introduced after the original final-period results were observed and is therefore **exploratory**, not a prespecified confirmation test.

| Portfolio | Rule | Net Sharpe |
|---|---|---:|
| P5 | 52-week-high ranking | 0.6990 |
| P6 | 52-week-high + 5% stop | 0.4954 |
| P7 | 52-week-high + triple top | 0.6652 |

P7 does not outperform P5 in the submitted paired bootstrap (difference −0.0338; p = 0.0195). P7 versus P6 is not statistically significant (difference +0.1698; p = 0.1775). The alternative ranking also has a different eligible universe because it requires 252 complete adjusted-price observations.

<figure>
<img src="figures/52week_sharpe.svg" alt="Sharpe ratios for conventional momentum and 52-week high momentum strategies"/>
<figcaption>Exploratory 52-week-high ranking strategies. These were introduced after observing the main-period results and should not be read as independent confirmation.</figcaption>
</figure>



## Visual research record

The charts below summarize the remaining reported evidence from the submitted notebook. Each is a chart of the saved submission outputs; it is not a fresh recalculation.

### Return, drawdown and implementation

![Compounded annual growth rate](figures/cagr.svg)

![Maximum drawdown](figures/drawdown.svg)

![Annualized turnover](figures/turnover.svg)

![Risk-management exit counts](figures/exit_counts.svg)

![Average locked-claim exposure](figures/locked_claims.svg)

### Signal evidence and robustness

![Cost-sensitivity comparison](figures/cost_stress.svg)

![Parameter and stress-test robustness](figures/stress_evidence.svg)

![Frequency-matched stop comparison](figures/stop_comparison.svg)

![Sensitivity to retrospective terminal recovery](figures/recovery_sensitivity.svg)

### Historical stress periods

![COVID selloff performance](figures/crisis_2020.svg)

*P2, P3 and P4 only; short-window returns are descriptive.*

![2022 bear market performance](figures/crisis_2022.svg)

*P2, P3 and P4 only; short-window returns are descriptive.*

### Supplementary factor and alternative-ranking evidence

**Four-factor regression context:** the submitted notebook reports annual alpha estimates and t-statistics of 0.25% (t = 0.3652) for P1, 0.69% (t = 0.5349) for P2, −2.20% (t = −1.0322) for P3 and −0.06% (t = −0.0476) for P4. These estimates are not statistically significant at conventional levels.

![Conventional and 52-week-high momentum](figures/52week_comparison.svg)

## Data quality, accounting assumptions and limitations

The final data audit records:
- 17,362 recovered closing prices;
- 2,917 observations with missing closing prices but an available TRI;
- 27 internal TRI gap sessions;
- 26 terminal-event records;
- **zero verified incremental terminal returns**.

The primary accounting policy therefore freezes an unobservable position as a non-tradable claim at its last observed TRI value. If TRI resumes, the cumulative change is recognized. Terminal recovery scenarios at 100%, 50% and 0% of the last observed value are retrospective accounting sensitivities: terminal classification uses future information and is not an executable point-in-time liquidation. The primary P4–P3 Sharpe difference remains positive across these recovery assumptions, but the result is conditional on the locked-claim policy and the supplied data freeze.

Other limitations include approximate annual membership snapshots, possible stale unchanged vendor quotes, adjusted prices as proxies for chart resistance levels, a short ten-year final evaluation, a concentrated US large-cap universe, simplified market impact and taxes, and no verified terminal-event proceeds. The backtest is not a fully verified point-in-time corporate-action or execution record.

## Published materials and reproducibility

| Path | Contents |
|---|---|
| `README.md` | Research question, methodology, findings and charts |
| `figures/` | Source-backed SVG charts prepared from the submitted output tables |
| `results/` | Main performance, inference, stress, experiment and exposure tables |
| `data/README.md` | Data dictionary, provenance and access conditions |
| `VALIDATION.md` | Validation status and material caveats |

**Data access:** Bloomberg-derived security-level files are not included in this public repository. Historical data collection was undertaken collaboratively, and the underlying data may be subject to platform redistribution restrictions. A local rerun requires authorised source files in `data/QAM_data_final/` and the original submitted notebook from the course archive. The public project release includes the research write-up, source-backed charts and selected aggregate result tables. The full submitted notebook and HTML export are retained in the course submission archive but are not currently published in this repository. A clean rerun from an authorised local data copy has not been certified as part of this publication.

## References

- George, T. J. & Hwang, C. Y. (2004). The 52-Week High and Momentum Investing. *The Journal of Finance*, 59(5), 2145–2176.
- Jegadeesh, N. & Titman, S. (1993). Returns to Buying Winners and Selling Losers. *The Journal of Finance*, 48(1), 65–91.
- Lo, A. W., Mamaysky, H. & Wang, J. (2000). Foundations of Technical Analysis: Computational Algorithms, Statistical Inference, and Empirical Implementation. *The Journal of Finance*, 55(4), 1705–1765.

**Contribution:** I completed the research design, strategy and detector implementation, portfolio accounting engine, statistical inference, robustness experiments, code, and interpretation. Historical data collection was conducted collaboratively for the course. The original notebook retains the formal course group metadata and AI-assistance disclosure.

*Academic quantitative research; not investment advice.*
