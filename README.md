# 🚗 Car Price Prediction

A Streamlit app for exploring a used-car dataset (EDA) and training regression models to predict car prices.

## What it does

- Loads `cars24_20221210.csv` (or any uploaded CSV/Excel file) — real-world used-car listings scraped from Cars24 with fields like make, model, year, fuel type, kilometers driven, transmission, and price.
- Runs quick **EDA**: preview, summary stats, missing values, histograms, correlation heatmap, and pairplots.
- Lets you pick a **target column** and **features**, auto one-hot encodes categorical columns, and optionally scales features.
- Trains a regression model of your choice — **Linear Regression, Ridge, Lasso, Random Forest, Gradient Boosting**, or **XGBoost** (if installed) — with adjustable hyperparameters and train/test split.
- Shows **RMSE, MAE, R²**, feature importances/coefficients, an Actual vs Predicted plot, and a sample prediction table.

## Files

| File | Description |
|---|---|
| `car.py` | Streamlit app (EDA + model training playground) |
| `cars24_20221210.csv` | Used-car dataset from Cars24 |

## Setup

```bash
pip install streamlit pandas numpy matplotlib seaborn scikit-learn xgboost
```

## Run

```bash
streamlit run car.py
```

Then open the local URL Streamlit gives you, upload `cars24_20221210.csv` (or check "Use sample dataset"), pick a target column (e.g. `price`), choose a model, and click **Train model**.
