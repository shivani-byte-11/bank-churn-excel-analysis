# Bank Customer Churn Analysis (Google Sheets and Excel)

An analysis of 10,000 bank customers to find which groups are most likely to leave, and what the bank could test to keep them.

![Dashboard](docs/dashboard.png)

## Key numbers

- 10,000 customers, 2,037 churned (20.37 percent churn rate)
- 3,617 customers (36 percent) have a zero balance
- Data checks: 0 blank cells, 0 duplicate CustomerIds, age 18 to 92, credit score 350 to 850

## What I found

| Group | Churn rate | Note |
|---|---|---|
| Germany | 32.44 percent | France 16.15 percent, Spain 16.67 percent |
| Female customers | 25.07 percent | Male customers 16.46 percent |
| Age 50 to 59 | 56.04 percent | Age 40 to 49 is 30.79 percent, under 40 is below 11 percent |
| Inactive members | 26.85 percent | Active members 14.27 percent |
| 1 product | 27.71 percent | 1,409 of the 2,037 churned customers; 2 products is only 7.58 percent |
| Balance 100K to 150K | 25.77 percent | 987 churned customers; zero balance is 13.82 percent |

Customers with 3 or 4 products show very high churn (82.71 and 100 percent), but these groups are small (266 and 60 customers), so I do not draw conclusions from them.

## Ideas worth testing

These are hypotheses based on patterns in the data, not proven causes.

1. **Re-engage inactive members.** They churn almost twice as often as active ones, and inactivity is visible before a customer leaves.
2. **Look at customers aged 40 to 59.** This group has the highest churn rates, and 40 to 49 alone has 806 churned customers.
3. **Investigate Germany.** Churn is double the other countries, with a similar number of churned customers as France on half the customers. The data cannot say why, so the first step is to find the reason (pricing, service, competition).
4. **Test a second product for single-product customers.** Customers with 2 products churn least. This may be correlation only, so it should be tested with a small trial.
5. **Protect mid-to-high balance customers.** The 100K to 150K group has the most churned customers among those with a balance.

## Limits

- This is a public dataset with no dates, so I cannot see when customers left or how churn changed over time.
- The data shows who leaves, not why. All findings are associations, not causes.
- Age, balance and credit bands are my own choices and could be cut differently.

## How I did it

1. Imported the CSV into Google Sheets, kept an untouched Raw data tab and worked in a Clean data tab.
2. Built a Checks sheet with formulas (COUNTA, COUNTBLANK, UNIQUE, COUNTIF) to test the data.
3. Added helper columns with IFS and IF: AgeGroup, BalanceGroup, CreditBand, Status.
4. Built pivot tables for country, gender, age, products, activity and balance.
5. Built a Dashboard sheet with KPI cards and charts, using VLOOKUP to put balance groups in a logical order.

Tool note: the analysis was built in Google Sheets and exported to `.xlsx`, because I did not have a licensed desktop Excel. The formulas and pivot tables work the same way in Excel.

## Files

- `excel/bank_churn_analysis.xlsx`: the workbook (Raw data, Clean data, pivots, Dashboard, Checks)
- `docs/dashboard.png`: dashboard screenshot
- `docs/progress_log.md`: day-by-day log

## Data source

Kaggle, "Churn Modelling" dataset (shrutimechlearn/churn-modelling). The licence is listed as unknown. The raw CSV is not included in this repo; the workbook contains a copy of the data in the Raw data tab for reproducibility.
