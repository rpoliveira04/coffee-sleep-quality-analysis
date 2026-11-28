# Coffee Consumption & Sleep Quality

[Português (Brasil)](README-pt-br.md)

An end-to-end data science portfolio project exploring the relationship between coffee consumption and sleep quality through exploratory analysis, statistical visualization and supervised machine learning.

## Business context

In a simulated consulting engagement, Health&Life Analytics commissions a study to understand how coffee consumption relates to customers' sleep quality. The company wants to determine whether coffee is a major factor or whether other characteristics provide more relevant information.

**Business question:** How relevant is coffee consumption to sleep quality when stress, sleep duration and other customer characteristics are considered?

## Dataset

This project uses the **[Global Coffee Health Dataset](https://www.kaggle.com/datasets/uom190346a/global-coffee-health-dataset)**, publicly available on Kaggle and published by `uom190346a`. The dataset consists of synthetic records designed to reflect real-world patterns of coffee consumption, sleep and health across 20 countries; it should not be interpreted as a survey of real participants.

The dataset contains **10,000 observations and 16 original variables**, including coffee intake, caffeine exposure, sleep duration, stress, demographic and health-related indicators, and lifestyle characteristics. The classification target, `Sleep_Quality`, has four classes: Excellent, Good, Fair and Poor.

File: `data/synthetic_coffee_health_10000(in).csv`.

**Source and download:** [Global Coffee Health Dataset — Kaggle](https://www.kaggle.com/datasets/uom190346a/global-coffee-health-dataset).

## Project methodology

| Stage                                                                           | Scope                                                                                                                                        |
|---------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| [01 — Exploratory Data Analysis](01_Exploratory_Data_Analysis.ipynb)            | Data quality, missing values, distributions, outliers, correlations and initial hypotheses.                                                  |
| [02 — Visualization and Business Insights](02_Visualization_and_Insights.ipynb) | Customer segmentation, coffee intake bands, caffeine quartiles, bootstrap confidence intervals and comparative analysis of sleep and stress. |
| [03 — Predictive Modeling](03_Predictive_Modeling.ipynb)                        | Feature engineering, preprocessing pipelines, model comparison, hyperparameter tuning, evaluation, sensitivity analysis and model export.    |

### Technical decisions and challenges

- Distinguish explicit `None` health labels from missing information during modeling.
- Remove identifiers and potentially redundant predictors; retain caffeine exposure as the coffee-related predictor and derive age-aware features.
- Use median imputation and one-hot encoding within training pipelines to avoid fitting preprocessing on validation or test data. No scaling is required for the selected tree-based algorithms.
- Use a stratified 80/20 split and five-fold stratified cross-validation with `GridSearchCV`. Optimize macro-F1 to give equal weight to the four sleep-quality classes.
- Evaluate model dependence on stress and sleep duration through a predictor-removal experiment and permutation importance. Retain the cross-validation winner rather than selecting by test scores.

## Key findings

| Finding                          | Result                                                                                                  |
|----------------------------------|---------------------------------------------------------------------------------------------------------|
| Coffee intake and sleep duration | Weak negative Pearson correlation (r ≈ −0.190).                                                         |
| Simple linear regression         | Coffee intake explains only 3.62% of sleep-duration variability.                                        |
| Caffeine quartile comparison     | The upper quartile averages approximately 36 minutes less sleep than the lower quartile.                |
| Stress and poor sleep quality    | Poor sleep occurs in 100% of high-stress records and 0% of low-stress records in this synthetic sample. |

## Machine learning results

| Model             | CV Macro-F1 | Test Accuracy | Test Macro-F1 |
|-------------------|------------:|--------------:|--------------:|
| **Decision Tree** |  **0.9920** |        98.75% |        0.9861 |
| Random Forest     |      0.9915 |        98.80% |        0.9866 |
| CatBoost          |      0.9909 |        99.05% |        0.9891 |

Decision Tree was selected by mean cross-validation macro-F1, outperforming the majority-class baseline (0.1802). Although CatBoost achieved higher test scores, the selection criterion was established using cross-validation rather than test performance.

Permutation importance and sensitivity analysis indicate that stress and sleep duration are the dominant predictors. Caffeine exposure provides limited incremental predictive information in the fitted model.

## Business conclusion and recommendations

**Coffee is associated with shorter sleep duration, but the available evidence does not identify it as the dominant predictor of sleep quality.** It may be related to sleep quality indirectly through sleep duration, but this pathway has not been established causally.

Health&Life Analytics should investigate coffee habits alongside stress and sleep duration, collect more detailed information about caffeine timing and validate these relationships using independent real-world data before considering operational applications.

## Limitations

- Synthetic data may contain artificial relationships or target-generation rules that explain the unusually high model scores.
- Stress and sleep duration may act as target proxies; their availability at the intended prediction time must be verified.
- The test partition informed earlier feature selection, limiting its independence. Reported test scores are exploratory.
- Correlations and predictive importance do not establish causation. The results are not clinical guidance or evidence of real-world business impact.

## Technologies and skills

Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Scikit-learn · CatBoost · Joblib

Data cleaning, exploratory analysis, statistical interpretation, feature engineering, multiclass classification, cross-validation, hyperparameter optimization, model interpretability, reproducibility and communication of business insights.

## Repository structure

``` text
.
├── data/
│   └── synthetic_coffee_health_10000(in).csv
├── artifacts/                          
├── 01_Exploratory_Data_Analysis.ipynb
├── 02_Visualization_and_Insights.ipynb
├── 03_Predictive_Modeling.ipynb
├── requirements.txt
├── .gitignore
├── README.md
└── README-pt-br.md
```

The modeling notebook generates the following files in `artifacts/`: `coffee_health_processed.csv`, `sleep_quality_model.joblib`, `sleep_quality_label_encoder.joblib`, `model_metadata.json` and `grid_search_results.csv`.

## Reproducing the project

Download or clone this repository and open its root directory in VS Code. Ensure the dataset is in the path indicated above. With Python installed, run the following commands in PowerShell:

``` powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

On macOS/Linux, activate the environment with `source .venv/bin/activate` instead. If PowerShell blocks activation, use the Command Prompt with `.venv\Scripts\activate.bat`.

Select `.venv` as the Jupyter kernel and run the notebooks from the repository root in numerical order. Each notebook loads the source dataset independently. The final notebook exports the fitted preprocessing and classification pipeline and associated metadata. For inference, apply the same `engineer_features` function to raw inputs before selecting the input columns and invoking the pipeline.

## About this project

Developed as a data science portfolio case study. The company and consulting engagement are illustrative; the analysis and reported metrics come from the supplied synthetic dataset.
