# CloudTask Pro: Why Are We Losing Customers?

**[▶ Explore the live dashboards on Tableau Public](https://public.tableau.com/app/profile/elena.j8125/viz/ChurnAnalysis_17792233702670/ExecutiveSummary)**

CloudTask Pro is a SaaS company that grew from 0 to 600 customers between 2022 and 2025. Revenue kept rising, but the board was worried about churn. The CFO asked four questions: How bad is churn, and is it getting better? Who leaves, and why? Are we making money on each customer? And who is likely to leave next?

I built the full pipeline, from raw CSVs to five Tableau dashboards, to answer them.

### About CloudTask Pro

CloudTask Pro is a fictional company from a practice dataset. The data describes a **B2B software subscription**, which fits a cloud task and project management tool like Asana or ClickUp. Everything below comes from the data.

| Plan | Customers | Typical monthly bill |
|---|---|---|
| Starter | 217 | $132 |
| Professional | 173 | $352 |
| Business | 160 | $880 |
| Enterprise | 50 | $2,108 |

- **Who buys it:** businesses in 10 industries, led by Education (13%), Manufacturing (11%) and Consulting, Finance, Real Estate, Healthcare and Legal (10% each). Most are small: 55% have 50 employees or fewer, and only 6% have 500+.
- **Where:** North America (47%), Europe (27%), Asia Pacific (16%) and Latin America (10%).
- **How they find it:** organic search (26%), referrals (21%), paid ads (19%), partners (17%), direct sales and social media (9% each).
- **How they pay:** 59% monthly, 41% annual.
- **Engagement is low:** customers use **41% of the product's features** on average, rate it **4.4 out of 10**, and open about 6.5 support tickets a year. Only **7.5% ever upgraded** their plan.
- **Today:** 287 active customers paying $293K a month.

**Stack:** Python (data checks) · dbt + BigQuery (modeling and 49 tests) · Tableau Public (dashboards)

---

## The short answer

**Churn looks like it's improving, but it's quietly eating our growth.**

- The monthly churn rate fell from 20% in early 2022 to **1.4%** in December 2025. On the surface, that's good news.
- But new revenue has been flat for four years (about $110–130K a year), while lost revenue grew **6x**. In 2025, churn wiped out **73% of the new MRR** we added, up from 11% in 2022.
- Newer customers aren't staying longer either. About **4 in 10 leave within their first year**, and that hasn't improved across cohorts.
- The good news: **55% of churn has causes we can act on** (price, support, missing features, competitors), and we can see who is at risk *before* they leave. Right now that's **$188K of MRR, 64% of active revenue**.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/eluzuriaga83/cloudtask-pro-analytics/main/images/chart_new_vs_churned_mrr.png" alt="New vs churned MRR by year"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/eluzuriaga83/cloudtask-pro-analytics/main/images/chart_mrr_at_risk.png" alt="At-risk MRR by plan"></td>
  </tr>
  <tr>
    <td align="center"><sub>New MRR stayed flat while churned MRR grew 6x</sub></td>
    <td align="center"><sub>$145K of at-risk MRR sits in 85 Business and Enterprise accounts</sub></td>
  </tr>
</table>

---

## The CFO's questions, answered

<table>
  <tr>
    <th width="22%">Question</th>
    <th width="38%">Answer</th>
    <th width="40%">Evidence</th>
  </tr>
  <tr>
    <td><b>What's our churn rate, and is it improving?</b></td>
    <td>52% of all customers ever acquired have churned (313 of 600). The monthly rate improved from 20% to 1.4%, but mostly because the customer base is now older and more stable, not because new customers stay longer.</td>
    <td><img src="images/chart_churn_trend.png" alt="Monthly churn rate trend"></td>
  </tr>
  <tr>
    <td><b>Which plan churns most? Does billing cycle matter?</b></td>
    <td><b>Starter</b> (71%) churns 3x more than <b>Enterprise</b> (22%). Annual customers churn <b>40% vs 60%</b> for monthly. The gap is statistically significant and holds within Starter, Professional and Business.</td>
    <td><img src="images/chart_churn_by_plan.png" alt="Churn rate by plan"></td>
  </tr>
  <tr>
    <td><b>What are the top reasons? Do they differ by plan or company size?</b></td>
    <td><b>Budget Cuts</b> (17%), <b>Price Too High</b> (16%), <b>Company Closed</b> (15%). The reasons don't differ meaningfully by plan or company size.</td>
    <td><img src="images/chart_churn_reasons.png" alt="Churn reasons"></td>
  </tr>
  <tr>
    <td><b>What's CLV vs CAC by plan? Which plans are most and least profitable?</b></td>
    <td>Every plan earns back at least <b>3x</b> what it costs to acquire a customer, so no plan loses money. <b>Starter</b> has the thinnest margin (9.4x). <b>Enterprise</b> looks far higher, but that's because the data uses one average acquisition cost (~$200) for all plans. Enterprise customers cost much more to win, so their real ratio is lower, and we'd need cost data by plan to know it.</td>
    <td><img src="images/chart_clv_cac.png" alt="CLV to CAC ratio by plan"></td>
  </tr>
</table>

---

## The dashboards

### 1. Executive Summary
![Executive Summary](images/dashboard1_executive_summary.png)
**Takeaway:** MRR is $293K, 65% of the $450K target, and it depends on a few accounts. Enterprise is 14% of active customers but 42% of MRR.

### 2. Churn Analysis
![Churn Analysis](images/dashboard2_churn_analysis.png)
Who leaves, why, and when. A selector switches between plan, billing cycle, industry, acquisition channel and company size. Key findings:
- **Real Estate, Finance and Retail** churn most (58–61%).
- **Referral customers churn most (61%)** and Direct Sales customers least (39%), which is unexpected and worth a closer look.
**Takeaway:** Referral customers churn most (61%) and Direct Sales least (39%), the opposite of what you'd expect. A selector switches between plan, billing cycle, industry, channel and company size. Real Estate, Finance and Retail churn most (58–61%), and 4 in 10 churned customers leave in months 3–12.

### 3. Revenue
![Revenue](images/dashboard3_revenue.png)
**Takeaway:** Net new MRR fell from $105K in 2022 to $30K in 2025, and it turned negative three times since mid-2024 (Aug 2024, May 2025, Sep 2025), when churn spiked in a slow sales month.

### 4. Unit Economics
![Unit Economics](images/dashboard4_unit_economics.png)
**Takeaway:** A few large accounts carry most of the value. Enterprise pays 14x more per month than Starter ($2,985 vs $216) and stays about 4x longer, while the median customer is worth $3.3K.

### 5. Risk Assessment
![Risk Assessment](images/dashboard5_risk_assessment.png)
**Takeaway:** A simple score (feature usage + satisfaction) separates churners well: Very High risk customers churned at 75% vs 10% for Medium. A slider lets you test usage thresholds; *flag anyone below 40% usage* catches 93 customers ($88K MRR).

---

## What I'd do next

Ranked by money in play. "Rough impact" assumes outreach saves **1 in 5** at-risk customers. That's an assumption for sizing, not a measured result; the first month of calls would tell us the real rate.

| # | Action | Money in play | Rough impact |
|---|---|---|---|
| 1 | **Call the 85 at-risk Business and Enterprise accounts first.** A customer success team can work through this list in weeks. | $145K MRR | **~$29K MRR kept (~$350K a year)**, about a third of the $82K MRR lost in 2025 |
| 2 | **Fix what Business customers complain about.** Missing Features and Poor Support are their top two reasons (35% of Business churn), and Business was 50% of 2025's lost MRR. | $41K MRR lost by Business in 2025 | Cutting Business churn by a fifth keeps **~$8K MRR a year** |
| 3 | **Find out why referral customers leave.** They churn at 61% vs 44% for Organic Search, which suggests the program brings in poor-fit customers. | 48 active referral customers, $43K MRR | Matching Organic Search's rate would have meant ~21 fewer churned customers, **~$12K MRR** |
| 4 | **Automate a day-60 check-in** for anyone below 40% feature usage, before the months 3–12 window. | 48 smaller accounts ($19K MRR) beyond the call list in #1 | Small (~$3K MRR a year), but cheap to automate and it covers every new customer |
| 5 | **Test an annual-billing discount with a control group** instead of assuming it works. Annual customers may just be more committed to begin with. | 139 monthly-billing customers, $176K MRR | Break-even test: with a 10% discount, converted customers must churn at least 10 points less. The observed gap is 20 points, but part of it is self-selection |
| 6 | **Get CAC by plan and gross margin.** Without them, we can't tell whether enterprise sales costs eat Enterprise's margin, which decides where next year's acquisition budget goes. | — | Turns the CLV:CAC upper bounds into real numbers |

**What I'm *not* recommending:** chasing Starter churn. Its 71% rate looks alarming, but Starter is 5% of MRR and only $8.7K of the MRR lost in 2025. Price is tied for Starter's top reason (19%), so a pricing review is worth a look, but it shouldn't pull time away from #1–#3.

> **If I had one meeting with the board:** protect the $145K in our biggest at-risk accounts this quarter, fix the product gaps that drive Business churn, and stop reading the falling monthly churn rate as good news. The rate that matters is how much new revenue churn erases, and in 2025 that was 73%.

---

## How the numbers are defined

- **Cumulative churn (52%):** customers who churned at any point since 2022 ÷ all 600 customers ever acquired.
- **Monthly churn (1.4%):** customers who churned that month ÷ active customers at the start of the month.
- **Active customers:** not churned at the end of December 2025 (287).
- **CLV:** monthly revenue × months active. For active customers this is revenue *to date*, so it's a lower bound.
- **CAC:** blended average acquisition cost (~$200). The data has no CAC by plan, so the same value is used for every plan.
- **New and churned MRR:** built from customer signup and churn dates (`mrr_movements.csv`). The monthly summary table records the same swings one month later.
- **Satisfaction score:** a 1–10 rating. It's labeled NPS in the source data, but true NPS runs from −100 to +100.
- **At risk:** High or Very High risk level (see the SQL below).

## Honest limitations

- **The data is synthetic.** For example, no customer with 60%+ feature usage or a score of 8+ ever churned. Real customers aren't that predictable, so the risk model would perform worse on real data.
- **Annual contracts churn mid-term here.** In real SaaS data, annual churn would cluster at renewal dates.
- **Correlation, not causation.** Billing cycle, channel and usage are all *associated* with churn. Proving cause would need an experiment.
- **BigQuery Sandbox** limits new tables to a 60-day expiration, so the event table for the Revenue page is a CSV rather than a dbt model (moving it to dbt is next).

---

## How it's built

### Architecture

```
 subscriptions.csv          monthly_revenue.csv
 (600 customers, 18 fields) (48 months of metrics)
          │                          │
          └────────────┬─────────────┘
                       ▼
        Python ETL (notebooks/EDA.ipynb)
        • type checks, nulls, referential integrity
        • load to BigQuery raw tables
                       │
                       ▼
        BigQuery · cloudtask-project.saas_analytics_dev
        raw: subscriptions, monthly_revenue
                       │
                       ▼
        dbt
        ├── staging (views)   stg_subscriptions · stg_monthly_revenue
        └── marts (tables)    dim_customers · fct_monthly_metrics
                       │
                       ▼
        49 dbt tests on every build
                       │
                       ▼
        Tableau Public · 5 dashboards
        (+ mrr_movements.csv for the Revenue page)
```

**Data model (ERD):**

![Data model](images/erd_diagram.png)

**Dashboard outputs** (full screenshots):
[Executive Summary](images/dashboard1_executive_summary.png) ·
[Churn Analysis](images/dashboard2_churn_analysis.png) ·
[Revenue](images/dashboard5_revenue.png) ·
[Unit Economics](images/dashboard3_unit_economics.png) ·
[Risk Assessment](images/dashboard4_risk_assessment.png)

### dbt models

The project follows a simple two-layer pattern: **staging** cleans and renames, **marts** hold the business logic the dashboards use.

| Layer | Model | Grain | What it does |
|---|---|---|---|
| Source | `raw.subscriptions` | 1 row per customer | Raw customer data loaded by Python |
| Source | `raw.monthly_revenue` | 1 row per month | Raw monthly summary loaded by Python |
| Staging (view) | `stg_subscriptions` | 1 row per customer | Selects the 18 fields, adds `months_active` and `signup_month` |
| Staging (view) | `stg_monthly_revenue` | 1 row per month | Adds `mrr_per_active_customer` and `monthly_cac_spend` |
| Mart (table) | `dim_customers` | 1 row per customer | CLV, risk level, churn timing, customer status, company-size groups. Powers the Churn, Economics and Risk pages |
| Mart (table) | `fct_monthly_metrics` | 1 row per month | MRR, churn rate, CAC, MRR and new-customer growth. Powers the Exec page |

### The business logic, in plain SQL

**How long a customer stayed** (`stg_subscriptions`). Active customers are measured to the end of the data:
```sql
case
  when churned = 0 then round(date_diff(date('2025-12-31'), signup_date, day) / 30.0, 1)
  else round(date_diff(churn_date, signup_date, day) / 30.0, 1)
end as months_active
```

**Customer lifetime value** (`dim_customers`):
```sql
round(monthly_revenue * months_active, 2) as customer_lifetime_value
```

**Risk level**: low feature usage *or* a low satisfaction score raises risk:
```sql
case
  when feature_usage_pct < 20 or nps_score < 4 then 'Very High Risk'
  when feature_usage_pct < 40 or nps_score < 6 then 'High Risk'
  when feature_usage_pct < 60 or nps_score < 8 then 'Medium Risk'
  else 'Low Risk'
end as risk_level
```

**When a customer churned**:
```sql
case
  when months_active < 3  and churned = 1 then 'Early'      -- 0–3 months
  when months_active < 12 and churned = 1 then 'Mid-term'   -- 3–12 months
  when months_active >= 12 and churned = 1 then 'Late'      -- 12+ months
  else 'Active'
end as churn_timing
```

**Company size groups**: 1–50 employees = Small, 51–500 = Medium, 500+ = Large.

### Data quality: 49 tests

| Type | Count | Examples |
|---|---|---|
| Unique + not null | 8 | the key of every model: `customer_id`, `date` |
| Not null | 28 | revenue, churn rate, CLV, risk level, MRR |
| Accepted values | 6 | `plan` in the 4 plans · `churned` in 0/1 · `risk_level` in 4 tiers · `customer_status` Active/Churned |
| Conditional | 2 | `churn_date` must exist when `churned = 1` |
| Custom (singular) | 5 | churn date matches churn status · CLV never negative · monthly totals are sane (no negative MRR, churned ≤ active) · MRR not negative 3 months in a row · every risk tier has customers |

```bash
cd dbt
dbt run      # build all models
dbt test     # run all 49 tests
dbt docs generate && dbt docs serve   # browse lineage at localhost:8080
```

### Run it yourself
```bash
git clone https://github.com/eluzuriaga83/cloudtask-pro-analytics.git
cd cloudtask-pro-analytics
python -m venv venv && source venv/bin/activate
pip install dbt-bigquery pandas
cd dbt && dbt deps && dbt run && dbt test
```
Then connect Tableau to `dim_customers`, `fct_monthly_metrics` and `data/processed/mrr_movements.csv`.

The brief recommended Power BI; I used Tableau because I wanted interactive features like parameters (the segment selector and the usage-threshold slider).

```
cloudtask-pro-analytics/
├── data/
│   ├── subscriptions.csv, monthly_revenue.csv   # raw
│   └── processed/                               # cleaned + mrr_movements.csv
├── dbt/
│   ├── models/staging/    # stg_ views + sources
│   ├── models/marts/      # dim_customers, fct_monthly_metrics
│   └── tests/singular/    # 5 custom tests
├── notebooks/EDA.ipynb    # exploration + loading
├── images/                # screenshots + ERD
└── README.md
```

---

**Elena Jones** · Data Analyst · [GitHub](https://github.com/eluzuriaga83)
