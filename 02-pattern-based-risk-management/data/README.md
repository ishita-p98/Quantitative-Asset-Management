# Research data access

The final data freeze contains daily price and total-return histories, annual S&P 100 membership snapshots, risk-free rates, factor returns and corporate-action audit fields. The submitted sample covers 152 securities and 4,425 sessions from June 2008 to December 2025.

**Bloomberg-derived security-level files are not redistributed in this public repository.** Historical data collection was conducted collaboratively. A local rerun requires authorised inputs in `data/QAM_data_final/`.

The audit records 2,917 observations with missing closes but an available TRI, 27 internal TRI gaps, 26 terminal-event records and zero verified incremental terminal returns. Locked claims are therefore the primary accounting policy; retrospective recovery scenarios are sensitivities, not point-in-time liquidation outcomes.
