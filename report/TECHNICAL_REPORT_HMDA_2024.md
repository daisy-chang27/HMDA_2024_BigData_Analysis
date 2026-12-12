# Technical Report: 2024 HMDA Mortgage Lending Big Data Analysis (Pipeline v3.0.2)

* **Dataset:** `2024_public_lar_one_year_csv.csv` (`12,259,199` HMDA records × `99` columns, `4.637 GB`, SHA-256 `223da0f8d882436e95e03b3af3e41efa9cc1538683d4a912ab0b667d2ffa10aa`).
* **Sample A (`action_taken` ∈ {1, 2, 3}):** `8,661,779` applications | Headline denial rate: **24.28%** (`2,103,462` denied, `6,197,085` originated).
* **RQ1 (DTI & Purpose):** Home Purchase denial rates: `<36% = 10.68%`, `36-43% = 7.90%`, `44-49% = 8.37%`, `>=50% = 43.59%`.
* **RQ2 (First-Lien Home Purchase, Term ≥ 300 Months):** Conventional `6.739%`, FHA `6.272%`, VA `6.153%`, USDA/RHS `6.355%`.
* **RQ3 (50 States + DC & LEI):** Raw denial rates range from `ND` (`14.29%`) to `LA` (`30.23%`); Spearman `r = 0.583`; minimum direct-standardization weight coverage `100.0000%`. Across `934` LEIs (`>=1,000` apps), unweighted median is `15.2%` vs weighted `25.31%`.
* **Dual Implementation (`C0a` first 1M, `C0b` random 1M, `C1`–`C5b`, `C6` both configs, Workload B/C):** All audits **PASS** (`0` edge-case mismatches across `14` input rows / `13 × 39` cells; `max_abs_diff` approximately `1.074e-11`).
* **Benchmark (8.66M rows, warm-up excluded):** Workload A: Pandas `0.529s` vs. PySpark `local[4]` (64p) `0.945s` vs. PySpark `local[*]` (16p) `0.732s`. Workload B: Pandas `0.990s` vs. PySpark `3.520s`. Workload C: Pandas `0.714s` vs. PySpark `0.773s`.
* **Predictive Models (1M seeded random sample, 70/15/15):** Gradient Boosting Classifier ROC-AUC `0.8617`, Average Precision `0.7489`, Brier `0.1102`, F1 `0.6652`; Gradient Boosting Regressor `R² = 0.5585`, `RMSE = 1.0333 pp`.
