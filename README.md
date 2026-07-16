# Marketing Mix Modeling Project

This project explores several regression-based approaches for marketing mix modeling (MMM) using historical spend and revenue data. The core analysis lives in a Jupyter notebook that compares multiple models, evaluates their performance, and saves the selected model for reuse.

## Project Contents

- `mix-model1.ipynb` - end-to-end exploratory analysis, feature selection, model training, evaluation, and interpretation
- `clean_MMM_data.csv` - cleaned modeling dataset used by the notebook
- `final_MMM.sav` - serialized final model exported from the notebook with `joblib`

## Problem Framing

The notebook models `revenue` as a function of media spend and lagged business features. It evaluates:

- Linear regression
- Simplified linear regression
- Linear regression with lag variables
- Polynomial regression
- Lasso regression
- Ridge regression
- Elastic net
- Stochastic gradient descent regression

Based on the notebook outputs, the selected final model is a lasso regression model saved as `final_MMM.sav`.

## Dataset

The dataset contains 104 rows and 13 columns.

### Available Columns

- `tv.spend`
- `search.spend`
- `revenue`
- `tv.spend_lag1y`
- `search.spend_lag1y`
- `revenue_lag1y`
- `revenue_lag1w`
- `revenue_lag3m`
- `tv.spend_p3m`
- `search.spend_p3m`
- `tv.spend_p1y`
- `search.spend_p1y`

## Notebook Summary

The notebook:

1. Loads and inspects the cleaned MMM dataset
2. Builds baseline and candidate regression models
3. Compares models using RMSE, MAPE, and R-squared
4. Identifies lasso regression as the preferred model among the final candidates
5. Exports the trained model with `joblib.dump(...)`

### Reported Final Lasso Metrics

- Test RMSE: `7,071,077.74`
- Test MAPE: `0.0542`
- Test MAE: `5,131,635.58`
- Test R^2: `0.9520`

## Requirements

The notebook imports the following Python libraries:

- `pandas`
- `numpy`
- `seaborn`
- `matplotlib`
- `scikit-learn`
- `statsmodels`
- `joblib`
- `jupyter`

You can install them with:

```bash
pip install pandas numpy seaborn matplotlib scikit-learn statsmodels joblib jupyter
```

## How to Run

1. Create and activate a Python environment.
2. Install the dependencies listed above.
3. Launch Jupyter:

```bash
jupyter notebook
```

4. Open `mix-model1.ipynb` and run the notebook cells in order.

## Using the Saved Model

You can load the exported model with:

```python
import joblib

model = joblib.load("final_MMM.sav")
```

Make sure the prediction input uses the same feature structure the notebook used when training the final lasso model.

## Notes

- This repository is notebook-first and does not currently include a standalone training script.
- The saved model is useful for inference, but the notebook should be treated as the source of truth for preprocessing, feature selection, and evaluation logic.

