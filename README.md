# Insurance Premium Prediction

Predicts annual insurance premiums from member information using linear regression (Python, pandas,
scikit-learn). The dataset has 2,500 members.

## Results 

| Metric | Value |
|---|---|
| R² | 0.90 |
| Average error (MAE) | $1,866 (about 6.5% of the average premium) |
| RMSE | $2,359 |
| Error vs always guessing the average | 68.6% lower |

## Key findings (holding other factors the same)

- Smoking adds about **$14,000** per year to the premium.
- Each chronic condition adds about **$1,940**; each BMI point about **$352**; each year of age about **$258**.
- Regular exercise lowers the premium by about **$1,903** compared with no exercise.
- Income has almost no effect; region and sex have small effects.

## Method

1. Explored the data (summary statistics, plots, correlations).
2. Fixed clearly wrong values: BMI above 60 set to missing (5 rows), premiums above $60,000 dropped
   (4 rows), incomes above $200,000 set to missing (5 rows). Nothing was capped.
3. Split 80/20 (1,996 train / 500 test), then filled missing values using training data only
   (median for numbers, most common value for text).
4. Hypothesis tests (t-tests and ANOVA), then encoding text to numbers.
5. Linear regression, checked assumptions (residual plots, Q-Q plot), and evaluated on the test set.

## Repository structure

```
data/        insurance_premium.csv
notebooks/   Insurance_premium.ipynb, Insurance_premium_advanced.ipynb
images/      plots used in this README
```

## Version 2 (advanced)

`Insurance_premium_advanced.ipynb` adds an "unknown" category for missing smoker status, cross-validation,
regularization (no gain over plain regression), robust standard errors, sensitivity checks and a bootstrap
interval for the test score (R² 0.89, 95% interval 0.86-0.91). Scores differ slightly between versions because
the cleaning and splits differ; the difference is not an improvement.

## Limitations

- Ages 18-64 only; one random train/test split.
- About 2% of smoker values were filled with "no", so some smokers are mislabeled. Nine of the ten biggest
  prediction errors in training came from these rows.

## Data
Course project dataset provided by CodingWise Academy (simulated data, so the findings are not real-world
estimates). The notebook downloads it from a Google Drive link.
If the download fails, place `insurance_premium.csv` in the notebook's working folder and read it with
`pd.read_csv("insurance_premium.csv")`.
