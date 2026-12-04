# Progress Log

## Day 1 - 4 Dec 2026
- Set up repo and downloaded the Kaggle Churn Modelling dataset: 10,000 rows and 14 columns.
- Built a Checks sheet: 0 blank cells, 0 duplicate CustomerIds, age 18 to 92, credit score 350 to 850.
- First findings: 2,037 customers left (churn rate 20.37 percent) and 3,617 customers have zero balance.
- Tool note: built in Google Sheets because the college Excel licence and OneDrive were unavailable. Exported to .xlsx.

## Day 2 - 4 Dec 2026
- Added helper columns to Clean data: AgeGroup, BalanceGroup, CreditBand and Status.
- Added checks that all four new columns are filled for 10,000 rows.
- Fixed an off-by-one fill error in CreditBand by checking formulas against the credit scores.

## Day 3 - 4 Dec 2026
- Built pivot tables for Geography, Gender and AgeGroup with customers, churned count and churn rate.
- Country: Germany churn is 32.44 percent vs 16.15 percent in France and 16.67 percent in Spain.
- Gender: female churn is 25.07 percent vs 16.46 percent for male.
- Age: churn is 56.04 percent for ages 50 to 59 and 30.79 percent for ages 40 to 49, versus under 11 percent below 40.
- Pivot totals match the Checks sheet: 10,000 customers and 2,037 churned.
