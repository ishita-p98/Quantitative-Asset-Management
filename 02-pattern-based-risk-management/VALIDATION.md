# Validation, provenance and data limitations

## Submission inspected

Source: `Project_8530414.zip`, including:
- `Project_submission.ipynb` — 29-cell final notebook with executed outputs.
- `Project_submission.html` — browser-readable export.
- `outputs_submission/` — aggregate performance, inference, experiment, stress, trade and ledger outputs, plus three separately saved 52-week-high figures.
- `QAM_data_final/` — consolidated research data and audit.
- `experiment_log_v5.csv` — earlier experiment register.

All 16 code cells in the submitted notebook have execution counts and saved outputs. Seventeen PNG images were extracted from notebook outputs and the submitted output folder and published as inline project figures.

## Primary results checked against saved files

The following values are from `outputs_submission/main_results.csv` and `inference.csv`:

| Strategy | Net Sharpe | CAGR | Max drawdown | Annual turnover |
|---|---:|---:|---:|---:|
| P1 equal weight | 0.8045 | 13.53% | −33.30% | 0.69× |
| P2 momentum | 0.8929 | 13.65% | −26.80% | 5.63× |
| P3 momentum + 5% stop | 0.4998 | 7.56% | −20.12% | 13.65× |
| P4 momentum + triple top | 0.8339 | 12.81% | −26.96% | 6.01× |

Primary P4–P3 paired block-bootstrap result: difference +0.3341; 95% interval [−0.0512, +0.6802]; p = 0.0738. Secondary P4–P2: difference −0.0590; interval [−0.0946, −0.0179]; p = 0.0036. Frequency-matched P3 stop comparison: P4–P3 difference −0.0275; interval [−0.0814, +0.0341]; p = 0.3550.

## What was and was not validated for this publication

- The final notebook JSON, saved outputs, source narratives, main result table, inference files and experiment logs were inspected.
- The original 29-cell notebook is preserved as the primary research artefact in the prepared local publication package; the public GitHub page currently exposes the written methodology, result tables and chart summaries. The full executed notebook and its complete cell outputs have not yet been committed to the public branch.
- Seventeen plots were extracted from the submitted notebook outputs. Eighteen repository-native SVG research charts were prepared from the saved quantitative results and linked inline in the project README; their values are labelled as submitted outputs, not fresh recalculations.
- The saved performance and inference values quoted in the README were checked against the CSV outputs.
- The notebook was **not rerun from a clean environment** as part of this publication. All code cells had execution counts and saved outputs in the submitted notebook, but this is not equivalent to a fresh independent rerun.
- The course dataset is not included in this public repository. A fresh run requires access to the authorised Bloomberg-derived files.
- Professor- or course-provided models are not claimed as original authorship; for this project, the portfolio simulation, detector, inference and experiment implementation are described as Ishita's work, while data collection is described as collaborative.

## Important data audit

`QAM_data_final/final_data_audit.json` reports:
- 4,425 sessions and 152 securities;
- 2,917 missing closes with TRI;
- 27 internal TRI gap sessions;
- 26 terminal-event records;
- zero verified incremental terminal returns.

The data README explicitly states that a fully verified terminal-return backtest is not ready. Locked-claim accounting is primary. Retrospective 100%, 50% and 0% recovery cases are sensitivities only and must not be presented as point-in-time executable returns.

## Scope of reproducibility

The original submitted notebook expects an authorised `QAM_data_final/` input folder relative to its working directory. The corresponding data folder is not redistributed here. The public GitHub repository omits Bloomberg-derived security-level files, the full notebook and the HTML export from the submission archive. No API key or internet connection is used by the notebook once the authorised data files and Python dependencies are available.

A published result is not proof of data correctness, live tradability, complete corporate-action accounting, or statistical significance. The primary statistical test does not reject equal P4 and P3 Sharpe at 5%; P4 is significantly below P2 in the submitted test.
