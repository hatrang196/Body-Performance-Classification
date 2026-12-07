# Body Performance Data Analysis

Statistical analysis and classification modeling of the `bodyPerformance.csv` dataset (13,393 workout participants from South Korea) to examine how physical performance indicators relate to fitness performance class (`A` = best to `D` = lowest) and identify the most informative metrics[cite: 2, 4, 21].

## Overview

The project is organized into five analytical stages:

* **M1 — Data Cleaning & Feature Engineering:** Removed 13 duplicate or physiologically implausible rows (0.10%), retained valid edge cases (e.g., negative sit-and-reach values or zero counts), and engineered continuous `BMI` from `height_cm` and `weight_kg`[cite: 2, 6, 7].
* **M2 — Exploratory Data Analysis:** Summarized distributions, group comparisons across fitness classes (`A`–`D`) and sex (`F`/`M`), Spearman correlations, and variance inflation factors (VIF)[cite: 2, 5, 11].
* **M3 — Factor & Association Analysis:** Tested class differences with Kruskal–Wallis and Holm-adjusted pairwise Wilcoxon tests, examined $\chi^2$ associations with sex and WHO BMI categories, and fit an ordinal logistic regression model (`polr`) with standardized predictors[cite: 2, 5, 12, 13].
* **M4 — Predictive Modeling:** Evaluated multinomial logistic regression, ordinal logistic regression, and Random Forest (500 trees, `mtry = 6` selected via 5-fold cross-validation) on a stratified 80/20 train/test split using Accuracy, Cohen's $\kappa$, quadratic weighted $\kappa$, and Macro-F1[cite: 2, 5, 15, 16].
* **M5 — Variable & Feature-Group Importance:** Assessed predictor contributions via permutation importance and Gini decrease, and compared Random Forest performance across feature subsets[cite: 2, 5, 18, 19].

## Key Findings

* **Top Differentiators:** Forward flexibility (`sit_bend`) and sit-up count (`sit_ups`) are the strongest discriminators across classes (`A` vs. `D` means: `21.3` vs. `7.6` cm and `47.8` vs. `29.9` reps; adjusted ORs per 1 SD: `4.98` and `7.02`), whereas blood pressure (`systolic`, `diastolic`) contributes little to class separation[cite: 2, 8, 13, 14, 20].
* **Age & Sex Adjustment:** Age and sex shift direction after covariate adjustment (e.g., `genderM` OR $\approx 0.07$ and `age` OR $\approx 3.96$ per 1 SD), suggesting performance grades reflect relative achievement within age/sex peers rather than raw scores alone[cite: 2, 13, 14].
* **Model Performance:** Random Forest achieves **73.4%** test accuracy (95% CI: `71.7%–75.1%`, weighted $\kappa = 0.815$, Macro-F1 $= 0.733$), outperforming multinomial logistic regression (**61.0%**) by **12.4 percentage points** (McNemar $\chi^2 = 148.9, p < 0.0001$; 95% bootstrap CI: `[10.4, 14.3]`)[cite: 16, 17].
* **Feature Synergy:** Combining physical tests with body composition, age, sex, and blood pressure reaches **72.3%** test accuracy, exceeding physical tests alone (**57.1%**) or body composition/demographics/blood pressure alone (**40.7%**)[cite: 19, 20].

## Limitations

* Cross-sectional single-wave data without workout frequency, volume, nutrition, or sleep variables precludes causal claims about exercise effects[cite: 2, 5, 20].
* Grading rules (`A`–`D`) may be derived from the underlying physical tests and should be verified against original dataset documentation; generalization beyond Korean workout program participants requires caution[cite: 14, 20].
