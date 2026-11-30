# Quantitative Research Projects

This repository contains quantitative finance research projects focused on empirical modeling, financial data analysis, and out-of-sample evaluation. My goal is to apply statistical and mathematical methods to financial questions while emphasizing careful feature construction, validation, and interpretation.

### SPY Options Return Prediction

Do options-market signals contain information about next-day SPY returns?

**Methods:** Options feature engineering, OLS, expanding-window validation  
**Signals:** ATM IV, change in IV, put/call volume ratio, volatility skew

[View project](./SPY_Options_Return_Prediction/)

### QRT Allocation Return Direction Prediction

Investigates next-day return direction predictability across 278 financial allocations using hierarchical empirical Bayes modeling, leakage-aware target encoding, cross-sectional feature engineering, and gradient-boosted decision trees.

**Methods** Feature engineering, Logistic Regression, LightGBM

Cross-validation accuracy: 52.52%

Public leaderboard accuracy: 50.98%

Official benchmark accuracy: 50.79%

[View project](./QRT-Allocation-Prediction/)
