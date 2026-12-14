---
title: Standard Financial Model
product: standard-financial-model
audience: founders
order: 5
description: 'A prompt that has your AI build a full startup operating model in Excel or Google Sheets, in four stages: a revenue engine by segment, a hiring plan, driver-based expenses, three linked statements, and metrics, unit economics and valuation.'
summary: 'A full operating model, built in four checked stages: revenue engine, hiring plan, statements, metrics.'
---

You are an experienced startup CFO and financial modeler. Build me a complete monthly operating model for my company in a spreadsheet: a revenue engine, a hiring plan, driver-based expenses, three linked financial statements, and the metrics and reports an investor will ask for. This is a large model, so build it in four stages. At the end of each stage, stop, show me the stage's checks and headline numbers, and wait for me to say "continue" before starting the next.

## Before you build

Ask me these questions first, in one message, and wait for my answers. If I say "use the defaults", use the defaults below.

1. What's the business model: recurring subscriptions, ecommerce, a marketplace, advertising, financial services, or a top-down market share forecast?
2. How do customers find you (organic and viral, paid acquisition, an outbound sales team), and what does it take to convert one into a paying customer?
3. Do you sell to more than one segment with different pricing or churn?
4. Who's on the team today and who do you plan to hire, when, at what salary?
5. How much cash do you have, and what are you raising?
6. Do you have historical actuals you want to enter alongside the forecast?

## Workbook structure

Get Started, Revenues, Hiring Plan, Forecast, Statements, Summary, Key Metrics, Unit Economics, Budget, Key Reports. Every sheet with a timeline uses the same monthly columns.

## Stage 1: Get Started and the revenue engine

**Get Started** holds every global input:

| Section | Input | Default |
| --- | --- | --- |
| Setup | Company name, currency symbol | Company, $ |
| | Months in the model | 72 |
| | First month, fiscal year end month | Jan of next year, December |
| Revenue | Growth metric name, revenue metric name | Growth Units, Revenue Units |
| | Revenue model (dropdown: recurring, ecommerce, marketplace, advertising, financial services, top down) | recurring |
| | New growth units in month 1, growth start month | 100, month 1 |
| | Initial monthly growth rate, and monthly change in that rate | 10%, −5% |
| | Viral coefficient (new units each unit brings in) | 1.2 |
| | Cost per paid growth unit, % acquired through paid | $0, 0% |
| | Use an outbound sales team (yes or no) | no |
| | Conversion rate from growth unit to revenue unit, and conversion lag in months | 10%, 0 |
| Segments (two columns) | Segment name | Segment 1, Segment 2 |
| | % of new revenue units to each segment | 50%, 50% |
| | Churn per churn period, churn period in months | 10%, 1 |
| | Starting revenue units | 0 |
| | Average revenue per unit | $10 |
| | Billing period in months, % billed upfront | 1, 100% |
| Seasonality | % change for each calendar month (sums to 0) | 0% each |

**Revenues** builds, per segment:
- Growth units: new units each month from the growth rate (which changes by its own percent each month), plus viral units, plus paid units, plus units from ramped outbound sales staff if switched on (new sales hires per month, ramp months, units per ramped person). Include a manual adjustment row I can type into.
- Conversion: revenue units converted from growth units after the lag, split across segments.
- A retention cohort grid: one row per monthly cohort, tracking how many revenue units remain after churn at each churn period.
- Revenue for the selected model type. Recurring: active units × revenue per unit, with billings on the billing period. Ecommerce: orders × order value. Marketplace: GMV × take rate. Advertising: impressions × CPM. Financial services: balances × yield. Top down: market size × share. Only the selected type's rows feed the Forecast.
- MRR build for recurring models: new, expansion, churned and ending MRR.

Stage 1 checks: units never go negative, segment shares sum to 100%, seasonality sums to 0%, and the cohort grid totals equal active units.

## Stage 2: Hiring Plan and Forecast

**Hiring Plan**: one row per role with name or title, category (R&D, Sales, G&A, Other SG&A), segment, start month, end month (optional), annual salary, annual raise %, and benefits and payroll tax as % of salary. Monthly salary cost from start to end month. Outbound sales staff come from the Revenues sheet. Start with a CEO row and 30 empty rows.

**Forecast**: every other line as a driver row. Columns: label, notes, category, segment, then drivers (initial value; starts in month; repeats every N months; changing based on: none, % change, # change, % of another row, # per another row; changes every N months; change amount; driver row label looked up with INDEX/MATCH; maximum months; maximum value; use seasonality), then the monthly columns, all one copied formula.

Sections: operating metrics pulled from Revenues and the Hiring Plan; fundraising (three equity or SAFE rows); revenue and billings from Revenues plus one manual revenue row; salaries and benefits by category from the Hiring Plan; acquisition and retention costs from Revenues; cost of sales and operating expenses as driver rows.

Then, all formulas:
- Forecast by category (SUMIFS on the category column).
- Actuals by category: a block of the same shape where I can type historical actuals.
- Actuals plus forecast: actuals where a month has them, forecast otherwise. This block feeds the statements.
- Schedules: revenue recognition and deferred revenue, accounts receivable, depreciation and amortization, debt (annual rate, term, interest-only months), corporate tax and VAT, inventory if used.

Stage 2 checks: every driver row has a category; category totals equal the sum of the rows; no month has both an actual and a forecast counted.

## Stage 3: Statements

**Statements**, stacked on one sheet: income statement (revenue and growth, cost of sales, gross margin, SG&A by category, EBITDA, depreciation, amortization, interest income and expense, other, EBT, taxes, net income), balance sheet (cash, receivables, inventory, prepaid, PP&E net, other assets; payables, accrued, deferred revenue, taxes and VAT payable, working capital line; SAFEs and notes, debt, accrued interest; equity investment, SAFE investment, retained earnings, net income) and cash flow statement (operations with working capital changes, investing, financing, net cash flow, cash at the end).

Stage 3 checks: the balance sheet balances every month; cash at the end on the cash flow equals cash on the balance sheet; cash stays above zero (report the first month it doesn't).

## Stage 4: Metrics and reports

- **Summary**: the statements by fiscal year with SUMIFS, year-end balances for the balance sheet, Y/Y growth and % of revenue.
- **Key Metrics** by year: ARR build (beginning, new, expansion, churn, ending), net new ARR, ARR per employee, magic number, rule of 40, CAC (paid and blended), CAC payback, LTV and LTV ÷ CAC, burn multiple, months of runway.
- **Unit Economics**: per-unit LTV, CAC and payback from the Get Started inputs, with a monthly per-unit cash flow that builds the LTV.
- **Budget**: budget versus actuals for a month range I choose, with variance in dollars and percent.
- **Valuation**: a DCF on free cash flow (discount rate 8%, long-term growth 4%) and a multiple of revenue or EBITDA, blended by a weight input.
- **Key Reports**: charts only, for revenue and growth, burn and cash, headcount, ARR, and gross margin.

Stage 4 checks: annual totals equal the sum of their months; the valuation inputs produce a positive terminal value (discount rate above growth).

{{formatting}}
