# H1BCompass - measured values for the paper

## Data

- Fiscal years: 2020-2024
- Clean H-1B LCA filings: 51,175
- Raw employer name strings: 9,401
- Employers after name matching: 2,833
- Employers with more than one name spelling: 2,344
- Missing annual wage: 0.00%; missing wage level: 0.00%

Filings per year:

- FY2020: 6,960
- FY2021: 8,784
- FY2022: 10,183
- FY2023: 11,806
- FY2024: 13,442

Persistence (share filing in year t):

- 2021: filed last year 89.9%
- 2022: filed last year 90.6%, filed before but not last year 43.8%
- 2023: filed last year 91.5%, filed before but not last year 37.3%
- 2024: filed last year 91.1%, filed before but not last year 34.7%

## Setup

- Train target years: [2021, 2022, 2023] (6,159 employer-years)
- Test year: 2024 (2,648 employers); positive rate 83.5%
- Thresholds (tuned on last training year): Logistic Regression 0.37, Random Forest 0.44, XGBoost 0.40

## Test-year results

| Model | Precision | Recall | F1 | ROC-AUC | F1 95% CI | AUC 95% CI | McNemar p vs baseline |
|---|---|---|---|---|---|---|---|
| Naive baseline | 0.911 | 0.944 | 0.927 | 0.737 | [0.920, 0.935] | [0.714, 0.761] | - |
| Logistic Regression | 0.907 | 0.944 | 0.925 | 0.851 | [0.918, 0.933] | [0.832, 0.871] | 0.253 |
| Random Forest | 0.910 | 0.943 | 0.926 | 0.848 | [0.919, 0.934] | [0.829, 0.869] | 0.344 |
| XGBoost | 0.899 | 0.952 | 0.925 | 0.840 | [0.917, 0.932] | [0.820, 0.862] | 0.0534 |

Best model by F1: Random Forest

## Top 10 features (best model)

1. filings_lag1: 0.1805
2. total_past_filings: 0.1083
3. median_wage: 0.0929
4. years_since_last: 0.0908
5. consistency: 0.0618
6. trend_3y: 0.0538
7. growth_1y: 0.0538
8. mean_wage_level: 0.0510
9. filings_lag2: 0.0461
10. n_soc: 0.0408


## Research assistant (trust evaluation)

- Lookup questions, exact employer names: answer accuracy 100.0%, employer matched 100.0%, asked to clarify 0.0% (n=200)
- Lookup questions, names typed with typos / no 'Inc': answer accuracy 67.0%, employer matched 67.0%, asked to clarify 2.0% (n=200)
- Comparisons: both employers matched and leader correct 61.0% (n=100)
- Guardrails: declined 100% of 20 out-of-scope prompts; wrongly declined 0% of 20 in-scope prompts
- Numbers in answers found in the evidence: 100.0% (500 answers)
- RAG retrieval: Hit@1 75.7%, Hit@5 94.3%, MRR 0.841 (300 questions, 2,863 cards)

## Calibration (Random Forest, held-out FY2024)

- Brier score 0.097 (naive baseline 0.124; lower is better)
- Scored 20%-40%: predicted 36%, actually filed 35% (n=349)
- Scored 40%-60%: predicted 53%, actually filed 69% (n=36)
- Scored 60%-80%: predicted 77%, actually filed 77% (n=319)
- Scored 80%-100%: predicted 96%, actually filed 94% (n=1,944)

## User study

Not run yet: see docs/usability_study.md
