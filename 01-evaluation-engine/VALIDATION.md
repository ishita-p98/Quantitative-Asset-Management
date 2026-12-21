# Validation and provenance

The figures, result tables and notebook originate from the submitted `Assignment1_8530414.zip` archive. The supplied professor modules are included unchanged in `src/` and are not represented as personally authored implementations.

## Source-level checks

- The submission includes a 31-cell notebook, two professor-supplied Python modules, two required CSV data files, and **13** PNG figures.
- The saved performance table matches the figures quoted in the README.
- The equal-weight and inverse-volatility check values agree with the assignment reference to the stated rounding.
- The original notebook retains its submitted authorship and AI-assistance disclosure.
- The notebook's setup cell has been adjusted to find `data/` and `src/` in the organized repository; the numerical logic has not been intentionally modified.

## Clean-checkout execution — passed

The complete notebook **executed successfully** in GitHub Actions from a fresh checkout with the published CSV inputs and supplied helper modules, including the 100-history Monte Carlo study. The workflow verified the key result tables and all 13 published figures. The executed notebook is retained as a workflow artifact.

[Successful end-to-end validation run](https://github.com/ishita-p98/Quantitative-Asset-Management/actions/runs/46451602556).

This confirms technical reproducibility, not independent economic validation of every modelling assumption or an external audit of the source data.

## Data and economic limitations

Monthly source returns are in percentage points and must be divided by 100. Trading turnover uses drifted holdings, and the next month bears the cost. The 1980–2026 sample is historical; hindsight-optimal weights and deliberately shifted estimation windows are not implementable. The professor-supplied optimizer and shrinkage estimators determine exact grading-compatible results.
