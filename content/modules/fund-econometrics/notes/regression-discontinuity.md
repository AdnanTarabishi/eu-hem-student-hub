---
topic: fund-econometrics.regression-discontinuity
updated: 2026-12-08
---
## 5-minute review

- Identify the running variable and the exact threshold used for eligibility.
- A sharp design has a threshold that determines treatment. A fuzzy design has a jump in the probability of treatment.
- Compare fitted outcome levels just to either side of the threshold.
- Check whether other policies or characteristics change abruptly at the same point.
- Inspect the running variable for gaps, bunching or opportunities to adjust values.
- A narrower analysis window uses observations closer to the threshold and generally leaves fewer observations.
- Interpret the effect for units near the threshold.

## Notes

### Find the outcome jump and the take-up jump

A fictional referral network offers guided booking for a rehabilitation visit once a continuous administrative score reaches 50. Staff sometimes arrange guided booking below 50, and eligible patients can decline. Near the threshold, the fitted share receiving guided booking rises from 30% to 80%. The fitted mean wait drops from 16 to 13 days.

This is a fuzzy design because crossing 50 changes take-up by 50 percentage points. The estimated wait jumps by $13-16=-3$ days. The ratio is $-3/(0.80-0.30)=-6$ days. Under the fuzzy design's causal assumptions, that is the estimated treatment effect for patients near the cutoff who take up guided booking because of eligibility. In a sharp design, treatment status switches at the threshold and the outcome jump itself estimates the local effect under the design assumptions.

### Ask why the threshold isolates the change

For a causal interpretation, underlying outcomes should evolve smoothly through the threshold in the absence of the programme. For fuzzy regression discontinuity, check that eligibility has a first stage, affects outcomes through treatment and does not discourage participation for anyone near the cutoff. Check the programme rules for other benefits at score 50 and see whether recorded background measures change abruptly.

Plot outcomes and participation against the score. Compare fitted values near the threshold using a defensible window and check sensible alternatives. Curvature can look like a step when fitted poorly. A spike in scores near 50 could reflect rounding, recording practices or manipulation. Examine the score construction and assignment process to interpret that pattern.

### Check your reasoning

Suppose scores of 50 also qualify patients for a transport subsidy. What can the three-day jump tell you?

**Answer.** The jump could combine guided booking with the subsidy. Under suitable continuity assumptions, it can indicate an effect of becoming eligible for the package near 50. The booking effect alone needs a comparison that isolates booking from transport support.
