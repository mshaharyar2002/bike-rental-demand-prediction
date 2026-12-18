# Hourly Bike Rental Demand Prediction

This project uses machine learning to predict hourly bike rentals in Washington, D.C.

## Project overview

The notebook explores rental patterns and checks data quality. The notebook uses a chorological 80/20 train-test split, one-hot encodes categorical features, and compares a mean baseline, linear regression, and random forest regression. Three-fold time-series cross-validation is used on the training data. Final test performance is measured with MAE, RMSE, and R².

## Dataset

The project uses `hour.csv` from the [UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset). The dataset covers 2011–2012. The dataset is licensed under CC BY 4.0.

The `casual` and `registered` columns are excluded because their values sum to the target, `cnt`.

## Files

- `Artificial_Intelligence_and_Machine_Learning_code.ipynb`  — analysis and modelling notebook
- `hour.csv` — hourly bike rental dataset

## Tools

Python, pandas, NumPy, Matplotlib and scikit-learn.

## How to run

1. Open the notebook in Google Colab.
2. Upload `hour.csv` to the Colab session.
3. Run all notebook cells from top to bottom.

## Troubleshooting: hour.csv not found:

if the notebook says: filenotfounderror then:
1. click folder icon on the left and upload the hour.csv.
2. check if the file is uploaded with the exact name: hour.csv
3. in the notebook read it using python: bike_data = pd.read_csv("/content/hour/csv") o
