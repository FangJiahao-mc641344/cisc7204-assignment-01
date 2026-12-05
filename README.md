# CISC7204 Assignment 01 — Python, data wrangling, EDA and regression

**Fang Jiahao · MC641344 · CISC7204 Data Science and Data Visualization**

Six modules of lab work plus a final project, all executed end to end in Jupyter. The notebooks keep
their outputs, so the figures, tables and printed scores can be read without running anything.

## What each module covers

| Module | Topic | Notebooks |
|---|---|---|
| 01 | Python and pandas basics, reading a CSV, first inspections | Lab01, Lab02, UsedCars |
| 02 | Data wrangling: missing values, imputation, data types, standardisation, binning, encoding | Lab01, Lab02 |
| 03 | Exploratory analysis: correlations, scatter and box plots, pivot tables, group-by | Lab01, Lab02 |
| 04 | Regression: simple, multiple and polynomial models, residuals, pipelines | Lab01, Lab02 |
| 05 | Model evaluation: train/test split, cross-validation, Ridge, GridSearchCV | Lab01, Lab02 |
| 06 | Final project: house-price analysis and prediction (practice + final) | PracticeProj, FinalProj |

## Final project

The final project works on `data/housing.csv`: missing-value handling for bedrooms and bathrooms,
outlier checks on waterfront properties, the relationship between `sqft_above` and price, a
single-feature price model, and a Ridge regression comparison. The practice project applies the same
workflow to an insurance charges dataset (smoker / BMI / charges).

## Repository layout

```text
notebooks/  13 executed notebooks (module 01-06)
data/       21 CSV files used by the labs and the final project
proposal/   preliminary project proposal (docx, pdf) and the population dataset (xlsx)
```

## How to run

```bash
pip install jupyter pandas numpy matplotlib seaborn scikit-learn statsmodels
jupyter lab
```

Open any notebook in `notebooks/`; data paths are relative to the notebook folder, so run from
`notebooks/` or adjust the read path at the top.

## Notes

- Lab screenshots submitted for grading are not duplicated here; every result they show also appears
  as executed output inside the notebooks.
- The datasets are course-provided samples (`laptops.csv`, `usedcars.csv`, `auto.csv`, `housing.csv`).
