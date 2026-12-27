# Customer Churn Analytics: Statistical Drivers & Retention Strategy

A statistics-first analysis of customer churn using hypothesis testing and
confidence estimation — not a predictive ML model. The goal is to identify
which factors are *genuinely* associated with churn (not just correlated by
chance), quantify how confident we can be in those findings, and translate
that into a prioritized retention strategy.

## Why statistics, not machine learning

Most churn projects jump straight to a predictive model. This one deliberately
doesn't. The focus here is inference: rigorously testing whether observed
patterns in the data are statistically real, and how strong the evidence is,
using classical hypothesis testing rather than a black-box classifier.

## Dataset

[IBM Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d) —
7,043 customers, 21 features (demographics, account details, subscribed
services, billing, and churn status). Public, real-world data.

## Techniques used

| Technique | Purpose |
|---|---|
| Chi-square test of independence | Test association between categorical variables (contract type, payment method, etc.) and churn |
| Welch's t-test | Compare monthly charges and tenure between churned vs. retained customers, without assuming equal variance |
| Levene's test | Check the equal-variance assumption before choosing the correct t-test variant |
| One-way ANOVA + Tukey HSD | Compare monthly charges across 3+ contract type groups, then pinpoint exactly which pairs differ |
| 95% Confidence intervals | Quantify uncertainty around churn rate estimates for key segments, not just report a point estimate |

## Project structure

```
churn_stats_project/
├── data/
│   ├── telco_churn_raw.csv        # original dataset
│   └── telco_churn_clean.csv      # cleaned (11 blank-TotalCharges rows removed)
├── notebooks/
│   ├── 01_eda.ipynb                # data cleaning + exploratory analysis
│   ├── 02_hypothesis_testing.ipynb # chi-square, t-test, ANOVA, confidence intervals
│   └── 03_business_insights.ipynb  # segment risk scoring + retention recommendations
├── outputs/
│   └── figures/                    # exported charts from all notebooks
├── requirements.txt
└── README.md
```

## Key findings

- **Contract type is the dominant churn driver**: month-to-month customers
  churn at 42.7% (95% CI: 41.2%–44.3%) vs. just 2.8% (95% CI: 2.1%–3.6%) for
  two-year contracts — a gap confirmed by non-overlapping confidence intervals.
- **Price isn't the real driver — commitment is.** ANOVA + Tukey HSD show
  two-year contract holders pay *less* per month on average than month-to-month
  customers, yet churn far less. Contract length reduces churn independently
  of price.
- **Churned customers are newer and pay more**: Welch's t-test shows churned
  customers have ~20 fewer months of tenure and pay $13.13/month more on
  average than retained customers (both p < 0.001).
- **Risk compounds**: customers matching multiple high-risk criteria at once
  (month-to-month, electronic check, fiber optic, no add-on services) show
  substantially higher churn than any single factor alone — see
  `03_business_insights.ipynb` for the full breakdown.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_eda.ipynb
```

Run the notebooks in order (01 → 02 → 03); each one saves outputs the next
notebook depends on.

## Scope note

This project is intentionally inferential, not predictive. It does not
include a churn prediction model or train/test split — that direction is
covered in a separate ML project. A natural next step here would be a
controlled experiment (e.g., an A/B test on a contract-upgrade incentive)
to move from statistical association toward causal evidence.
