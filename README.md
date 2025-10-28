## Project Overview
This project focuses on **predicting taxi fares** using trip-level and contextual data from the [Taxi Price Prediction dataset](https://www.kaggle.com/datasets/denkuznetz/taxi-price-prediction).  
The aim is to identify the key drivers of price variation and benchmark multiple regression models.

## Dataset
- Source: Kaggle  
- Records trip-level data including distance, duration, weather, and traffic conditions.  
- Target variable: `Trip Price`

## Methods
- **Data cleaning:** median/mode imputation, handling missing target rows.  
- **Encoding:**  
  - One-hot encoding for Linear Regression.  
  - Numeric (ordinal) encoding for Decision Tree and Random Forest models.  
- **Feature checks:** correlation heatmap + VIF < 10 to confirm no multicollinearity.  
- **Modeling:** Linear Regression (log-target), Decision Tree, Random Forest.  
- **Cross-validation:** 5-fold CV for performance stability.  
- **Hyperparameter tuning:** GridSearchCV optimizing `n_estimators` and `min_samples_leaf`.

## Results
| Model | RMSE (Test) | R² (Test) |
|--------|--------------|-----------|
| Linear Regression | 61.54 | −0.62 |
| Decision Tree | 36.57 | 0.43 |
| Random Forest (initial) | 39.32 | 0.34 |
| **Random Forest (tuned)** | **11.76** | **≈ 0.95** |
