# Validation and provenance

The portfolio's original notebook, figures and result tables were drawn from the completed `Assignment1_8530414.zip` submission. The assignment's two supplied Python helper modules are third-party teaching materials and must retain attribution.

## Checks against the saved submission

- The submission includes a 31-cell notebook, two professor-supplied Python modules, two required CSV files and 13 figures.
- The saved performance table agrees with the values quoted in the README.
- Equal-weight and inverse-volatility outputs match the assignment's reference values to the stated rounding.
- The notebook retains its original submitted authorship and AI-assistance disclosure.
- The prepared notebook setup was adapted to the repository's `data/` and `src/` directories without intentionally changing its numerical logic.

## Remaining verification

A complete fresh execution of all notebook cells, including the 100-history Monte Carlo experiment, has **not yet been verified** after reorganizing the package. Results should be treated as saved submission outputs until a clean-checkout run succeeds.

The source returns are in percentage points and must be converted to decimal form. The assignment's turnover uses post-return drifted weights and charges trading costs to the following month. Look-ahead experiments and hindsight-optimal weights are deliberately non-investable.
