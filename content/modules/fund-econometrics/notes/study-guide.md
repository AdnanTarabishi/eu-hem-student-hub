---
topic: fund-econometrics.study-guide
updated: 2026-12-08
---
## 5-minute review

- Read a regression coefficient with its units, the model's comparison and a measure of uncertainty.
- For any causal claim, name the population, the outcome and the comparison used to estimate the effect.
- Change an indicator from zero to one in the fitted equation before interpreting a group contrast.
- Match a joint hypothesis test to the restrictions and the model's error assumptions.
- Practise explaining the identifying assumption in words for each design.
- Check the current assessment rules and your sitting before scheduling the final practice blocks.

## Notes

### Where to spend your time

**Estimated difficulty is 4.5/5.** The calculations become manageable once you can describe the comparison in plain language. The hardest answers explain whether that comparison supports the causal claim and whose effect is being estimated.

- **Simple regression, 3/5.** Read coefficients, units, fit and uncertainty from an unfamiliar output table.
- **Multiple regression, data issues and indicators, 4/5.** Predict omitted-variable bias from its two directions, interpret transformed outcomes, and write separate fitted equations for the groups in an interaction.
- **Inference and joint tests, 4/5.** Decide whether the question tests one coefficient, several restrictions or all slopes. Follow the variance estimator used by the software.
- **Potential outcomes and experiments, 4/5.** Distinguish the effect of assignment from an effect of receiving treatment. Check whether attrition or spillovers could affect the comparison.
- **DiD, IV and RD, 5/5.** Calculate the effect in a small example and explain the assumption that justifies it. State the target population, especially for compliers and cases near a cutoff.

### A 16-hour revision plan

Work backwards from your sitting. Check the booking deadline first. Keep time for the research poster if you are completing that assessment.

1. **Simple regression and output · 1 h 45 min.** Annotate a table with outcomes, units, standard errors and sample size. Write one coefficient interpretation and a sentence about its uncertainty.
2. **Multiple regression and inference · 2 h.** Sketch two omitted-variable examples and predict the direction of bias. Practise writing the null and calculating one overall and one partial F-statistic.
3. **Practical data issues and indicators · 1 h 45 min.** Work through a change in measurement units, a log interpretation, an indicator and an interaction. Write the two fitted equations before comparing slopes.
4. **Causal questions and experiments · 1 h 45 min.** Define the causal effect using potential outcomes and calculate an intention-to-treat contrast. Explain what happens if some outcomes are missing.
5. **Difference-in-differences · 2 h.** Calculate a two-group, two-period example and identify the counterfactual. Then describe a plausible group-specific shock that would undermine the comparison.
6. **Instrumental variables · 2 h.** Label the first stage and reduced form, compute a Wald ratio and give a separate reason to question each core assumption.
7. **Regression discontinuity · 2 h.** Identify the running variable, threshold and treatment jump. Compare one near-cutoff effect with the population targeted by another design.
8. **Written practice · 2 h.** Build a mixed set and interpret an unfamiliar table. Review each missed question by writing the correct comparison, assumption and units. [Econometrics practice bank](course.html?course=fund-quant-methods&tab=practice&practiceModule=fund-econometrics)
9. **Final recall · 45 min.** Explain three methods aloud and review the errors you made twice. Confirm your exam details and any permitted materials. [Course exam tab](course.html?course=fund-quant-methods&tab=exam)

For a longer runway, split the method blocks across two weeks and repeat one weak method a few days later using new numbers. Practise reading results alongside calculations.

### A short Stata practice routine

Use the following commands with a practice dataset containing the fictional variables below. Check variable names and units in the dataset first.

~~~stata
describe visits reminder travel_time
summarize visits reminder travel_time
regress visits reminder travel_time, vce(robust)
test reminder travel_time
~~~

Write what one unit of each variable represents, interpret one coefficient and identify the two restrictions in the joint test. In this example the joint test should use the robust covariance from the fitted regression. The command alone does not establish a causal comparison.

### Writing your exam answer

Name the design, show the calculation or table entry, then explain the estimate in its units. Add the assumption needed to make the causal claim and one concrete way it could fail. If the question gives an observational regression, describe the conditional association and explain what further research design could help establish causality.

Use the course reading list and poster guidance on Virtuale. Check whether your course folder contains the Stata and regression tutorials, practice datasets, case-study exercises and solutions, and extra examples for the methods you find difficult. [Virtuale](https://virtuale.unibo.it/) · [AlmaEsami](https://almaesami.unibo.it/almaesami/welcome.htm)
