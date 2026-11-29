# HW 2 — Chronological Evaluation and Model Interpretation

[Open the notebook in Russian](hw_2.ipynb) · [Dataset setup](../data/README.md)

The notebook trains on 2,558 eligible hours in 2023–2025 and evaluates on 686 eligible hours in 2026. It fits scaling inside the logistic regression pipeline and uses a fixed random seed for the stochastic steps. A chronological grid search compares 18 random forest configurations over three folds.

| Model | Precision | Recall | F1 |
| --- | ---: | ---: | ---: |
| Constant positive baseline | 0.394 | 1.000 | **0.565** |
| Logistic regression | 0.362 | 0.630 | 0.460 |
| Decision tree | 0.448 | 0.656 | 0.532 |
| Tuned random forest | 0.403 | 0.337 | 0.367 |

The forest's mean cross-validation F1 was 0.679. Its built-in importance ranked the two-hour lag highest, while shuffling that feature had little effect on held-out F1. The notebook uses SHAP to compare one correctly identified positive case and one missed positive case. See the [assignment brief](https://github.com/pacifikus/ftmi_ml_course/blob/master/HW/hw_2.md).

## Evaluation Limits

- The data come from one person, and eligibility uses recorded steps and the calendar as proxies. The experiment measures model performance on this dataset and period.
- Each cross-validation fold is chronological by row. Neighboring training and validation hours can share the same date and overlapping lag history. Calendar-blocked folds would test performance on more separated periods.
- HW 1 uses 2026 for descriptive exploration. HW 2 excludes it from fitting and grid search, then uses it for final evaluation and interpretation. A subsequent period would be needed for a fresh evaluation after any further tuning.
- Hourly totals were reconstructed from an export. An online use case would need to verify which step measurements are actually available at prediction time.
