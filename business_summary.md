# MarketLane - Repeat-Purchase & Service-Recovery: Business Summary

**Question.** At 00:00 on the 1st of each month, how likely is each eligible customer to place at least one order that is finally *delivered* that month - and can that score, with known service issues, help the team use its **900 outreach slots (INR 300 each, max INR 270,000/month)** better? *(Offline analysis; 18 months, July 2024 - Dec 2025; model trained on 2024-07..2025-09, tested on the untouched Oct-Dec 2025.)*

## 1. Executive recommendation
1. **Gate by service friction and value.** Consider customers who bought in the last 6 months **and** have a late delivery, a recent or unresolved ticket, or a low rating (about 1,895-2,395 people a month in the holdout).
2. **Rank inside the gate with the purchase-probability score, not by friction alone.** *Value-first:* order by (1 - probability) x prior monthly spend; *risk-first:* order by lowest probability. Fill up to 900 slots (INR 270,000). The score keeps customers who will buy anyway (38% of the top-probability list lapse) and zero-history accounts out of the queue.
3. **Do not treat the score as "how much a call helps".** Reserve a random un-called slice of the eligible list each month so the real effect of outreach can be measured.

## 2. Improvement over the rule-based baseline (holdout Oct-Dec 2025, 15,600 customer-months)
| Measure | Rule baseline | Model |
|---|---|---|
| ROC-AUC for "buys this month" (recency rule vs model) | 0.563 | **0.652** (cluster-bootstrap 95% CI of gain +0.081 to +0.098) |
| Purchase rate among top-900 per month | 47.6% | **62.2%** (base rate 41.9%) |
| Score bands: lowest -> highest decile actual purchase rate | n/a | 22.0% -> **66.1%** (3.0x) |
| Recovery queue, share who lapse (friction pool, 900/month) | 66.0% (points rule) | **72.8%** (risk-first) |
| Recovery queue, merchandise value at stake / month | INR 1.08m (points rule) | **INR 1.33m** (value-first, +24%) |

*Honest note:* a simple "highest prior spend" rule inside the same pool already reaches INR 1.31m, so the model's extra value-at-stake over that rule is only +1.6%; its clearest contribution is *finding who will not buy*. "Value at stake" is merchandise that lapsed, not revenue recovered.

## 3. Data-backed insights
1. **Late deliveries are the costliest service failure.** Purchase rate falls from 37.9% (no late delivery in 3 months) to 29.6%, 21.8% and 14.6% (3+). Each extra late delivery multiplies the odds of buying by **0.53**; the purchase-rate gap is 11 to 18 pp lower inside every order-volume group (raw gap understated because heavy buyers see more late deliveries). Tickets opened add a further OR of 0.75; unresolved-at-cutoff, low ratings and prior outreach add nothing independent.
2. **App engagement is the strongest signal.** Purchase rate is 26.3% with no session in the previous month vs 47.7% with 4+; delivered orders in the last 6 months move it from 26.7% (none) to 46.0% (5+).
3. **The current process leaves capacity idle and misses the triggered customers.** Outreach used 444 of 900 slots on average (49%; peak 791) and never reached 900; only 41% of customers with a late delivery were contacted in the same or next month, and just 33% of "Recent Late Delivery" contacts followed a late delivery in the prior 30 days.
4. **Contacted customers were different people to begin with.** 76% of contacted vs 21% of non-contacted customer-months already had a late delivery or open ticket, so raw comparisons of next-month buying (-3.5 pp) reflect selection, not effect.

## 4. Major caveats
* **No causal claim:** outreach was non-random (confounding by indication); a purchase probability is not uplift. Only a randomised pilot can measure recovery.
* **Repeated customer-months:** the same customer appears up to 15 times; naive standard errors are too small, so all reported model intervals use customer-clustered errors (up to 10% wider).
* **Seasonal holdout shift:** Oct-Dec buying (41.9%) is above the training rate (35.6%); the model predicts 35.2% on average. Ranking is unaffected (AUC 0.652 with a calendar flag) but probabilities need recalibration before being quoted.
* **Hindsight and modest power:** statuses are known only when recorded (orders placed in the last days before the 1st are invisible by design); history starts Jan-2024; pseudo-R2 is 0.047 and AUC 0.65 - useful for ranking, not for forecasting individuals.
* **Scope:** offline model, holdout evaluation and interpretation only.
