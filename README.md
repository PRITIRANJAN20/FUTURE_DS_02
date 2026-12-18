# Customer Retention & Churn Analysis

**Future Interns | Data Science & Analytics | Task 2 (2026)**
Author: Pritiranjan Biswal

## Objective
To find out why customers leave a telecom subscription business, which customer
groups are most at risk, how long customers typically stay, and what the
business can do to improve retention.

## Dataset
Telco Customer Churn (Kaggle): 7,043 customers and 21 columns covering
demographics, services, contract, billing and churn status.

## Tools
Python (pandas, matplotlib, seaborn) in Google Colab.

## Data Cleaning
- 11 customers had a blank `TotalCharges`. All were new customers with
  tenure 0 who had not yet been billed, so I filled these with 0.
- No duplicate rows or customer IDs were found.
- Created a 0/1 churn flag to calculate churn rates by group.

## Key Findings
- **Overall churn rate: 26.5%** (about 1 in 4 customers).
- **Contract type:** month-to-month customers churn at 42.7%, compared with
  11.3% (one-year) and 2.8% (two-year).
- **Internet service:** fiber optic churns at 41.9% vs 19.0% for DSL.
- **Payment method:** electronic check users churn at 45.3%, vs 15-17% for
  automatic payment methods.
- **Tenure:** churn falls from 47.4% in the first 12 months to 9.5% after
  4 years. Half of churned customers left within 10 months (median), versus
  38 months for customers who stayed.
- **Revenue impact:** customers who left paid more on average (74.44 vs 61.27
  per month), so churn cost 30.5% of monthly revenue. About 87% of the lost
  revenue came from month-to-month customers.
- **Highest-risk group:** month-to-month + fiber optic + electronic check:
  1,307 customers (18.6% of the base) with a 60.4% churn rate.

## Recommendations
1. Move month-to-month customers to longer contracts with a small incentive.
2. Focus retention effort on the first year, with onboarding and check-ins.
3. Investigate the fiber optic experience (price and service quality) with
   an exit survey.
4. Encourage automatic payments, for example with a small bill credit.
5. Target the highest-risk group first with a retention offer.

## Limitations
- The dataset has no signup date, so cohorts are based on tenure groups
  rather than signup month.
- It has no churn-reason field, so the analysis shows who leaves and when,
  not why. Customer segments also overlap, so these patterns do not prove
  cause.

## Files
- `Customer_Churn_Analysis.ipynb`: full analysis with charts and notes
- `WA_Fn-UseC_-Telco-Customer-Churn.csv`: dataset
