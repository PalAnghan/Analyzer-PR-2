# Analyzer PR-2

An Excel data analysis project built on a sales dataset of 200 orders (Apr 2024 – Mar 2025). It covers conditional formatting, what-if analysis, regression, descriptive statistics, a pivot-style summary and a final dashboard. All results are calculated with formulas, so they update when the data changes.

## Project Files

```
Analyzer-PR-2
├── PR. 2 Analyzer
│   └── PR__2_Analyzer.xlsx
└── README.md
```

## Dataset

The `Dataset` sheet has 9 columns: Customer_ID, Customer_Name, Region, Product_Category, Sales, Quantity, Discount, Order_Date and Profit. I added a `Timestamp` column using `=NOW()`.

## What Is Inside the Workbook

| Sheet | What it does |
|---|---|
| Project Instructions | The given task list |
| Dataset | The raw data plus the timestamp column |
| Top Customers | Total purchase per customer, with the top 10 highlighted using conditional formatting. High-value customers are found using `INDEX`, `MATCH` and filters |
| What-If Analysis | Shows how changing the discount affects total profit, with a scenario table from 0% to 30% |
| Regression | Linear regression of Profit vs Sales (R Square, ANOVA, coefficients) |
| Descriptive Stats | Mean, median, mode, standard deviation, skewness, kurtosis and more, plus a Sales histogram |
| Monthly Growth | Monthly sales with ▲ / ▼ arrows on growth, added through custom number formatting |
| Pivot Summary | Total sales by region and product category |
| Dashboard | Key figures, insights, and bar, line and pie charts |

## Tasks Completed

1. Conditional formatting to highlight the top 10 customers by total purchase
2. What-if analysis of discount against total profit
3. Linear regression (Profit vs Sales)
4. Descriptive statistics on the dataset
5. Up/down arrows on monthly sales growth
6. Timestamp column using `NOW()`
7. High-value customers using `INDEX()`, `MATCH()` and filters
8. Sales summary by region and product
9. Bar, line and pie charts for the main KPIs
10. Dashboard that summarizes the insights

## Key Findings

- Total sales are about 195K with a profit margin of about 35%
- West is the top region by sales and Books is the top category
- CUST015 is the highest-value customer
- Sales and profit have a strong relationship (R Square ≈ 0.60), and every extra 1 of sales adds about 0.35 of profit

## Video Explanation

[Watch the project explanation video](PASTE_YOUR_DRIVE_LINK_HERE)

## Tools Used

- Microsoft Excel
- Functions: `SUMIF`, `SUMIFS`, `COUNTIF`, `INDEX`, `MATCH`, `LARGE`, `RANK`, `SLOPE`, `INTERCEPT`, `RSQ`, `NOW`

## Notes

- The what-if analysis assumes the Sales column is already after discount and the cost stays the same, so any discount change goes directly into profit.
- The pivot summary and regression output are built with formulas.

## Author

**Pal Anghan**
[LinkedIn](https://linkedin.com/in/pal-anghan)
