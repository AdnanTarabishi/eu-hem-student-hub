---
topic: fund-econometrics.joint-tests
updated: 2026-12-08
---
## 5-minute review

- Write the null restrictions before selecting a formula.
- The overall regression F-test with an intercept tests all slope coefficients jointly against zero.
- A partial F-test compares a model that imposes $q$ restrictions with the unrestricted model.
- Fit both models on the same observations.
- Count the unrestricted model's slopes separately from its intercept.
- Compare the reported p-value with the chosen significance level.
- For a robust or clustered fit, use the test with the matching covariance estimator.

## Notes

### Read an overall F-test

In a fictional ordinary least squares analysis of clinic waits, the unrestricted model uses 39 observations, three slopes and an intercept. The explained sum of squares is 400 and the residual sum of squares is 280. The classical overall test sets all three slopes to zero, leaving only the intercept under the null. The residual degrees of freedom are $39 - 3 - 1 = 35$.

$$
F = \frac{400/3}{280/35} \approx 16.67.
$$

Compare this statistic with the upper tail of the $F(3,35)$ distribution. With an intercept, the same classical calculation can use the unadjusted $R^2$ as $F = (R^2/k)/((1-R^2)/(n-k-1))$, where $k$ is the number of slopes and $n$ is the number of observations.

### Test a narrower question

Suppose you want to test the two outreach slopes jointly while leaving staffing in the model. Remove the two outreach terms to form the restricted model and refit the same 39 rows. Its residual sum of squares is 344. With $q=2$ restrictions, the classical partial statistic is

$$
F = \frac{(344-280)/2}{280/35} = 4.
$$

Use the upper tail of $F(2,35)$, with the denominator degrees of freedom from the unrestricted fit. A rejection supports **at least one** of the restrictions failing. To find out which comparisons are supported, examine the individual estimates or test the specific contrast you care about.

### Match the inference method to the fit

The sums-of-squares formulas above are for classical ordinary least squares with constant error variance. Exact small-sample F inference uses the classical normal-error model. With different error variances or multiple observations per clinic, follow the assumptions of the fitted model and use the software's heteroskedasticity-robust or cluster-robust joint test as appropriate. That test uses the estimated covariance of the coefficients, so use the reported statistic and reference degrees of freedom.
