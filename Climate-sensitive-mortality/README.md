# Climate-Sensitive Mortality Prediction (Uganda)

Predicts whether a death is classed as climate-sensitive, using demographics, place, date and weather.

## Data

- 3,146 labelled records (2007 to 2022) and 1,030 unlabelled test records.
- 65.1% of labelled records are climate-sensitive.
- 10 of 11 test villages do not appear in training.

## Method

- Village-grouped 5-fold cross-validation, with nested cross-validation for tuning.
- Nine models compared against a no-skill baseline.
- Final model: gradient boosting on age, gender and year.

## Results (unseen villages)

| Metric | Value |
|---|---|
| ROC AUC | about 0.83 (95% CI 0.815 to 0.836) |
| Accuracy | 74.8% (majority guess: 65.1%) |
| Precision / recall | 79.0% / 83.3% |

## Key findings

- Age is by far the strongest signal.
- The climate-sensitive share has fallen over the years.
- Same-day weather adds no measurable predictive value.

## Limitations

- Every record is a death, so this **cannot show whether climate affects how many people die**.
- Trained to 2017, ROC AUC drops to about 0.61 on 2018 to 2022.
- Ranking within most age groups is weak. Not suitable for individual diagnosis.
- Lagged climate features were not tested.

## Run

Place `Train.csv` and `Test.csv` beside `climate_mortality_analysis.ipynb` and run all cells.
