# Model Card: Real Estate Price Predictor

## 1. Model Details
Developer: Muhammad Ahsan (Arrowstack ML Intern)
Model Type: XGBoost Regressor (Gradient Boosted Decision Trees)
Date: 26 November 2026

## 2. Intended Use
Primary Use: Assisting real estate analysts in estimating the fair market value of residential homes.
Out-of-Scope: This model was trained on 1990 California Census data. It should not be used to price modern homes or homes outside of California without retraining.

## 3. Limitations & Biases
Luxury Bias: The model has a higher error rate for luxury homes because the dataset contains fewer examples of extreme high-value properties.
Capped Values:The dataset caps the target variable at `5.00001`. The model cannot accurately predict homes valued above $500,001.