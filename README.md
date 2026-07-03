# 📡 ISP Subscriber Churn Prediction
### Predicting which internet subscribers will cancel — before they do

---

## Why I Built This

I co-founded and ran **Didehbannet ISP** in Iran for 18 years, serving **100,000+ subscribers** across ADSL, Wi-Fi, point-to-point, and LTE/SIM services across Kerman Province (138,000 km²).

Churn was one of our most expensive operational problems. Each lost subscriber cost us acquisition cost + revenue loss + support overhead. And the frustrating part? **Most churners showed warning signs weeks before leaving** — we just didn't have the tools to act on them systematically.

This project builds what I wish we had at Didehbannet.

---

## Business Problem

In telecommunications, **churn** (subscriber cancellation) is the most costly preventable problem:

- Acquiring a new subscriber costs **5-7x more** than retaining one
- A 5% improvement in retention can increase revenue by **25-95%**
- Most at-risk subscribers show signals **weeks before canceling**

**Goal:** Predict churn probability per subscriber early enough to intervene with targeted retention offers — before cancellation happens.

**Applies beyond ISPs:** SaaS, cloud platforms, streaming services, enterprise software — any subscription product faces this exact problem.

---

## Approach

**Dataset:** 8,000 simulated ISP subscribers with 18 features drawn from real operational experience

**Feature engineering based on domain knowledge:**
- `service_quality_score` — composite of SLA compliance, downtime, unresolved tickets
- `engagement_score` — usage volume + days active
- `payment_health` — late payment history
- `rule_based_risk` — domain-rule flag (high-risk threshold from operational experience)

**Models compared:**

| Model | Notes |
|-------|-------|
| Logistic Regression | Interpretable baseline |
| Random Forest | Handles non-linear feature interactions |
| Gradient Boosting | Best performance on structured tabular data |

**Evaluation:** ROC-AUC + Precision-Recall (churn is imbalanced — accuracy alone is misleading)

---

## Key Findings

1. **SLA compliance is the #1 churn driver** — subscribers with <70% SLA met churn at 2-3x the rate of those with good service quality
2. **First 90 days are critical** — new subscribers churn at the highest rate
3. **Unresolved support tickets** — 2+ unresolved tickets dramatically increases churn probability
4. **Annual contracts** — dramatically reduce churn vs monthly contracts
5. **Engineered features outperform raw features** — domain knowledge adds measurable predictive value

---

## Business Impact

Simulated retention program results:
- **Proactive outreach** to high-risk subscribers (churn prob > 60%)
- **40% acceptance rate** on retention offer ($15/mo discount for 3 months)
- **Estimated net positive ROI** on retention program

---

## Product Recommendations

| Feature | Impact |
|---------|--------|
| Real-time churn risk dashboard for ops team | High |
| Automated SMS/call workflow for high-risk subscribers | High |
| Structured 90-day onboarding program | Medium |
| Auto-escalation for unresolved tickets after 48hrs | High |
| Annual plan incentive engine | Medium |

---

## Tech Stack
`Python` `Scikit-learn` `Pandas` `NumPy` `Matplotlib` `Seaborn`

---

## Files
- `isp_churn_prediction.ipynb` — Full notebook with EDA, feature engineering, modeling, and business impact analysis

---

*Author: Mohamad Boroumand | Co-founder, Didehbannet ISP (100,000+ subscribers, 18 years) | UCSD MSBA 2026*  
*[LinkedIn](https://linkedin.com/in/mohamad-boroumand) | [GitHub](https://github.com/Mboroumand)*
