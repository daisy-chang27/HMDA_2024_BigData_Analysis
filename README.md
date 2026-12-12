# 2024 HMDA Mortgage Lending Big Data Analysis

End-to-end data engineering, dual-engine validation (Pandas vs. PySpark), performance benchmarking, descriptive/diagnostic analytics, and optional predictive modeling on the **2024 HMDA Public Loan/Application Register (LAR)** dataset (`12,259,199` HMDA records × `99` columns, `4.637 GB` raw CSV).

## Repository Structure

```text
HMDA_2024_BigData_Analysis/
├── HMDA_2024_BigData_Analysis.ipynb   # Single self-contained notebook (38 cells, all pipeline stages + 15 figures)
├── README.md                          # Project setup, data download, portability, and reproducibility guide
├── requirements.txt                   # Minimal package constraints (pyspark==3.5.3, >= for core scientific stack)
├── requirements-lock.txt              # Windows-specific tested environment snapshot (pip freeze)
├── report/
│   ├── Technical_Report_HMDA_2024.pdf # Two-column technical paper (5-page main body + References & Appendix A, Pipeline v3.0.2)
│   ├── Technical_Report_HMDA_2024.tex # Overleaf-ready two-column LaTeX source (Pipeline v3.0.2)
│   └── TECHNICAL_REPORT_HMDA_2024.md  # Synchronized Markdown summary
├── figures/                           # 15 high-resolution PNG figures (F1-F15) + captions.md
├── results/
│   ├── tables/                        # Verified CSV/JSON tables, OLS/Logit diagnostics, ML metrics, key_numbers.md
│   └── benchmark/                     # Timing, memory snapshots, environment metadata, C0-C6 + B/C parity
└── docs/                              # Data documentation (02_category_rationale.md [Vietnamese], cleaning_rules.csv, data_dictionary.csv, data_source_log.txt)
```

*(Design choice: All modular data-engineering, dual-engine RQ, benchmarking, and modeling functions are organized inside `HMDA_2024_BigData_Analysis.ipynb` so the entire pipeline can be inspected and executed from a single self-contained notebook. Note that `docs/02_category_rationale.md` is written in Vietnamese, whereas `report/Technical_Report_HMDA_2024.pdf` is in English.)*

## Data Acquisition & Cross-Machine Portability

The pipeline uses the official CFPB **2024 HMDA Public One-Year LAR** CSV (`2024_public_lar_one_year_csv.csv`, `4.637 GB`, SHA-256 `223da0f8d882436e95e03b3af3e41efa9cc1538683d4a912ab0b667d2ffa10aa`):

1. Download the 2024 One-Year National Loan-Level Dataset (CSV) from CFPB (`https://ffiec.cfpb.gov/data-publication/one-year-national-loan-level-dataset/2024`).
2. Place `2024_public_lar_one_year_csv.csv` in `data/raw/` inside the repository folder, `../data/raw/`, `~/hmda_2024_work/raw/`, or `~/Downloads/`.
3. Alternatively, set environment variables before launching Jupyter:
   * **Windows CMD:** `set HMDA_RAW_CSV=D:\path\to\2024_public_lar_one_year_csv.csv`
   * **Windows PowerShell:** `$env:HMDA_RAW_CSV="D:\path\to\2024_public_lar_one_year_csv.csv"`
   * **Linux / macOS:** `export HMDA_RAW_CSV=/path/to/2024_public_lar_one_year_csv.csv`
   *(Optionally set `HMDA_PROJECT_DIR` in the same way if launching from an unrelated directory.)*

## Environment Setup & Verified Platform

* **Verified Platform:** **Windows 11 (AMD64, 16-core Intel, 16.8 GB RAM)** with **Python 3.14.6**, **JDK 17**, and Hadoop `winutils.exe`.
* **Dependencies:**
  * Cross-platform install (Python `3.11/3.12` + JDK `17` — *untested in CI*; verified on Windows 11 + Python `3.14.6` + PySpark `3.5.3`): `pip install -r requirements.txt`
  * Windows-specific tested environment snapshot (`154` packages): `pip install -r requirements-lock.txt`
  * *Compatibility note:* PySpark 3.5.3 officially targets Python `3.8–3.12`; it was also verified to run cleanly on Python `3.14.6` in our Windows environment. Cell 2 checks `HAS_PYSPARK` up front and provides setup guidance if `pyspark` is missing in the active kernel.
* **Java & Hadoop (`winutils.exe`):** PySpark requires JDK 11/17 (`JAVA_HOME`) and, on Windows, `HADOOP_HOME/bin/winutils.exe`. `configure_runtime()` in Cell 2 auto-detects standard install paths.
* **Cloud-Sync Protection:** When the project resides on a cloud-synced drive (e.g., Google Drive), intermediate Parquet and Spark shuffle files are routed automatically to local storage (`~/hmda_2024_work/`), while all final outputs (`results/`, `figures/`, `report/`) are saved inside the repository folder.

## Reproducibility: Fresh-Run Mode vs. Cached-Result Mode

* **Fresh-Run Mode (`FORCE_FRESH_RUN = True`, or no `cache_manifest.json`):**
  ```bash
  jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=3600 HMDA_2024_BigData_Analysis.ipynb
  ```
  * Performs full 99-column schema and duplicate audit, detailed missingness/domain audit for 13 core fields, outlier quantiles, edge-case unit test, `C0` 1M-row independent cleaning, 12.26M Parquet build, RQ1–RQ4, `C1–C5b` + `C3c` + `C4b` parity, multi-workload benchmarking + `C6`/`B`/`C` parity, 1M-row seeded random sample ML + OLS/Logit, and 15 figures (~43 minutes end-to-end on the verified Windows 11 workstation).
* **Cached-Result Mode (`FORCE_FRESH_RUN = False`, default when `cache_manifest.json` matches):**
  * Reuses the verified Snappy Parquet and raw-CSV audit artifacts (~10–12 minutes to re-execute all RQ, diagnostic, benchmark, ML, and figure cells). On another machine without the 4.637 GB raw CSV, both prepared Parquet and audit artifacts are required, and `CACHE_MODE` explicitly reports `cached-result mode (raw CSV absent)`.

## Key Verified Findings (Pipeline v3.0.2)

* **Sample A (`action_taken` ∈ {1, 2, 3}):** `8,661,779` decided applications | Headline denial rate: `24.28%` (`24.26%` if 99-column exact duplicates are dropped; `21.60%` in strict consumer `==2, 1–4 units` scope).
* **RQ1 (DTI & Purpose):** Home Purchase denial is non-monotonic across DTI bands (`10.68%` at `<36%`, dipping to `7.90%` at `36–43%`, then surging to `43.59%` at `>=50%`), and reaches `84.77%` in Conventional First-Lien Home Purchase at `>=50%`. `DTI Unknown (NA/Exempt)` (`942,079` rows) has a `26.73%` denial rate vs `23.99%` for `DTI Known`.
* **Diagnostic Logit (`N = 400,000`, `2,611` LEI clusters):** `DTI >= 50%` adjusted `OR = 7.871` (LEI-clustered 95% CI `[6.572, 9.426]`), `Pseudo-R² = 0.2095` (second 400k subsample `seed=123`: `OR = 7.910`, `Pseudo-R² = 0.2117`).
* **RQ2 & RQ3:** Controlled principal-residence (`occupancy_type == 1`), strict-consumer (`== 2`), First-Lien Home Purchase (`>=300` months) mean rates: VA `6.153%`, FHA `6.272%`, Conventional `6.739%` (narrowing the Conventional–FHA gap by `~0.07 pp` vs uncontrolled). Across 50 states + DC, denial spans `14.29%` (ND) to `30.23%` (LA), state median originated amounts span `$135,000` (IA) to `$455,000` (DC), and direct standardization over valid-DTI + 4 principal purposes achieves `100.0000%` weight coverage (`HI`: `29.72% → 21.57%`, `FL`: `29.02% → 23.76%`, `LA`: `30.23% → 30.85%`).
* **Dual-Engine Correctness & Benchmark:** All 11 audit groups (`C0a` first 1M raw, `C0b` ~1,005,106 seeded random raw, `C1–C5b` analytical equivalence on shared Parquet — `15,557` checks total), `14`-row (`13×39` surviving) edge-case unit test (`atol=1e-9`), `C6` (`local[4]` & `local[*]`), and Workload B/C outer-key parity **PASS** (metric-specific tolerances: `0` counts, `1e-4` C0 means, `1e-6` rates/percentages, `$1` C3 state loan amounts, `1e-5` C4 `rate_std`, `1e-8` weight coverage; max observed diff in `C0a–C5b` is `1.074e-11`). On 8.66M Sample A rows: WL-A Pandas `1.250s` vs Spark `local[*]` `1.978s` vs `local[4]` `2.379s`; WL-B (exact `percentile` + join) Pandas `2.496s` vs Spark `9.555s` (`percentile_approx(10000)` measured `16.553s`); WL-C (Parquet read + agg) Pandas `1.813s` vs Spark `1.862s`; **WL-C′ (raw 4.637 GB CSV cleaning + Parquet write, 12.26M rows)**: chunked Pandas (`chunksize=500,000`) `525.3s` vs PySpark `local[*]` `383.2s` (`1.37x` faster).
* **Predictive Models (1M seeded sample):** Gradient Boosting Classifier test `ROC-AUC = 0.8617`, `AP = 0.7496`, `F1 = 0.6648` (cohort-matched 4-config leakage ablation removing `dti_Unknown`, `CLTV`, and `property_value` retains `ROC-AUC = 0.8456`, `-0.0180` vs Known-DTI baseline `0.8636`); Regressor (`interest_rate` in `(0.5, 15]`, 80/20 split) `R² = 0.5528`, `RMSE = 1.0389 pp`.

For complete tables and benchmark timings, see [`results/tables/key_numbers.md`](results/tables/key_numbers.md) and [`report/Technical_Report_HMDA_2024.pdf`](report/Technical_Report_HMDA_2024.pdf).
