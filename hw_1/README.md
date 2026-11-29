# HW 1 — Problem Framing and Exploratory Data Analysis

[Open the notebook in Russian](hw_1.ipynb) · [Dataset setup](../data/README.md)

The notebook translates a potential movement reminder into a binary classification task, explains the choice of F1 through the costs of missed events and false alerts, and checks the quality and temporal structure of an hourly Apple Health dataset.

- Checks missing values, repeated timestamps, and negative step totals. Explores daily and hourly activity, class balance, and associations with the two-hour step history.
- Tests six step thresholds (25, 50, 75, 100, 150, and 200) using a fixed decision tree trained on 2023–2024 and evaluated on 2025. Each threshold changes both sample eligibility and the class definition.
- Keeps 100 steps as the working definition. At that threshold the tree scored **0.605 F1** on 2025, compared with **0.632** for the constant positive rule.

The notebook includes the revised time-series plots, label distributions, and threshold sensitivity analysis from the course submission. See the [assignment brief](https://github.com/pacifikus/ftmi_ml_course/blob/master/HW/hw_1.md).
