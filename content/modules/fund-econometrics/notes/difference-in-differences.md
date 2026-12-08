---
topic: fund-econometrics.difference-in-differences
updated: 2026-12-08
---
## 5-minute review

- Difference-in-differences compares the change in a treated group with a comparison group's change.
- Parallel trends refers to the changes the groups would have had without treatment.
- The groups can start at different outcome levels.
- Earlier data and placebo exercises can help assess the design's credibility.
- The treated-by-post interaction gives the estimate in a two-group, two-period regression.
- With staggered adoption, already-treated units can make misleading comparisons.
- Event-study estimates describe outcomes relative to an omitted reference period.

## Notes

### Use a second change to estimate the counterfactual

In a fictional service pilot, some diagnostic clinics add evening appointments. Comparable clinics retain their existing schedules. Outcome data capture the mean number of days from request to appointment.

- **Pilot clinics** go from 24 to 16 days, a decrease of eight days.
- **Comparison clinics** go from 21 to 18 days, a decrease of three days.

If the parallel-trends assumption is credible, the comparison clinics' three-day reduction estimates the change the pilot clinics would have had without the additional hours. The counterfactual wait at pilot clinics is $24-3=21$ days. Their observed wait is 16 days, giving an estimated effect of $-8-(-3)=-5$ days.

In the two-period regression, the treatment-group indicator captures the initial level difference, the post indicator captures the comparison group's change, and their interaction captures the additional pilot-group change. In a panel, unit fixed effects absorb stable differences between clinics, and time fixed effects absorb changes shared by all clinics in a period.

### Evaluate the comparison

Check earlier waiting times and investigate changes in referral rules, staffing or local demand. A pilot-specific change at the same time may explain part of the estimate. Changes in patient mix and patients moving between clinic groups can also affect the comparison. Earlier trends offer evidence about plausibility. The untreated outcomes of pilot clinics after implementation remain counterfactual.

When clinics adopt in different months, define each adoption cohort and choose controls that are still untreated over the relevant comparison window. Check whether clinics anticipated the change. Comparing newly treated clinics with already-treated clinics can mix policy effects across adoption cohorts and periods. In an event study, interpret each estimate relative to the chosen reference period and inspect both its uncertainty and its timing.

### Check your reasoning

Suppose the pilot clinics also hired a new scheduling team when evening appointments began. How would that change your interpretation?

**Answer.** The estimated five-day reduction could combine the evening policy and the scheduling change. Look for comparison clinics with the scheduling change alone, or timing that allows the two changes to be studied apart. Otherwise describe the estimate in relation to the combined changes and the design's assumptions.
