# Validation and provenance

The figures, result tables and notebook originate from the submitted `Assignment1_8530414.zip` archive. The supplied professor modules are included unchanged in `src/` and are not represented as personally authored implementations.

## Source-level checks

- The submission includes a 31-cell notebook, two professor-supplied Python modules, two required CSV data files, and **13** PNG figures.
- The saved performance table matches the figures quoted in the README.
- The equal-weight and inverse-volatility check values agree with the assignment reference to the stated rounding.
- The original notebook retains its submitted authorship and AI-assistance disclosure.
- The notebook's setup cell has been adjusted to find `data/` and `src/` in the organized repository; the numerical logic has not been intentionally modified.

## Not yet independently certified

A clean environment run of all notebook cells, including the 100-history Monte Carlo study, has not yet been completed after reorganizing the files. A successful parse of notebook JSON or matching saved CSVs is not a substitute for an end-to-end rerun. Results remain the group's submitted output and should not be described as freshly recalculated.

## Data and economic limitations

Monthly source returns are in percentage points and must be divided by 100. Trading turnover uses drifted holdings, and the next month bears the cost. The 1980–2026 sample is historical; hindsight-optimal weights and deliberately shifted estimation windows are not implementable. The professor-supplied optimizer and shrinkage estimators determine exact grading-compatible results.
