# Hourly Bike Rental Demand Prediction

This project uses machine learning to predict hourly bike rentals in Washington, D.C.

##Project overview

the notebook will expore rental patterns and check data quality. The use of chorological 80/20 80/20 train-test split, one-hot encodes categorical features, and compares a mean baseline, linear regression, and random forest regression. Three-fold time-series cross-validation is used on the training data. Final test performance is measured with MAE, RMSE, and R².

## Dataset

The project uses `hour.csv` from the [UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset). Covers 2011 to 2012 dataset. The dataset is licensed under CC BY 4.0.

The `casual` and `registered` columns are excluded because their values sum to the target, `cnt`.

## Files

- `Artificial_Intelligence_and_Machine_Learning_code.ipynb` — analysis and modelling notebook
- `hour.csv` — hourly bike rental dataset

## Tools

Python, pandas, NumPy, Matplotlib and scikit-learn.

## How to run

1. Open the notebook in Google Colab.
2. Upload `hour.csv` to the Colab session.
3. Run all notebook cells from top to bottom.
