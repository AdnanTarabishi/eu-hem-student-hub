---
topic: fund-econometrics.causal-inference
updated: 2026-12-08
---
## 5-minute review

- State the intervention, outcome, population and follow-up period before choosing an estimator.
- Potential outcomes describe the same unit's outcome under each possible treatment status.
- The counterfactual is the outcome that would have occurred under the alternative.
- An observed group difference can combine a treatment effect with selection bias.
- Regression adjustment can compare units with similar measured characteristics where those groups overlap.
- Identify which real feature of the study supplies a credible comparison.
- Interpret an estimate in the outcome's units and name the population it covers.

## Notes

### Write the question as a comparison

Imagine that a fictional clinic introduces a one-click appointment reminder. It wants to learn whether sending the reminder changes attendance at the next visit. Let $Y_i(1)$ record attendance if patient $i$ receives the new reminder and $Y_i(0)$ record attendance if that patient receives the existing reminder. The patient attends or misses one visit under the reminder they actually receive. A causal estimate uses a study design to learn about outcomes under the alternative.

The average treatment effect averages $Y_i(1)-Y_i(0)$ over the target population. The average treatment effect on the treated averages that difference over people who received the new reminder. These quantities can differ when groups respond differently to the change.

### Recognise the source of the comparison

First ask how people came to receive each reminder. Random assignment can supply comparable groups in expectation. With voluntary sign-up, clinic records might help adjust for previous attendance and booking route. A causal interpretation would still depend on whether those records capture the factors that jointly influence sign-up and attendance. It also needs patients in both groups with comparable recorded characteristics.

Some policies supply other comparisons. A new service introduced at different times can support a difference-in-differences design. A lottery that changes take-up can support an instrumental-variable design. A threshold governing eligibility can support a regression discontinuity design. Each design needs its own assumption about what would have happened without treatment.

### Check your reasoning

Attendance is 70% among sign-ups and 55% among other patients. For this fictional arithmetic exercise, suppose the sign-ups would have attended at 64% with the existing reminder. Calculate the observed gap, the effect among sign-ups and the selection component.

**Answer.** The gap is 15 percentage points. The effect among sign-ups is $70-64=6$ points. The selection component is $64-55=9$ points. The 64% is a hypothetical counterfactual. In a real study, explain how the comparison would estimate it.
