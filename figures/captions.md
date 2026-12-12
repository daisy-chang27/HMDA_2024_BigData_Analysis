# Figure Captions and Units (`F1`–`F13`)

**F1_rq1_denial_by_dti_purpose.png** — Decision-conditional denial rate (`action_taken=3` over `{1,2,3}`) across analytical DTI bands and loan purposes (`Unknown` DTI excluded from panel, audited separately).

**F2_rq2_interest_rate_by_loan_type.png** — Contract interest rate (%) distributions across originated loan programs (`Box = IQR`, `whiskers = p10–p90`, `white line = median`; valid rates in `(0, 20]`).

**F3_rq2_rate_spread_by_purpose.png** — Mean APR minus APOR rate spread (percentage points) by loan purpose and program among originated mortgages (`[-10, 15]` pp).

**F4_rq3_state_denial_rates.png** — Twelve highest (coral) and twelve lowest (navy) denial rates across the 50 U.S. states and the District of Columbia.

**F5_rq3_state_mean_loan_amounts.png** — Mean originated loan amount (thousand USD, `action_taken=1`) across highest and lowest U.S. states and DC.

**F6_rq4_denial_reasons_by_income_quartile.png** — Multi-citation denial reason shares (% of denied applications) across national positive-income quartiles (`Q1: <=$51k` to `Q4: >$131k`).

**F7_benchmark_scalability_speedup.png** — Median runtime (5 repeats) and relative speed-up (`T_Pandas / T_PySpark`) on `25%`, `50%`, and `100%` of the `8,661,779`-row Sample A workload.

**F8_predictive_model_evaluation.png** — Independent 150,000-row Test-set ROC curves, Precision–Recall curves, and decile calibration plot (`70/15/15` split; threshold locked on Validation).

**F9_predictive_feature_drivers.png** — Left: Test ROC-AUC permutation importance for denial classification. Right: Out-of-sample pricing regression residuals (`Test R2 = 0.554`).

**F10_missingness_by_action.png** — Structural missingness / `NA` / `Exempt` rate (%) across underwriting action codes `1`–`8`.

**F11_loan_amount_income_distribution.png** — Log10-scale distributions of requested loan amount and reported positive income in Sample A with median and P90 reference lines.

**F12_state_high_dti_vs_denial.png** — Cross-state relationship between share of decided applications with `DTI >= 50%` and state denial rate across 50 states + DC (`Spearman r = 0.583`).

**F13_benchmark_variability.png** — Benchmark runtime median and min–max range across 5 repeats at `2.17M`, `4.33M`, and `8.66M` rows for Pandas vs PySpark (`local[4]`).
