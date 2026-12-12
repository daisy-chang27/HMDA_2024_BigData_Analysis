# Key Verified Numbers (HMDA 2024 Pipeline v3.0.2)

* Raw file: 2024_public_lar_one_year_csv.csv (4.637 GB), 12,259,199 rows x 99 columns.
* SHA-256: `223da0f8d882436e95e03b3af3e41efa9cc1538683d4a912ab0b667d2ffa10aa`

## Samples
* Sample A (decided): 8,661,779 applications | Headline denial rate: 24.28%.

## RQ1 Denial Rates by Analytical DTI Band & Purpose
* Cash-out Refinance: <36%=23.85%, 36-43%=19.84%, 44-49%=22.93%, >=50%=64.31%.
* Home Improvement: <36%=25.49%, 36-43%=21.89%, 44-49%=26.38%, >=50%=78.37%.
* Home Purchase: <36%=10.68%, 36-43%=7.90%, 44-49%=8.37%, >=50%=43.59%.
* Refinancing: <36%=15.56%, 36-43%=14.77%, 44-49%=18.90%, >=50%=71.87%.

## RQ2 Loan Pricing
* Originated 4x4 sample: 5,595,108 | Rate coverage: 95.4% | Spread coverage: 87.6%.

## RQ3 Geography (50 States + DC)
* Denial range: ND (14.29%) to LA (30.23%).
* Mean originated amount range: IA $187,022 to DC $707,447.
* Cross-state Spearman r: 0.583 (n=51, p=7.24e-06).

## Correctness (C0-C5b, C6, Workload B/C)
* C0a independent cleaning (first 1M raw): 9 keys (9 checks), max diff 0.000e+00, PASS.
* C0b independent cleaning (1M random): 9 keys (9 checks), max diff 0.000e+00, PASS.
* C1 record counts: 4 keys (4 checks), max diff 0.000e+00, PASS.
* C2 RQ1 denial: 16 keys (48 checks), max diff 0.000e+00, PASS.
* C3 RQ3 state + diagnostics: 55 keys (440 checks), max diff 0.000e+00, PASS.
* C3b RQ3 standardization: 51 keys (153 checks), max diff 3.553e-15, PASS.
* C3c LEI parity: 4910 keys (14730 checks), max diff 0.000e+00, PASS.
* C4 RQ2 pricing: 16 keys (144 checks), max diff 1.074e-11, PASS.
* C4b RQ2 controlled: 4 keys (32 checks), max diff 4.003e-12, PASS.
* C5 RQ4 reasons: 36 keys (36 checks), max diff 0.000e+00, PASS.
* C5b RQ4 cutoffs: 3 keys (3 checks), max diff 0.000e+00, PASS.
* Benchmark B: Percentile + Join: 324 groups (1296 checks), max diff 0.000e+00, PASS.
* Benchmark C: End-to-End Read + Agg: 324 groups (648 checks), max diff 0.000e+00, PASS.
* Benchmark C vs A (100% Sanity): 324 groups (648 checks), max diff 0.000e+00, PASS.

## Benchmark (Warm-Up Excluded)
* WL-A 25% (2,165,445): Pandas 0.1355s | Spark local[4] 0.6100s | Spark local[*] 0.4517s
* WL-A 50% (4,330,890): Pandas 0.2983s | Spark local[4] 0.6709s | Spark local[*] 0.5055s
* WL-A 100% (8,661,779): Pandas 0.5286s | Spark local[4] 0.9451s | Spark local[*] 0.7323s
* B: Heavy Percentile + Join (8.66M cached): Pandas 0.9901s | Spark local[*] 3.5203s
* B-approx: Spark percentile_approx(10000) + Join (8.66M cached): Pandas 0.9901s | Spark local[*] 6.2725s
* C: End-to-End Parquet Read + Agg (8.66M): Pandas 0.7136s | Spark local[*] 0.7734s
* C': Raw 4.6GB CSV Clean + Parquet Write (12.26M): Pandas 193.2107s | Spark local[*] 142.9013s
