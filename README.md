# 🏠 House Price Prediction using Linear Regression, Lasso, Ridge & ElasticNet
## 📌 Overview
This project predicts house sale prices using **Linear Regression** and its regularized variants (**Lasso**, **Ridge**, **ElasticNet**).
The project covers the complete machine learning workflow, including data cleaning, outlier handling, feature engineering, correlation analysis, and model evaluation, comparing how each regression technique performs on the same dataset.
---
## 🎯 Objective
The goal is to build a regression model that predicts the sale price of a house based on its physical characteristics and location.

Target Variable:
- **price** → Sale price of the house (continuous value)
---
## 📊 Dataset
Dataset: King County House Sales (kc_house_data.csv)
The dataset contains house sale records with features such as:
- Bedrooms, Bathrooms, Floors
- Sqft Living, Sqft Lot, Sqft Above, Sqft Basement
- Waterfront, View, Condition, Grade
- Year Built, Year Renovated, Zipcode
- Latitude, Longitude

New features were engineered from the raw data (Year Sold, House Age) before modeling, and outliers were removed from key numerical columns to improve model stability.
---
## 🛠 Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
---
## 📈 Machine Learning Workflow
- Data Cleaning
- Feature Engineering (date → year sold, house age)
- Outlier Detection & Removal
- One-Hot Encoding (zipcode)
- Correlation Analysis
- Train/Test Split
- Feature Scaling (StandardScaler)
- Model Training:
  - Linear Regression
  - Lasso Regression (LassoCV)
  - Ridge Regression (RidgeCV)
  - ElasticNet Regression (ElasticNetCV)
- Hyperparameter Tuning (alpha, l1_ratio via cross-validation)
- Model Evaluation
---
## 📏 Evaluation Metrics
Each model was evaluated using:
- R² Score (Goodness of Fit)
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Residuals Analysis
---
## 📂 Repository Structure
```
.
├── House_Price_Prediction_Lineare_Regression.ipynb
├── House_Price_Prediction_Lasso.ipynb
├── House_Price_Prediction_Ridge.ipynb
├── House_Price_Prediction_ElasticNet.ipynb
├── kc_house_data.csv
└── README.md
```
---
## 📚 Skills Demonstrated
- Data Preprocessing
- Feature Engineering
- Outlier Detection
- Exploratory Data Analysis
- Regression Analysis
- Regularization (L1, L2, Elastic Net)
- Hyperparameter Tuning
- Model Evaluation
- Python Programming
- Machine Learning with Scikit-learn
---
## 📬 Author
**Mohamed Adam Mekhelfi**
Business Analytics Student
GitHub: https://github.com/adammek13
LinkedIn: Adam Mekhelfi
