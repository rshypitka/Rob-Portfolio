# How to evaluate fraud review before fulfillment

**A companion guide to the electronics fraud capstone**

Imagine you manage a team that can hold at most one order in twenty. A customer who is waiting for a store pickup experiences every minute of that decision. Your analyst might identify a suspicious payment perfectly, yet reach the order after it has already been released. This guide shows how to tell whether the problem is the score, the admission decision or the service schedule. All examples and results are synthetic.

## 1. Specify the action before choosing the target

Write a sentence with a moment, an action and a deadline. In this study the moment is checkout acceptance, the action is holding the order for payment review, and the deadline is its fulfillment release. The analyst has to finish by that deadline for the review to count.

| Quantity | Calculation | What it tells the manager |
|---|---|---|
| Timely case recall | Confirmed cases reviewed on time / all eligible confirmed cases | How much of the observed fraud the team can reach |
| Known-label precision | Timely confirmed cases / timely reviews with known outcomes | How often completed, labeled work reaches a confirmed case |
| Cleared holds | All admitted orders later known to have cleared | How many cleared orders experienced a delay |
| Expiry rate | Expired holds / actual holds | Chance that a held order receives no timely review |
| Exposure surfaced | Sum of disputed amounts on timely confirmed cases | Disputed value associated with opportunities to intervene |

**Try the denominator.** Rules completed 366 reviews on the final test. Eight had unknown payment outcomes and 40 were confirmed. Its known-label precision is 40 / 358, or 11.17%. Its recall uses 391 confirmed cases among all arrivals, so it is 40 / 391, or 10.23%. The eight unknowns still consumed slots.

## 2. Generate a question the models can genuinely disagree about

Use a scenario with overlap. An unfamiliar device and a distant network might belong to an account being misused, or to a legitimate customer on a trip. Multiple purchases in a few hours can indicate suspicious activity or somebody buying several items. Draw outcomes probabilistically even within those groups. If every unfamiliar network is labeled fraud, the apparent model performance will mostly measure whether the code rediscovered your own hard-coded definition.

The study builds four tables. Accounts carry attributes known at signup. Orders record the accepted basket and release deadline. Signals describe measurements available at checkout. Outcomes record which payment claims were adjudicated and when the result reached the feed. Keeping those clocks separate is what makes a historical test possible. The generator's internal scenario code has no place on the feature list.

**Use missing values to check the design.** A wallet purchase does not produce a card security-code check. An unavailable security-code reading on a *card* purchase is a different event. Validate that no wallet has a measured result. Then compute card-sensor missingness using only card orders. A market with many wallet customers could otherwise appear to have broken card sensors.

## 3. Give every number a clock

Suppose one account placed an earlier order on June 25. Its payment was adjudicated on July 4. The result became visible in the feed on July 7 at 10:00 UTC. A new order arrives that morning at 09:59. Its visible prior-confirmed count must still be zero. The 10:00 order also sees zero under a strict-before convention. A 10:01 order can see the confirmation because the source purchase predates the July block and the result has reached the feed.

The purchase-history query needs a same-account join and a strictly earlier acceptance. Fraud history also needs an observation-time condition. The study fixes eligible payment-history source orders at the beginning of every two-month scoring block. The following is the essential predicate, with the lookback shown in seconds.

```sql
WHERE prior_order.account_id = checkout.account_id
  AND prior_order.accepted < checkout.block_start
  AND outcome.visible >= checkout.accepted - 180 * 86400
  AND outcome.visible < checkout.accepted
```

**Separate history eligibility from label maturity.** A visible prior confirmation may inform a later checkout before the prior purchase is old enough to enter a training cohort. The training label here requires 60 days of maturity and a terminal result visible before the training cutoff. A refund, a pending dispute or a missing resolution cannot silently become a negative example.

**Check the split.** Of 38,008 development arrivals, 37,050 had an eligible label, including 985 confirmed cases. A chronological split alone would miss this issue if you attached eventual labels before fitting. The study has further blocks for calibration, gates, validation and the final test. The 27,139 follow-up and history orders have a defined purpose even though they are outside the named fit and assessment samples.

## 4. Let exploratory analysis earn its place

Start with a choice you might change. Would a high-value review gate be enough? Development orders above $700 had a 3.33% known fraud rate. Orders at $100 or below had a lower rate, 2.93%, but contained **465 cases** against **222** in the expensive group. A value-only gate would leave a large number of lower-value cases out of reach.

Now compare combinations. Among known orders on established accounts with a young device and a distant IP, 71 of 326 were confirmed. Among the other verified distant checkouts, the count was 45 of 978. This supports trying an account/device interaction and gives a tree an opportunity to learn a split. It does not establish that either circumstance causes fraud in real commerce.

**Interpret the plot.** Basket values span a wide range, so a logarithmic horizontal axis makes accessories and premium devices visible together. Rank correlation can reveal that two histories move together even when they are skewed. Neither transformation repairs leakage or establishes that a signal will be available at checkout.

### Trace one column from the database to the decision

Start with the four physical tables. The project has 33 table columns, counting a key separately wherever it appears. The order key links a payment to a checkout. It also breaks ties between equal priorities. A release deadline determines whether work can finish. Current-order payment status supplies the eventual label. Those are three useful jobs even though none of the three fields belongs in the model's predictor matrix.

The model sees 26 checkout attributes, plus four engineered ones in the enriched models. One business attribute can create several estimator columns. For example, six markets become six one-hot columns, and device age can yield both an imputed number and a flag indicating an absent reading. The appendix lists all 55 transformed columns individually. The 33, 30 and 55 figures count different things.

**Read the class evidence first.** Among 985 confirmed and 36,065 cleared development payments, the median observed device age was 32 days for confirmed cases and 84 for cleared ones. Device age was missing for 68 confirmed and 2,350 cleared payments. Preserve both the observed contrast and the missing counts. The medians tell you which direction the association went among observed readings. They cannot tell you whether another field carries the same information.

**Then ask what the field bought the model.** In each of three development folds, train the same forest again with device age and its dependent new-device/old-account flag removed. Compare average precision on exactly the same later orders. The losses were 6.83, 4.62 and 1.99 AP points. A point here equals 0.01 on the ordinary zero-to-one AP scale. Removing only the engineered flag cost 1.23 points on average. Adding these two effects would double count part of the same information.

**Practice question.** A proxy was detected on 22.02% of observed confirmed payments and 10.17% of cleared ones. Should it be called a strong predictor, or pure noise? The single-field association is real in this draw. Removing proxy from the forest cost only 0.06 AP points on average, and the effect changed sign across folds. A defensible conclusion is that other signals covered much of its ranking value in this model. The separate fixed rules still use it.

Verification illustrates a different outcome. Among registered profiles the generator assigns this flag randomly. Removing it improved the forest's ranking in all three folds. It is a candidate to challenge in another development period. Refunds and fulfillment-abuse flags are independent later events in this simulation and belong outside the payment-fraud predictors from the outset. A feature-removal diagnostic, knowledge of the generating process and a checkout-time exclusion support three different claims.

See the [source columns](fraud_prevention.html#available-columns), [class comparisons](fraud_prevention.html#fraud-vs-cleared) and [full attribute-removal results](fraud_prevention.html#attribute-contribution).

## 5. Separate ranking, probability and policy

Ranking asks which orders should be inspected first. On imbalanced outcomes, **average precision** weights precision by the recall gained as you move down the score list. Compare it with the positive prevalence. ROC AUC answers a different question about ordering a randomly chosen positive and negative. A high ROC AUC alone says little about how many useful reviews fit in a limited queue.

The fixed rules provide a reference an analyst can inspect. Basic logistic regression shows what individual fields explain. Enriched logistic uses four prespecified derived fields, giving a simpler model a fair chance to learn nonlinear structure. The decision tree, forest and boosting models test whether learned interactions add value. Each fit learns its transformations from earlier eligible rows. A new category appearing on a later checkout cannot change the fitted encoder.

In this study, adding four features raised the best logistic mean fold average precision from 0.0592 to 0.0882. The random forest reached 0.1136. Those are ranking results. A later probability calibration step reduced the forest's validation Brier error from 0.1828 to 0.0213. The constant-rate reference was 0.02249. Compare with both numbers: calibrating a class-weighted score can improve its scale substantially while leaving a much smaller advantage over simply predicting the base rate.

## 6. Walk two orders through one queue

Suppose two orders cleared the admission gate, credits were available, and the next review starts at minute 15. The higher-priority order is due at minute 29, and the second is due at minute 35. Service takes 12 minutes and starts are 90 minutes apart. The first finishes at minute 27. The second cannot finish before release. Both customers experienced a hold; only one order received a timely review.

Now imagine the first arrivals in a fresh window. At a strict 5% cap, the first review credit accrues on arrival 20. That may be a poor staffing contract for some organizations, but granting credit at arrival one changes the allowed workload. State the convention before comparing scores.

**Use actual work, too.** In validation, the rules policy held 352 orders while the forest held 306. That 13.1% reduction exceeded the prespecified 10% comparability band even though the forest reached more cases. If fewer holds are themselves a priority, design a decision rule that values them explicitly. Changing the rule after validation turns the finding into a hypothesis for the next test.

## 7. Diagnose a miss in the right place

Read the raw gate, calibrated risk and queue state together. The traced forest case had an estimated risk of 12.96% and a raw score above its locked gate. Its 60-minute release window expired. Lowering the gate would not supply a review slot for that already-admitted order.

The contribution plot starts from a 3.04% background probability and assigns the change to five groups of evidence. The sums recover the model's calibrated probability. Network and device features moved the forest score most on average over the fixed validation sample. A Shapley contribution explains the fitted model for the specified background. It cannot prove which fields caused the payment outcome or guarantee that changing a field would change a customer's behavior.

## 8. Read the final result as a decision

| Winter measure | Rules | Random forest |
|---|---:|---:|
| Allowed holds | 591 | 591 |
| Actual holds | 550 | 510 |
| Confirmed cases reached before release | 40 of 391 | 70 of 391 |
| Cleared orders held | 488 | 401 |
| Expired holds | 184 | 181 |
| Expiries per 100 holds | 33.45 | 35.49 |

**Practice decision.** A manager says the forest improved fraud coverage, customer disruption and deadlines because the expiry count fell by three. What part needs qualification?

The forest did reach 30 more confirmed cases and held 87 fewer cleared orders. Its 181 expiries came from a smaller pool of 510 holds. An admitted order was **2.04 percentage points more likely to expire** under the forest policy. The predeclared limit allowed a rise of one point. Compare the rate with the service commitment and the count with total waste. Both are relevant; they answer different questions.

The forest led in timely cases in every observed winter week. Resampling the nine paired checkout weeks gave a difference of 2.54 cases per 1,000 arrivals, with a 95% percentile interval from 1.49 to 3.65. The interval describes those weeks with scores and decisions held fixed. It cannot establish performance in another market, under different staffing, or on future fraud patterns.

## 9. Design the next test

Start with the observed failure. Pickup accounted for 116 forest expiries and 92 rules expiries. Freeze the score, state the acceptable admission-volume difference and expiry rate in advance, and assign the same costed staffing calendar to both policies. Test whether moving review starts closer to pickup demand rescues more cases. Count the cleared holds introduced by any gate change. Track unresolved payments separately. Keep disputed exposure distinct from savings until there is evidence about what an intervention actually prevents.

To inspect the implementation or its full tables, open the [capstone notebook](fraud_prevention.ipynb) or [offline analysis](fraud_prevention.html).
