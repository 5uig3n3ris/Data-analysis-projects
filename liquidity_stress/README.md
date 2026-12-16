# Mobile Money Liquidity Stress Prediction

Estimates the probability that a customer experiences liquidity stress in the next 30 days, using profile data and six months of mobile money behaviour.

## Data

- 40,000 training rows and 30,000 test rows; 15% of training rows are stressed.
- No missing values or negative amounts.
- There is no customer ID. Rows with identical profile fields are treated as one customer (10,000 in training).

## Method

- About 14% of customers held out and used once, after all choices were made.
- 5-fold customer-grouped cross-validation on the rest.
- Summary, trend and cash-flow features (182 to 390 features).
- Baseline, linear, probabilistic, tree, ensemble and neural models compared; tuned gradient boosting selected on log loss.

## Holdout results

| Metric | Model | Base-rate baseline |
|---|---|---|
| Log loss | 0.247 | 0.423 |
| ROC AUC | 0.911 | 0.500 |
| PR AUC | 0.696 | 0.150 |

At a threshold of 0.34, precision is 62% and recall 64%.

## Key findings

- Falling balances are the clearest warning sign.
- Feature engineering did most of the work: cross-validated PR AUC rose from 0.64 to 0.71 before tuning.
- The riskiest 10% contain 49% of stress cases; the riskiest 20% contain 74%.

## Limitations

- Customer identity is inferred from profile fields.
- Every test profile also appears in training, so the holdout (unseen customers) measures a slightly different setting.
- Feature effects describe the model, not causes.

## Run

Place `Train.csv` and `Test.csv` beside `liquidity_stress_analysis.ipynb` and run all cells. Predictions are saved to `liquidity_test_predictions.csv`.
