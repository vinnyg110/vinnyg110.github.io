# What Predicts Diabetes Progression? Linear, Ridge and Lasso Regression

Which baseline measurements predict how far diabetes progresses in a year, and can we trust the coefficients?

![Coefficients of the three models, in progression points per one standard deviation of each feature.](../assets/img/diabetes.png)

## Question
One year after a baseline check-up, how far has a patient’s diabetes progressed, and which baseline measurements predict it? Several blood measurements are strongly correlated, so I also asked whether ordinary least squares gives trustworthy coefficients, or whether Ridge and Lasso do better.

## Data
- Source: Efron, Hastie, Johnstone & Tibshirani (2004), “Least Angle Regression”, Annals of Statistics; data page ncsu.edu. Also distributed with scikit-learn.
- One row is one patient.
- Size: 442 rows and 11 variables: age, sex, body mass index, blood pressure, six blood measurements (total, LDL and HDL cholesterol, cholesterol/HDL ratio, log triglycerides, glucose) and the target, a disease progression score one year later. No missing values.

## Method
- Ordinary least squares with standard errors and t-tests computed by hand, variance inflation factors to measure multicollinearity, and residual plots to check the fit.
- Ridge and Lasso regression with the penalty λ chosen by 10-fold cross-validation, because they are designed for correlated features.
- 80/20 train/test split; features standardized on the training set only; 300 bootstrap refits to measure how stable each coefficient is.

## Main result
All three models predict equally well on new patients (test R² ≈ 0.45, error ≈ 54 points on a scale with standard deviation 77). BMI, blood pressure and log triglycerides are the strongest predictors. The cholesterol measures have variance inflation factors up to 55, so OLS gives them large coefficients of opposite sign. Ridge and Lasso shrink these coefficients, cut their bootstrap spread by about a quarter, and Lasso drops HDL completely.

## What I learned
Regularization is not only about accuracy: here all three models predict the same, and the value of Ridge and Lasso is in more stable, more interpretable coefficients. A high VIF is a warning to read individual coefficients carefully even when the predictions look fine.

## Files
| File | Contents |
|---|---|
| `diabetes_progression.ipynb` | the full analysis; runs from top to bottom |
| `diabetes.csv` | the data |

Run it: `pip install -r ../requirements.txt`, then open the notebook and choose *Run All*.

*Independent project, building on the Ridge regression practice in SDS 307 Modern Regression Analysis. Individual work.*
