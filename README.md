# Wine Quality Regression

## Dataset
- Source: [UCI Machine Learning Repository – Wine Quality](https://archive.ics.uci.edu/ml/datasets/wine+quality)  
- Two subsets: **Red wine (1599 samples)** and **White wine (4898 samples)**.  
- Features: 11 physicochemical variables (e.g., acidity, alcohol, density).  
- Target: **quality** (score between 0–10, given by wine experts).  

---

## Models Compared
- **Ordinary Least Squares (OLS)**  
- **Ridge Regression**  
- **Lasso Regression**  
- **Elastic Net**  
- **Principal Component Regression (PCR)**  
- **Partial Least Squares (PLS)**  

---

### Red Wine
| Model       | RMSE   | R²    |
|-------------|--------|-------|
| **OLS**     | ~0.623 | 0.372 |
| **Ridge**   | ~0.625 | 0.369 |
| **Lasso**   | ~0.637 | 0.343 |
| **ElasticNet** | ~0.637 | 0.343 |
| **PCR**     | ~0.623 | 0.373 |
| **PLS**     | ~0.623 | 0.372 |

**Insight:**  
OLS, PCR, and PLS performed similarly and gave the best results. Ridge was slightly worse, and Lasso/ElasticNet performed the worst by shrinking useful coefficients.  

---

### White Wine
| Model       | RMSE   | R²    |
|-------------|--------|-------|
| **OLS**     | ~0.404 | 0.892 |
| **Ridge**   | ~0.409 | 0.892 |
| **Lasso**   | ~0.404 | 0.892 |
| **ElasticNet** | ~0.404 | 0.892 |
| **PCR**     | ~0.404 | 0.892 |
| **PLS**     | ~0.404 | 0.892 |

**Insight:**  
All models achieved very high accuracy. The dataset is highly linear, so OLS already performs optimally. Regularization and dimensionality reduction did not improve results.  

---

## Key Takeaways
- **Red wine:** more noisy → linear models have limited explanatory power (R² ~ 0.37).  
- **White wine:** larger dataset with stronger linear relationships → R² ~ 0.89.  
- **Regularization (Ridge/Lasso/ElasticNet)** didn’t improve much; sometimes even hurt performance.  
- **Conclusion:** For these datasets, plain OLS is already strong enough, especially for white wine.  

---

## Next Steps
- Try non-linear models (Random Forest, Gradient Boosting) for potential improvements.  
- Feature engineering (interaction terms, polynomial features) may help red wine predictions.  
