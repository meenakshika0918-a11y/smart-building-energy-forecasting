Smart Building Energy Forecasting

A machine learning project focused on forecasting short-term building energy consumption using historical energy data, environmental variables, and time-based features.

Objectives

Explore and preprocess building energy consumption data.

Develop regression models for energy forecasting.

Engineer cyclical timestamp features.

Compare model performance using MAE, RMSE, and R².

Analyse prediction errors under normal and high-demand conditions.

Technologies Used

Python

Pandas

NumPy

Matplotlib

Scikit-learn

Jupyter Notebook

Models and Experiments

Linear Regression

Ridge Regression

Lasso Regression

Persistence Baseline

Polynomial Feature Expansion

Cyclical Timestamp Feature Engineering

Missing Value and Outlier Analysis

Data Leakage Analysis

Demand-Based Error Analysis

Key Findings

Cyclical Ridge Regression achieved the best overall test performance among the evaluated models, with:

MAE: 40.5453 Wh

RMSE: 79.2645 Wh

R²: 0.2419

Further improvements are needed to reduce prediction errors during peak energy demand.

Future Improvements

Improve peak-demand prediction.

Explore additional predictive features.

Evaluate advanced regression and ensemble models.

Perform time-based cross-validation.
