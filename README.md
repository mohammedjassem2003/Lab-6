# ARTI308 – Lab 6: Linear Regression

## Datasets

### 1. USA Housing Dataset
**Source:** Provided (CSV format) | **Rows:** 5,000 | **Columns:** 7  
**Task:** Predict house `Price` from area-level features  
**Problem Type:** Supervised Learning – Regression

### 2. Ecommerce Customers Dataset (Task)
**Source:** Provided | **Rows:** 500 | **Columns:** 8  
**Task:** Predict `Yearly Amount Spent` from customer behaviour  
**Problem Type:** Supervised Learning – Regression

---

## Model: Linear Regression

Both datasets were modelled using `sklearn.linear_model.LinearRegression`.

---

## Results Summary

| Dataset | MAE | RMSE | R² | Assessment |
|---------|-----|------|----|------------|
| **USA Housing** | $82,288 | $102,279 | 0.9177 | Excellent |
| **Ecommerce** | $7.23 | $8.93 | **0.9890** | Outstanding |

---

## Key Findings

### USA Housing
- `Avg. Area Income` has the strongest correlation with house price
- Model explains **91.77%** of price variance with just 5 features
- Residuals are normally distributed → linear regression assumptions satisfied

### Ecommerce Customers
- `Length of Membership` → strongest predictor (coefficient: +$61.28/year)
- `Time on App` → strong positive effect (+$38.59)
- `Time on Website` → almost zero effect (+$0.19) 
- **Business recommendation:** Invest in mobile app & customer retention; reconsider website

---

## Repository Contents

| File | Description |
|---|---|
| `README.md` | This summary |
| `USA_Housing.csv` | Housing dataset |
| `Ecommerce_Customers` | Ecommerce dataset |
| `ARTI308_Lab6_Solved.ipynb` | Complete solved notebook |
