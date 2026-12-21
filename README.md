# Quantitative Asset Management

A collection of applied quantitative-finance projects built around **out-of-sample testing, portfolio construction, market risk and evidence-based investment decisions**.

The repository is organized as two distinct projects. Each has its own research question, methodology, results and limitations. The first is the course's evaluation-engine assignment; the second is the subsequent group project, for which the research design, implementation and analysis were completed individually while historical data collection was collaborative.

## Projects

| Project | Research focus | What it demonstrates |
|---|---|---|
| **[01 · The Evaluation Engine](01-evaluation-engine/README.md)** | How do estimation error, constraints and transaction costs affect portfolio rules out of sample? | Six portfolio strategies, rolling backtests on 30 US industry portfolios, look-ahead-bias diagnostics, estimation-window sensitivity and stationary Monte Carlo experiments. |
| **[02 · Pattern-Based Risk Management](02-pattern-based-risk-management/README.md)** | Does a triple-top breakdown exit overlay improve a conventional momentum strategy? | Daily signal detection, monthly 12–2 momentum, self-financing portfolio accounting, terminal-data controls, paired block-bootstrap inference and robustness analysis. |

## Recommended reading order

1. Start with **The Evaluation Engine** for the portfolio-optimization and backtesting framework.
2. Continue with **Pattern-Based Risk Management** for an individual research project applying out-of-sample discipline to a technical exit overlay.

## Research standards

- **Point-in-time discipline:** decisions should use only information available at the decision date.
- **Relevant benchmarks:** compare an idea with the strategy it is intended to improve, as well as a simple baseline where appropriate.
- **Implementation-aware results:** show transaction costs, turnover, exposure and drawdowns alongside headline returns.
- **Statistical uncertainty:** distinguish a positive point estimate from evidence of a statistically reliable difference.
- **Transparent limitations:** document data access, missing observations, model assumptions and reproducibility boundaries.

## Data and reproducibility

The Evaluation Engine uses its published course data files and has a successful clean-checkout GitHub Actions run. The Pattern-Based Risk Management study relies on Bloomberg-derived security-level data that are not redistributed in this public repository. Its aggregate outputs and research documentation are published, but a fresh run requires an authorised local copy of the input data.

Each project has its own validation notes. Saved results are not presented as an independent audit of every source datum or assumption.

---

**Quantitative finance · Portfolio management · Financial econometrics · Risk management**

*Academic research and backtesting; not investment advice.*
