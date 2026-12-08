# Global E-Commerce Fraud Prevention

**Which accepted electronics orders should a fixed-size analyst team hold before fulfillment?** This independent capstone builds 100,000 fictional orders in SQLite, compares seven scoring policies and evaluates the review queue on later winter arrivals.

**Keep rules under the study's service limit.** On 11,820 winter orders, the random forest reached **70 of 391** confirmed fraud cases before fulfillment versus **40** for rules. It held **87 fewer cleared orders** and had **three fewer expired holds**. Of the orders each policy held, 181 of 510 forest holds expired (35.49%) versus 184 of 550 rules holds (33.45%). The increase exceeded the one-percentage-point limit set before fitting.

**Test shorter intervals between review starts during pickup peaks.** In summer validation, starting reviews every 60 minutes instead of every 90 cut total forest expiries from 30 to 13 across pickup and shipping. Both schedules reached 45 confirmed cases in time. The next test should measure whether 60-minute starts reduce expired pickup holds during a new peak period, with the staffing budget agreed in advance.

## Read the study

- [Executed analysis notebook](fraud_prevention.ipynb) contains the generator, SQL audit, time splits, feature engineering, model tuning, calibration, queue, explainability, final evaluation and recommendations.
- [Standalone HTML report](fraud_prevention.html) contains the full analysis, with expandable Python and embedded charts. Download and open locally to read offline.
- [Companion learning guide](LEARNING_GUIDE.md) explains the analytical choices through worked examples and questions with answers.

## Inspect the attributes

The report lists [all 33 SQLite columns](fraud_prevention.html#available-columns), the [26 base predictors and four engineered attributes](fraud_prevention.html#checkout-attributes), and the [55 columns received by the fitted forest](fraud_prevention.html#estimator-columns). Each inventory is visible with Python collapsed.

[Confirmed versus cleared comparisons](fraud_prevention.html#fraud-vs-cleared) show observed values and missing readings. [Individual removal tests](fraud_prevention.html#attribute-contribution) compare each attribute on the same three chronological development folds. Device age and its dependent interaction had the largest effect. Removing them reduced mean average precision by 4.48 points. Removing the signup verification flag improved it by 0.39 points. The final score and queue fingerprints and all 25 original result tables reproduced after adding these diagnostics.

## Reproduce locally

The notebook creates a fresh in-memory database on each run. It needs no input files, network calls, trained models or external services. Use Python 3.14.3 and a virtual environment with the [pinned packages](requirements.txt). The verified local SQLite version was 3.50.4. XGBoost on macOS requires a compatible OpenMP runtime.

```sh
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

Open the notebook in VS Code with the Python and Jupyter extensions, select that environment, and choose **Restart Kernel and Run All**. The final checkout cohort contains 11,820 orders. Its scores and queue paths are hashed before final outcomes are generated. Two fresh local kernel runs reproduced the final score and queue hashes and all final evaluation tables. Numeric rounding or score hashes may vary across numerical libraries and platforms.

All payment outcomes, market patterns, costs, retail deadlines and staffing are simulation assumptions. Disputed exposure surfaced measures an opportunity to intervene. Actual loss prevention and reviewer effectiveness were outside the study.
