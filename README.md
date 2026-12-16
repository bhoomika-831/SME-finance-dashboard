# SME Finance Dashboard (Power BI)

A 6-page Power BI dashboard that gives a small business owner one place to see sales, receivables, cash flow, payables, profitability and budget performance. It is built on sample data for a fictional UAE business, so no real company information is used.

**Tools:** Power BI, DAX, Power Query, Excel
**Data:** 4,200+ sample records, in AED, covering Jan 2025 to Dec 2026

## Business problem

Small businesses often track money across separate spreadsheets. That makes it hard to answer simple questions:
- Which products actually make money?
- Which customers are paying late?
- Is cash going up or down?
- Are we spending more than we planned?

This dashboard answers those questions on one set of linked pages, with a date filter on each page.

## Dashboard pages

### 1. Overview
Headline numbers for the business: **6.16M revenue, 219.61K profit and 231.13K cash balance**. It shows monthly revenue and profit trends, and revenue by product.

![Overview](Page1.png)

### 2. Receivables
Tracks money customers owe. It shows overdue amount (61.84K), the number of overdue invoices (13), the late invoice rate (47.69%) and total outstanding (461.68K). It also lists the top 5 overdue customers and a detailed invoice table.

![Receivables](Page2.png)

### 3. Cash Flow
Compares cash in (5.70M) with cash out (5.72M) by month, which gives a net cash flow of -18.87K. It also breaks cash out down by type (supplier payments, salaries, rent and others) and tracks the cash balance over time.

![Cash Flow](Page3.png)

### 4. Payables
Tracks money the business owes suppliers. It shows 223.19K outstanding across 5 unpaid bills, with 35.43K overdue and the amount due in the next 30 days. It breaks payables down by supplier and by status (open or overdue).

![Payables](Page4.png)

### 5. Profitability
Shows gross profit (2.27M) and gross margin (36.81%) by product and by emirate, with a product-level table of revenue, direct cost and margin.

![Profitability](Page5.png)

### 6. Budget vs Actual
Compares total expenses (2.05M) with total budget (2.04M) by category and by month, with a variance table that shows which categories are over or under budget.

![Budget vs Actual](Page6.png)

## Key findings

- **The biggest product is not the most profitable.** IT Equipment brings in the most revenue (about 2.5M) but has the lowest gross margin at 26.80%. Safety Gear has the highest margin at 52.62%.
- **Dubai drives the profit.** Dubai accounts for 55.77% of gross profit, followed by Abu Dhabi at 28.53%.
- **Late payments are a real problem.** 47.69% of invoices are paid late, with 61.84K overdue across 13 invoices. Falcon Logistics (Demo) has the largest overdue balance.
- **Cash is slightly negative.** Cash out (5.72M) is higher than cash in (5.70M), so net cash flow is -18.87K.
- **Spending is close to budget.** Total expenses are 5,690 over the 2.04M budget. Rent (+7,760), Transport (+3,908) and Software (+1,673) are over budget, while Salaries, Marketing and Utilities are under.

## How it was built

1. **Data preparation (Power Query):** loaded and cleaned the source tables (invoices, bills, cash transactions, expenses, budget and sales) and set up a date table.
2. **Data model:** linked the tables so one date filter works across every page.
3. **DAX measures:** wrote measures for revenue, gross profit, gross margin %, overdue amounts, late invoice %, net cash flow, payables outstanding and budget variance.
4. **Visuals:** built KPI cards, trend lines, bar and donut charts, and detail tables, with a date slicer on each page.

## Files

- `SME Finance Dashboard.pbix`: the Power BI file. Open it in Power BI Desktop to see the model, DAX measures and Power Query steps.
- `Page1.png` to `Page6.png`: screenshots of each dashboard page.

## Note

All customers, suppliers and figures are sample data created for this project and do not represent a real business.
