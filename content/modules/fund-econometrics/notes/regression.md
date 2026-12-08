---
topic: fund-econometrics.regression
updated: 2026-12-08
---
## 5-minute review

- Identify the outcome, predictor and unit represented by each row.
- A slope describes a change in the fitted outcome for one unit of the predictor.
- The intercept is the fitted outcome when the predictor is zero.
- A residual is the observed value minus the fitted value for that observation.
- Ordinary least squares chooses the intercept and slope that minimise the sum of squared residuals.
- In a regression with an intercept, $R^2$ describes the share of the sample outcome variation explained by the fitted values.
- A causal question asks how an outcome would change if the predictor changed under a credible comparison.

## Notes

### Identify the comparison first

Write down what one row in the data represents. A snapshot of clinics is a cross section. Weekly totals for one clinic form a time series. Samples of different clinics taken in different years form pooled cross sections. Records following the same clinics across years form panel data. This distinction helps you see what comparisons the data support.

In a simple regression, the fitted line is $\hat y_i = \hat\beta_0 + \hat\beta_1 x_i$. The outcome unit determines what the predicted values and residuals measure. The slope has units of outcome per unit of the predictor. Check whether zero is a meaningful predictor value before interpreting the intercept.

### Work through a fictional clinic example

A clinic records one row per weekday. The outcome is average waiting time in minutes and the predictor is the number of urgent arrivals in the first hour. Its fitted line is $\widehat{\text{waiting time}} = 24 + 3 \times \text{arrivals}$.

On a day with four urgent arrivals, the line predicts $24 + 3 \times 4 = 36$ minutes. The observed mean wait is 40 minutes, so the residual is $40 - 36 = 4$ minutes. Across days, one additional urgent arrival is associated with a three-minute higher fitted wait. If $R^2=0.25$, the fitted line explains 25% of the variation in average waiting times across the observed days.

To assess causality, ask whether days with more arrivals also tend to have different staffing or different patient needs. Any comparison intended to isolate the effect of arrivals would need to account for those differences.
