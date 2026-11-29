# Student Sleep, Screen Time and Academic Performance

Final project for **Data Analysis 1** (Lecturer: Dr. HAS Sothea).
Team: Chantrabot (data cleaning, report editor), Srey Leak (statistical analysis), Monika (modeling).

## Project question
Does screen time before sleep lower students' cgpa, and does the link work through sleep?
We also looked at which habits (sleep, screen use, study, background) are linked to cgpa, and how well they predict it.

## Dataset
[Student Sleep, Screen Time and Academic Performance](https://www.kaggle.com/datasets/aamir28/student-sleep-screen-time-and-academic-performance) (Kaggle, aamir28).
500 students and 25 columns; the target is `cgpa`.
After cleaning: 493 students and 27 columns (25 original + 2 engineered features).

## Repository contents
| Folder / file | What it is |
|---|---|
| `data/` | Raw CSV and the cleaned `clean_data.csv` |
| `notebooks/Final_Project.ipynb` | Cleaning, EDA and modeling (Parts A and C) |
| `notebooks/B_statistics.ipynb` | Correlations, group tests and regression (Part B) |
| `figures/` | Figures used in the report |


## How to run
1. Open `notebooks/Final_Project.ipynb` in Google Colab (or Jupyter).
2. Put the raw CSV where the notebook expects it (see `path` in the first cell), or change `path`.
3. Run **Runtime > Restart and run all**. The notebook cleans the data, saves `clean_data.csv`, makes the figures and runs the models.

## Method in short
- **Cleaning:** dropped 7 rows with missing cgpa, filled other missing values (median or most common value), merged 8 gender spellings into 4, fixed bedtimes after midnight, capped outliers (IQR rule), added 2 features.
- **EDA and tests:** Pearson and Spearman correlations, ANOVA / t-tests with Holm correction, regression with controls added step by step.
- **Modeling:** 80/20 split (394 train, 99 test), mean baseline, Linear, Ridge, Lasso, Random Forest and Gradient Boosting, 5-fold cross-validation and grid search.

## Main results
- Every model beat the baseline (test RMSE 0.2525 to 0.2564 vs 0.3282), but the five models performed almost the same.
- Lasso had the lowest cross-validated RMSE (0.2765); test RMSE 0.2536 and R² 0.371.
- Sleep quality and study hours were the most important predictors. Pre-sleep screen time added almost nothing once sleep quality was included.
- These are associations in observational, self-reported data, not proof of cause.

## Libraries
pandas, numpy, scipy, statsmodels, scikit-learn, matplotlib, seaborn.
