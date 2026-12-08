---
topic: fund-econometrics.instrumental-variables
updated: 2026-12-08
---
## 5-minute review

- An instrument provides variation in treatment take-up to study a causal effect.
- Relevance asks whether the instrument changes treatment take-up.
- Independence asks whether the instrument is assigned independently of the factors that shape potential outcomes.
- Exclusion asks whether the instrument changes the outcome only through the treatment being studied.
- The first stage links the instrument to take-up. The reduced form links it to the outcome.
- With a binary instrument and treatment, the Wald estimate divides the reduced-form effect by the first-stage effect.
- A complier effect applies to people whose take-up changes because of the instrument.

## Notes

### Follow the change through take-up

A fictional outpatient network allocates priority registration for a scheduling workshop by lottery. Workshop attendance is voluntary. The network wants to estimate the effect of actually attending on missing a later clinic appointment. People who choose to attend may already be more engaged with their care. The lottery supplies a different comparison.

| Lottery group | Workshop attendance | Missed later visit |
|---|---:|---:|
| Priority | 55% | 12% |
| Standard registration | 15% | 20% |

The first stage is $0.55-0.15=0.40$. The reduced form, also the intention-to-treat effect of priority, is $0.12-0.20=-0.08$. The Wald estimate is $-0.08/0.40=-0.20$. Under the IV assumptions, workshop attendance lowered missed visits by an estimated 20 percentage points for patients induced to attend by priority.

### Check strength and the causal assumptions

Lottery integrity supports independence. A link from priority to workshop attendance supports relevance. The exclusion restriction depends on how priority was communicated. A notice that separately helps patients reschedule appointments could affect missed visits directly. Monotonicity also matters for the complier interpretation. In this example, it assumes priority never causes someone who would have attended under standard registration to skip the workshop.

Use the first-stage estimate and its uncertainty to assess strength. A tiny first stage can make a ratio unstable. A strong first stage still leaves the design's independence and exclusion arguments to evaluate. Two-stage least squares first predicts take-up from the instrument and controls, then uses predicted take-up and the same controls to explain outcomes. Use an IV routine for standard errors.

### Check your reasoning

Suppose the registration notice also includes a personalised link for rescheduling a clinic visit. Would the lottery still support the same interpretation?

**Answer.** The link gives priority a second route to missed visits. It can change the outcome even if nobody attends the workshop. The randomised offer contrast can still estimate the effect of receiving the package of changes. Interpreting its ratio to the attendance change as the workshop effect would require ruling out that direct route.
