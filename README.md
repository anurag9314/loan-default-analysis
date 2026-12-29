# Loan Default Analysis

## Objective
Identify which borrowers are more likely to fall 90+ days behind on repayments within two years.

## Dataset
"Give Me Some Credit" from Kaggle: 150,000 borrowers.

## Tools
Python (pandas, matplotlib), Jupyter Notebook, Power BI

## Data cleaning
- Removed 1 row with age 0
- Flagged 269 rows with late payment codes 96/98
- Filled 29,731 missing incomes with the median and flagged them
- Filled 3,924 missing dependent counts with 0

## Dashboard
![Dashboard](images/dashboard.png)

## Key findings
- Overall default rate: 6.68%
- Age: 11.7% for ages 18-29, 3.1% for 60+
- Credit utilisation: 2.2% at 0-30%, 37.2% above 100%
- 90-day late payments: 4.6% with none, 33.7% with one, 61.7% with three or more (flagged rows excluded)

## Recommendations
- Review applicants with any 90-day late payment more carefully
- Monitor borrowers using over 90% of their credit limit
- Do not use age alone for lending decisions

## Limitations
These are associations, not proof of cause, and each factor was examined separately.