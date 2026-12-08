---
topic: fund-econometrics.indicators
updated: 2026-12-08
---
## 5-minute review

- A binary indicator takes values zero and one.
- With an intercept and mutually exclusive categories, one category serves as the reference group.
- An indicator can shift the fitted level, and an interaction can change the slope.
- The coefficient on an interaction is a difference between the two slopes or differences being compared.
- A binary outcome fitted with ordinary least squares gives a linear probability model.
- With a linear probability model, multiply a change in fitted probability by 100 to express it in percentage points.

## Notes

### Write one equation per group

In a fictional outreach study, $Y$ is the number of appointments completed per week, $D=1$ means a clinic offers Saturday appointments and $x$ is hours of outreach per week. The fitted equation is $\hat Y = 32 - 4D + 2x + 1.5Dx$.

- Set $D=0$ to get $32 + 2x$. The slope is two appointments per outreach hour.
- Set $D=1$ to get $28 + 3.5x$. The slope is 3.5 appointments per outreach hour.

At three hours the fitted counts are 38 and 38.5. The gap is 0.5 appointments, even though the coefficient on $D$ is $-4$. The $-4$ gives the gap specifically at zero outreach hours. The interaction estimates a slope difference of 1.5 appointments per outreach hour.

Creating an indicator for every mutually exclusive category and adding an intercept creates perfect collinearity because the indicators add up to one. With an intercept, leave out one reference category and compare the other groups with it.

### Try a second example with a binary outcome

Let $D=1$ mean Saturday appointments are available and $E=1$ mean the patient qualifies for transport support. The fitted probability of attending a booked appointment is

$$
\begin{aligned}
\hat p &= 0.63+0.07D\\
       &\quad +0.04E-0.02DE.
\end{aligned}
$$

Substituting $(D,E)=(0,0)$ gives a fitted probability of 63%. For $(1,1)$, the fitted probability is 72%. At $E=0$, the Saturday difference is seven percentage points. At $E=1$, it is five percentage points. These are fitted comparisons. A causal claim would require evidence about how Saturday availability and transport support were assigned.

Linear probability predictions can fall outside zero to one. The error variance usually varies with the fitted probability, so use heteroskedasticity-robust inference or a justified clustered method where observations are grouped.
