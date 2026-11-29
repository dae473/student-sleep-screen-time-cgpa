# Student Sleep, Screen Time and Academic Performance

Final project for **Data Analysis 1** (Lecturer: Dr. HAS Sothea).

## Project overview
University students often use phones and laptops right before bed, and many also say they sleep badly or feel tired in class. This project asks whether those habits show up in students' grades.

**Main question:** Is more screen time before sleep linked to a lower cgpa once study habits, sleep duration and sleep quality are taken into account?

**Supporting questions**
1. Do students who report better sleep quality and longer sleep duration achieve higher cgpa?
2. Is a late bedtime, or a specific chronotype (Early Bird, Intermediate, Night Owl), linked to a lower cgpa?
3. Does the amount of screen time across the whole day affect academic performance as much as the hour before bed?

**What we did**
1. **Cleaned the data** (missing values, gender labels, bedtimes after midnight, outliers, two new features).
2. **Explored it** with plots, correlations and statistical tests, grouped into sleep, screen and habit, and study and background variables.
3. **Built prediction models** (a baseline plus five regression models) and compared them on a held-out test set.

**Main takeaway:** when students use screens matters more than how much, but the link fades once sleep quality is accounted for. A simple model predicts about as well as a complex one, and sleep quality and study hours carry most of the signal. These are associations in self-reported, observational data, not proof of cause.

## Dataset
[Student Sleep, Screen Time and Academic Performance](https://www.kaggle.com/datasets/aamir28/student-sleep-screen-time-and-academic-performance) (Kaggle, aamir28).
500 students and 25 columns; the target is `cgpa`.
After cleaning: 493 students and 27 columns (25 original + 2 engineered features).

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
