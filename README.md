# Subscription Churn Analysis

Exploratory analysis of a subscription business's customer base — 2,800 customers, 10 fields covering plan, pricing, usage, support, payments, tenure, and churn — aimed at finding what actually drives churn and turning that into concrete retention recommendations.

## Dataset

`customer subscription churn usage patterns - customer_subscription_churn_usage_patterns.csv`

| Column | Description |
|---|---|
| `user_id` | unique customer ID |
| `signup_date` | date the customer signed up |
| `plan_type` | Basic / Standard / Premium |
| `monthly_fee` | monthly subscription price ($199 / $399 / $699) |
| `avg_weekly_usage_hours` | average weekly product usage |
| `support_tickets` | number of support tickets filed |
| `payment_failures` | number of failed payment attempts |
| `tenure_months` | months as a customer |
| `last_login_days_ago` | days since last login |
| `churn` | Yes/No — whether the customer has churned |

## Notebook

All analysis is in [`project2.ipynb`](project2.ipynb), structured as a step-by-step notebook:

1. **Dataset Exploration** — shape, dtypes, summary statistics
2. **Data Preparation** — missing values, dtype fixes, consistency checks
3. **Customer Engagement Analysis** — usage patterns, most-engaged users
4. **Customer Retention Analysis** — churn drivers, risk segmentation
5. **Revenue Analysis** — MRR by plan, revenue vs. churn/engagement
6. **Customer Support Analysis** — ticket volume vs. churn, plan, engagement
7. **Data Visualization** — consolidated charts for the key findings
8. **Business Recommendations** — 5 evidence-backed recommendations

Each section documents its reasoning inline (why a check is being run) and its observations (what the result means), not just the code and output.

## Key findings

- **Overall churn rate: 57.3%**.
- **Plan type and tenure are not churn predictors** — churn stays flat (~55–60%) regardless of plan or how long someone's been a customer.
- **Payment failures are the strongest signal** (correlation +0.21) and behave as a threshold: churn roughly doubles once a customer hits 2+ failures.
- **Inactivity is a steady predictor** (correlation +0.19) — churn climbs consistently the longer since last login.
- **Support tickets are an independent signal** (correlation +0.15, uncorrelated with payment failures or usage) — combining it with the other signals compounds risk detection rather than double-counting.
- **A combined risk segment** (2+ payment failures, 5+ support tickets, inactive 30+ days) churns at **82.6%**, vs. 24.5% for a low-risk segment — a 3.4x spread driven entirely by behavior.
- **Revenue is concentrated in Premium** (54.3% of MRR from 33.7% of customers) but Premium shows no better engagement or retention than Basic — the highest-value segment is exposed to the same churn risk as everyone else.

Full recommendations are in Step 9 of the notebook.

## Running it

```bash
python -m venv .venv
.venv\Scripts\activate       # Windows
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook project2.ipynb
```
