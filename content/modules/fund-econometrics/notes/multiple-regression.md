---
topic: fund-econometrics.multiple-regression
updated: 2026-12-08
---
## 5-minute review

- Read a slope as a comparison holding the other variables in the model fixed.
- State the size of the difference and the units of both variables.
- To reason about omitted variable bias, check how the omitted factor relates to both the predictor and the outcome.
- Opposing sources of bias require information about their sizes to determine the net direction.
- Choose controls with the causal question and timing in mind.
- Classical regression inference needs assumptions about the errors as well as a correctly specified comparison.
- Statistical precision and the practical importance of an estimate answer different questions.

## Notes

### Read a coefficient in context

A pharmacy model includes pharmacists on duty and prescriptions arriving. Its staffing coefficient compares shifts with the same prescription volume. For a causal interpretation, investigate how staffing was assigned and whether other factors, such as staff experience, affect waiting time.

### Predict the direction of omitted variable bias

Compare two regressions with intercepts on the same sample. The longer fit includes $X$ and $Z$, and the shorter fit uses only $X$. The shorter slope minus the longer slope equals $\hat{\beta}_Z \hat{\delta}$, where $\hat{\beta}_Z$ is the longer fit's slope on $Z$ and $\hat{\delta}$ is the slope from regressing $Z$ on $X$.

In fictional pharmacy records, each extra pharmacist is associated with a two-minute shorter wait at fixed volume. Each additional prescription is associated with a 0.4-minute longer wait at fixed staffing. Busier shifts get more staff, and the volume-on-staffing fit rises by six prescriptions per extra pharmacist.

Omitting volume shifts the staffing slope upward by $0.4 \times 6 = 2.4$ minutes per pharmacist. The shorter fit's slope is $-2 + 2.4 = 0.4$, so it shows longer waits on shifts with more staff. Controlling for a consequence of staffing, such as prescriptions cleared by midnight, could instead absorb part of the effect you want to measure.

### Read uncertainty separately

One assumption for unbiased estimation is a zero average error at each combination of predictor values. Ask whether staff experience, which the model leaves in the error, differs by staffing and volume. Classical standard errors also assume constant error variance.

For testing a coefficient against zero, the t-statistic divides the estimate by its standard error. If the longer staffing estimate is $-2$ with a standard error of 0.8, the t-statistic is $-2/0.8=-2.5$. With the same inference method, a two-sided 5% test rejects zero when the 95% confidence interval excludes zero. Use the interval to judge which effect sizes remain compatible with the data and model.
