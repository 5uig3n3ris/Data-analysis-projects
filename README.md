[![GitHub issues](https://img.shields.io/github/issues/5uig3n3ris/Data-analysis-projects)](https://github.com/5uig3n3ris/Data-analysis-projects/issues) [![GitHub stars](https://img.shields.io/github/stars/5uig3n3ris/Data-analysis-projects?style=social)](https://github.com/5uig3n3ris/Data-analysis-projects/stargazers) [![GitHub forks](https://img.shields.io/github/forks/5uig3n3ris/Data-analysis-projects?style=social)](https://github.com/5uig3n3ris/Data-analysis-projects/network/members)

# Data Analysis Projects

End-to-end analyses in Python, from data audit to model evaluation and limitations.

## Projects

| Project | Question | Headline result |live link |
|---|---|---|---|
| [Liquidity stress](liquidity_stress/) | Will a mobile money customer face liquidity stress in the next 30 days? | ROC AUC 0.91 on a holdout set | [link](https://www.kaggle.com/code/significant00level/liquidity-stress-analysis)
| [Climate sensitive_mortality](Climate_sensitive_mortality) | Was a death classed as climate-sensitive? | ROC AUC about 0.83 on unseen villages | [link](https://www.kaggle.com/code/significant00level/climate-mortality)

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
