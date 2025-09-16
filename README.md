# 📊 Econometric & Machine Learning Analysis of Medical Insurance Premiums
### 📌 Project Overview

This project applies both Econometric modeling (OLS Regression) and Machine Learning algorithms to analyze and predict medical insurance premiums.
The goal is twofold:

Explainability & Causality (OLS Regression): Identify statistically significant demographic and lifestyle factors influencing premiums by verifying CLRM assumptions.

Prediction & Performance (ML Models): Compare predictive accuracy across Linear Regression, Decision Tree, and Random Forest models.

By combining both approaches, the project provides causal insights for stakeholders (e.g., insurers, policymakers) while also building a robust prediction system for premium estimation.

### ⚙️ Key Steps
##### 1. Data Preprocessing

Cleaned dataset of 1,338 individuals with 6 key features: age, sex, bmi, children, smoker, region.

Encoded categorical variables (sex, smoker, region) using dummy encoding.

Checked and treated outliers, skewness, and multicollinearity.

##### 2. Econometric Modeling (OLS Regression)

Applied Multiple Linear Regression (OLS).

Verified CLRM assumptions:

Linearity ✅

No multicollinearity ✅ (VIF check)

Homoscedasticity ❌ (remedied via log-transform)

Normality of residuals ❌ (partially improved with transformation)

No autocorrelation ✅ (Durbin-Watson ~2)

Identified age, BMI, children, smoker status, and region as significant predictors of premiums.

R² = 0.75, Adj R² = 0.749, showing good explanatory power.

##### 3. Machine Learning Models

Built and compared:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

Evaluated using MAE, RMSE, R²:

Random Forest achieved the best performance (R² ≈ 0.87).

Developed a prediction pipeline for user-level premium estimation.

### 📈 Results & Insights

OLS Model: Provided causal interpretation — e.g., smokers pay ~23,870 USD more, BMI has a positive effect, and regional differences exist.

ML Models: Showed predictive power trade-offs. Random Forest outperformed others in minimizing error and generalizing better.

Key Takeaway: OLS helps understand why premiums vary, while ML provides accurate predictions for business applications.

### 🛠️ Tech Stack

Languages: Python

Libraries: pandas, numpy, scikit-learn, statsmodels, matplotlib, seaborn

Techniques: Econometrics (OLS, CLRM), Machine Learning (Ensemble methods), Feature Engineering, Assumption Testing

### 🚀 Applications

Insurance Companies: Pricing policies with both statistical fairness and predictive accuracy.

Policy Makers: Identifying lifestyle risk factors driving healthcare costs.

Data Science Role: Showcases ability to bridge explainable econometrics with predictive ML modeling.
