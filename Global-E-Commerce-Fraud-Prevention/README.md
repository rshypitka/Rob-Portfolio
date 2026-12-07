# Global E-Commerce Fraud Prevention

Independent portfolio study by Rob Shypitka

[Executed notebook](fraud_prevention_closeout.ipynb) · [Standalone offline report](fraud_prevention_closeout.html). Download the raw HTML and open it locally. Expand a Python panel to see how its tables were calculated.

## Executive summary

**Keep rules as the deadline-first default under the simulated staffing schedule.** At the shared 5% cap, logistic reached four more confirmed cases before deadline (118 versus 114) and held 1,006 fewer cleared orders. It also had 154 more expired holds (919 versus 765), or 18.54% of its holds versus 12.85% for rules. The December 1 week contributed a ten-case advantage for logistic. Across the remaining weeks, rules reached six more.

**What drove the tradeoff.** Both policies could hold up to 5,970 of 119,400 arrivals. Rules used 5,953 holds and logistic used 4,957. The two policies reached 118 cases that only one of them caught: 57 by rules only and 61 by logistic only. Both reached 57 cases and neither reached 986. Rules surfaced $73,917.90 in disputed exposure, compared with $61,897.46 for logistic. These are disputed amounts attached to confirmed cases reviewed before deadline. The study did not measure recoveries or losses prevented.

**Recommendation.** Retain rules when fewer holds expiring before fulfillment is the priority. Logistic merits another locked test if reducing cleared-order holds is a material business priority. Set an acceptable expiry limit and compare both policies at comparable actual workloads on a separate synthetic period or scenario before changing the default.

**Limitations.** The orders, fraud labels, staffing schedule and deadlines are synthetic. The results provide no evidence about Apple or any other real retailer. The final test covers one simulated year-end period, and the policies used different shares of the same cap. The recovered logistic pipeline reproduced the saved validation aggregates. Original per-order scores were unavailable for comparison.


## Evaluation design

The simulation generated 500,000 accepted electronics orders across six fictional markets. The comparison uses the fixed November–December holdout of 119,400 orders and the rules and logistic policies locked before the final test. One pooled review team had a start slot every 15 UTC minutes and ten minutes per review. Pickup and shipping deadlines were 60 and 120 minutes, respectively. The final outcome feed closed May 1, 2026 at 00:00 UTC. Confirmed fraud required an order at least 60 days old with an eligible payment resolution visible by the cutoff. Refunds and fulfillment abuse were separate events.

The closeout paired the saved hold and timely-review flags with the saved confirmed fraud outcomes. The original frozen order timestamps supplied the week split. It used the checkout week of December 1 through December 7 UTC and all remaining holdout weeks. A missed confirmed case was either never admitted or admitted without a timely review. The saved records do not identify which admission constraint rejected a never-admitted order.

## Reproduce the aggregate report

Run the notebook from this folder with Python 3.14.3 in a local Jupyter kernel. The public notebook reproduces the five reported tables from saved aggregates in the bundled JSON. Model training and the queue simulation are outside the scope of the public notebook. The report can be reviewed without a Python environment.

```sh
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

| File | Contents |
|---|---|
| `README.md` | Decision, evidence, limitations and reproduction instructions |
| `fraud_prevention_closeout.ipynb` | Executed aggregate analysis |
| `fraud_prevention_closeout.html` | Offline report with expandable Python |
| `holdout_aggregates.json` | Final results and paired case counts at the 5% cap |
| `requirements.txt` | Pinned notebook dependencies |
| `.gitignore` | Allowlist of these six release files |
