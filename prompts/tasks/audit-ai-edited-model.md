---
title: "Audit a model after AI edits it"
summary: "Check a spreadsheet model that AI changed: what moved, what broke, and which numbers to test by hand."
audience: [founders, funds, finance-teams]
---

I'm attaching a financial model that was edited with AI. I need you to audit it before I rely on it. Don't fix anything yet; report first.

1. List every sheet and what it does in one line. Name the input cells and the main outputs.
2. Look for the errors AI edits usually cause:
   - hardcoded numbers where a formula used to be, or a formula that stops partway down a column
   - ranges that no longer cover every row (a SUM that misses the last period, a lookup range that's too short)
   - references to the wrong row, period or sheet, especially off by one
   - signs flipped between cash in and cash out
   - units mixed up (monthly vs annual, thousands vs units, percent vs decimal)
   - circular references, and any iteration setting that hides one
3. Check that the model ties: the balance sheet balances in every period, cash on the balance sheet matches the cash flow, and totals equal the sum of their parts.
4. Pick three outputs that matter most and show how I can check each one by hand from the inputs, with the arithmetic written out.

Give me a table of findings with the cell reference, what's wrong, how sure you are, and the fix you'd make. Then wait for me to say which fixes to apply.
