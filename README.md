# Data Analysis Projects

End-to-end analyses in Python, from data audit to model evaluation and limitations.

## Projects

| Project | Question | Headline result |
|---|---|---|
| [Liquidity stress](https://www.kaggle.com/code/significant00level/liquidity-stress-analysis) | Will a mobile money customer face liquidity stress in the next 30 days? | ROC AUC 0.91 on a holdout set |
| [Climate-sensitive mortality](https://www.kaggle.com/code/significant00level/climate-mortality) | Was a death classed as climate-sensitive? | ROC AUC about 0.83 on unseen villages |

## Approach

- Audit the data before modelling.
- Design validation to match how the model would be used, and guard against leakage.
- Compare against a no-skill baseline.
- Report limitations along with scores.

## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib, SciPy, Jupyter

## Running a project

```bash
pip install numpy pandas matplotlib scipy scikit-learn jupyter
jupyter notebook
```
