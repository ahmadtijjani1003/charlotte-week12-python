# Week 12 Class 2 EDA — lab_02

## Questions

- **Univariate 1:** What is the distribution of `bmi`?
- **Univariate 2:** How variable is `target`?
- **Bivariate 1:** How is `bmi` associated with `target`?
- **Bivariate 2:** How is `bp` associated with `target`?

## Dataset

Source: scikit-learn diabetes teaching dataset, supplied for this exercise as `diabetes_PUBLIC_unmodified.csv`. It contains 442 observations and 11 columns. The 10 predictor columns are standardised; `target` remains on its original scale. The original CSV is included in this folder and has not been modified.

This is an educational exploratory analysis, not a medical analysis. Do not use it for clinical interpretation, health advice or causal claims.

## Findings with evidence

1. BMI has a moderate positive association with target: Pearson correlation is about **0.586** and Spearman correlation is about **0.561**.
2. BP has a positive but weaker association with target: Pearson correlation is about **0.441** and Spearman correlation is about **0.416**.
3. Target values show substantial spread: median **140.5**, first quartile **87.0**, third quartile **211.5**, and standard deviation about **77.1**.

## Limitations

1. Predictor values are standardised and are not raw BMI or blood-pressure units.
2. This is a limited observational teaching dataset (442 records); selected correlations do not establish causation or guarantee generalisability.

## How to run

1. Keep this folder together.
2. Install dependencies: `python -m pip install pandas numpy matplotlib jupyter`.
3. Open `student_eda_STARTER.ipynb` in VS Code or Jupyter.
4. Select the project Python kernel.
5. Run **Restart & Run All** and confirm that all code cells and plots execute.

## Pull request

Create/push your required feature branch (`feature/week12-class02-distributions`) and open a pull request to `main`. Paste the PR URL here when available:

`https://github.com/ahmadtijjani1003/charlotte-week12-python/pull/2`
