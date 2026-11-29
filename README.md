# Applied Machine Learning — ITMO University, Fall 2026

## About the Course

Coursework from ITMO University's Faculty of Technological Management and Innovations (FTMI). The course covered:

- ML task types and evaluation metrics for classification and regression
- Linear and logistic regression, k-nearest neighbors, and decision trees
- Cross-validation, feature engineering, and hyperparameter tuning with scikit-learn and Optuna
- Model averaging, bagging, random forests, gradient boosting, model interpretation, and class imbalance
- Unsupervised learning and clustering

The Apple Health project below uses binary classification, time-ordered validation, scikit-learn grid search, and model interpretation. The [instructor's course repository](https://github.com/pacifikus/ftmi_ml_course) provides the full syllabus and assignment briefs.

## About the Project

Two coursework notebooks investigate whether personal Apple Health step history can predict if a low-activity period will continue. The work moves from task framing and exploratory analysis to chronological evaluation, model comparison, and interpretation.

## Business Problem and Machine Learning Task

A reminder could help someone decide when to take a movement break during sedentary work. At the start of an eligible weekday hour (11:00 through 18:00), the model predicts whether that hour will record fewer than 100 steps, given that the previous hour also recorded fewer than 100. The input features are the hour, weekday, and step totals from the preceding two hours.

The coursework uses binary classification and positive-class F1 as the primary metric. Precision and recall help distinguish false alerts from missed low-activity periods. The 100-step threshold is a working definition of low **recorded** activity. The usefulness of real reminders was outside the experiment.

## Dataset

An iPhone Apple Health step export was aggregated into **33,096 hourly observations** from one person across 2023–2026. The modeling cohort contains **3,244 eligible hours**. The first and last years are partial. Zero recorded steps can reflect low activity or a period when the phone was not carried. Both notebooks use the same [dataset and data dictionary](data/README.md).

## Practical Assignments

| Assignment | Topic | Description |
| --- | --- | --- |
| [HW 1](hw_1/README.md) | Problem framing and EDA | Define the target and error trade-offs, check data quality, visualize time patterns, and compare six step thresholds with validation on 2025. |
| [HW 2](hw_2/README.md) | Model evaluation and interpretation | Compare a constant baseline, logistic regression, a decision tree, and a tuned random forest on a held-out 2026 period. Interpret model behavior with feature importance, permutation importance, and SHAP. |

## Models and Evaluation

HW 1 checks data quality and evaluates six eligibility and outcome thresholds on 2025 data after training on 2023–2024. HW 2 trains on 2023–2025 and evaluates on 2026. The random forest grid search compares 18 parameter combinations across three chronological folds within training. HW 1 also inspects 2026 descriptively. See the [precision and recall breakdown and evaluation limits](hw_2/README.md).

## Key Results

- On the held-out period, F1 was **0.565** for the constant positive rule, **0.532** for the decision tree, **0.460** for logistic regression, and **0.367** for the tuned random forest.
- The constant rule found every positive case (recall **1.000**) at precision **0.394**. The tree raised precision to **0.448** while recall fell to **0.656**. For the forest, recall fell to **0.337**, and the precision gain over the constant rule was only **0.009**. That trade-off explains the F1 ranking on this test.
- The forest's mean cross-validation F1 was **0.679**. The positive-class share dropped from **56.3%** in training to **39.4%** in the held-out period. Changes in daily routines, phone coverage, or the relationship between the four features and the outcome could explain the weaker performance. The experiment did not isolate these causes.

![Held-out F1 on 2026 data. Constant baseline 0.565, decision tree 0.532, logistic regression 0.460, tuned random forest 0.367.](assets/model-f1.svg)

![Positive-class share. Training 56.3%, held-out period 39.4%.](assets/class-balance.svg)

## Technologies & Tools

- **Python and Jupyter Notebook** for documenting and running the analysis
- **pandas and Plotly** for tabular analysis and interactive visualization
- **scikit-learn** for preprocessing, chronological evaluation, and model comparison
- **SHAP** for local explanations of random forest predictions

The [environment requirements](requirements.txt) pin the package versions.

## Repository Structure

| Path | Contents |
| --- | --- |
| [`hw_1/`](hw_1/README.md) | Problem framing, EDA, and threshold sensitivity |
| [`hw_2/`](hw_2/README.md) | Model training, comparison, and interpretation |
| [`data/`](data) | Shared hourly dataset and data dictionary |
| [`assets/`](assets) | Held-out performance and class balance charts |

## Getting Started

Use Python 3.12. From the repository root:

```bash
git clone https://github.com/sinitsyn12/ITMO_ML_Course.git
cd ITMO_ML_Course
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

On Windows PowerShell, create the environment with `py -3.12 -m venv .venv` and activate it with `.venv\Scripts\Activate.ps1`.

The hourly CSV is included at `data/apple_health_hourly_research.csv`. Open [HW 1](hw_1/hw_1.ipynb) or [HW 2](hw_2/hw_2.ipynb) and choose **Restart Kernel and Run All Cells**. The notebooks are in Russian and use paths relative to the repository root or each assignment folder. Saved notebook outputs are cleared so the code stays easy to review. The aggregate charts above are available directly on GitHub.
