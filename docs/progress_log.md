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

## Day 4 - 4 Dec 2026
- Built pivot tables for NumOfProducts, IsActiveMember and BalanceGroup.
- Products: 1 product has 27.71 percent churn and holds 1,409 of the 2,037 churned customers. 2 products has only 7.58 percent. Groups with 3 or 4 products are small (266 and 60 customers), so I treat them with caution.
- Activity: inactive members churn at 26.85 percent vs 14.27 percent for active members.
- Balance: zero-balance customers churn at 13.82 percent, while the 100K to 150K group churns at 25.77 percent and has 987 churned customers.
- All pivot totals match the Checks sheet: 10,000 customers and 2,037 churned.

## Day 5 - 4 Dec 2026
- Built a Dashboard tab with three KPI cards: 10,000 customers, 2,037 churned, 20.37 percent churn rate.
- Added five charts: churn by country, age group, number of products, member status and balance group.
- Used VLOOKUP to show balance groups in a logical order instead of the pivot's alphabetical order.
- Fixed two label typos in the Checks sheet.

## Day 6 - 4 Dec 2026
- Recoloured the dashboard charts: grey for normal bars and red only for the key finding in each chart.
- Added README with findings, ideas to test and limits of the data.
