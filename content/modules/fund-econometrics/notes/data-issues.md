---
topic: fund-econometrics.data-issues
updated: 2026-12-08
---
## 5-minute review

- Rescaling the outcome by a positive factor also rescales fitted values and coefficient estimates.
- When a simple predictor is rescaled, its coefficient changes in the opposite proportion.
- A log transformation changes how you interpret a coefficient and requires positive values for the variable being logged.
- With a quadratic, the slope depends on where you evaluate it.
- An interaction allows a slope to vary with another predictor.
- Centring a predictor can make the reference value more meaningful.
- Compare predictions and turning points with the range of observations.

## Notes

### Check the units and transformations

If a slope is 2.4 hours per visit, writing the outcome in minutes gives a slope of 144 minutes per visit and multiplies the standard error by 60. The t-statistic for a zero slope and the $R^2$ are unchanged. If a predictor with its own single term is converted from euros to hundreds of euros, its coefficient instead reports the change per €100.

With a log outcome and a predictor in levels, the exact percentage change in the exponentiated fitted outcome for a one-unit increase in the predictor is $100(e^{\hat\beta}-1)$. For a coefficient of 0.06, that is about 6.18%. Multiplying the coefficient by 100 gives a useful approximation when the log difference is small.

### Check a fictional relationship for curvature

A clinic fits expected weekly screening appointments as $9 + 4x - 0.25x^2$, where $x$ is the number of outreach hours. The slope at $x$ hours is $4 - 0.5x$. At two hours, the local slope is three appointments per outreach hour. The fitted change from two to three hours is $18.75 - 16 = 2.75$ appointments because the slope changes over that interval. The slope reaches zero at eight hours. If the records cover only zero to six hours, the fitted maximum is outside the data range.

### Ask where an interaction is evaluated

Suppose another model has terms $0.5x - 0.02x(v-20)$, alongside a term for $v-20$. Here $v$ is a measure of appointment capacity, centred at 20. The slope for outreach is 0.5 when capacity is 20 and $0.5 - 0.02(30-20) = 0.3$ when capacity is 30. Include the two main terms with their product so the model can estimate each variable's own association at the reference value.
