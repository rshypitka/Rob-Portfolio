# Rob Shypitka - Data Science & AI Portfolio

Course projects from the **MIT Applied AI & Data Science Program** (2026)
and independent portfolio studies.
Each project follows the full lifecycle from business problem framing and exploratory
data analysis through modeling, evaluation, and executive-ready recommendations.

---

## Projects

### 1. [Loan Default Prediction (Capstone)](./Loan-Default-Prediction/)
**Classification | Risk & Compliance | Model Interpretability**

End-to-end credit risk modeling on the HMEQ dataset (5,960 records) to predict home
equity loan default under ECOA interpretability constraints. Prioritizes Recall to
minimize asymmetric default losses across Decision Tree, Random Forest, Gradient
Boosting, and XGBoost models.

`Python` `scikit-learn` `xgboost` `shap` `pandas` `seaborn`

---

### 2. [ExtraaLearn: Lead Conversion Intelligence](./ExtraaLearn-Lead-Intelligence/)
**Supervised Learning | Customer Conversion | GridSearchCV**

Predictive lead-scoring pipeline for an EdTech platform. Compares Decision Tree,
Random Forest, Gradient Boosting, and XGBoost models tuned for Recall, paired with
converter profiling and outreach recommendations.

`Python` `scikit-learn` `xgboost` `pandas` `matplotlib` `seaborn`

---

### 3. [FoodHub: Order Data Analysis](./FoodHub-Data-Analysis/)
**Exploratory Data Analysis | Business Insights**

End-to-end EDA on a food delivery platform's order dataset. Analyzes order
patterns, delivery performance, customer behavior, and cuisine trends to surface
actionable insights for operations and marketing.

`Python` `pandas` `seaborn` `matplotlib`

---

### 4. [Customer Segmentation](./Customer-Segmentation/)
**Unsupervised Learning | Customer Analytics | Marketing Experiment Design**

Compares simple purchase-behavior rules with K-means. A fixed holdout and
sensitivity checks show why the simpler rules are more useful for deciding
which marketing messages to test.

`Python` `pandas` `scikit-learn` `matplotlib` `seaborn`

---

## Independent portfolio studies

[Used Car Auction Price Prediction](./Used-Car-Auction-Price-Prediction/) compares
ridge regression with a comparable-car median for French government auctions.
On later sales, ridge cut mean absolute error by 19.7%. Its review rule flagged
14.9% of lots and missed 86 of 218 errors of at least €5,000.

[Global E-Commerce Fraud Prevention](./Global-E-Commerce-Fraud-Prevention/README.md)
compares seven review policies on 100,000 synthetic electronics orders. In winter,
the random forest reached 30 more fraud cases before fulfillment and held 87 fewer
cleared orders than rules. Rules remained the default because the forest exceeded
the study's limit on the share of holds that expired.

---

## Environment Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

*MIT Applied AI & Data Science Program - Rob Shypitka*
