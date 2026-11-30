# Financial Return Direction Prediction

A quantitative research project for the [QRT ENS Data Challenge](https://challengedata.ens.fr/participants/challenges/167/), investigating next-day return direction predictability across 278 anonymized financial allocations.

## Results

| Model | CV Accuracy | Public Leaderboard |
|---|---:|---:|
| Benchmark LightGBM Regression | 52.1759% | 50.7900% |
| Benchmark LightGBM Classifier | 52.2829% | — |
| Benchmark LightGBM + Empirical Bayes | 52.5030% | — |
| Final LightGBM + Empirical Bayes | **52.5201%** | **50.9821%** |

The final model improves upon the official public benchmark by approximately 0.19 percentage points without leaderboard-driven tuning.

## Methodology

- **Empirical Bayes:** Beta-Binomial hierarchical modeling of allocation-specific directional probabilities, with prior parameters estimated through marginal maximum likelihood.
- **Leakage-aware validation:** Timestamp-grouped cross-validation and nested cross-fitting of allocation-level target encodings.
- **Feature engineering:** Risk-normalized returns, cross-sectional relative performance, turnover decomposition, and return–volume interactions.
- **Model selection:** Controlled feature ablation, comparison of linear and tree-based models, and hyperparameter sensitivity analysis.

## Key Findings

- Empirical Bayes encoding improves both logistic regression and LightGBM.
- A parsimonious engineered feature representation achieves comparable validation accuracy with 48% fewer predictors than the benchmark with EB.
- Increasing tree depth and boosting iterations does not improve directional accuracy within the tested configurations.

## Reproducibility

1. Download the datasets from the official challenge website.
2. Place the datasets in the `data/` directory.
3. Install dependencies using `pip install -r requirements.txt`.
4. Run `notebooks/allocation_prediction.ipynb`.

The notebook contains the mathematical derivations, feature definitions, experimental results, and final prediction pipeline.

## Limitations

Both the benchmark and final model experience substantial validation-to-test performance deterioration. Anonymized timestamps prevent chronological validation, and repeated model selection may introduce selection optimism. Statistical significance of the reported improvements has not been established.
