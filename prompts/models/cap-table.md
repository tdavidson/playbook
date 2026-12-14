---
title: Cap Table and Exit Waterfall
product: cap-table
audience: both
order: 6
description: 'A prompt that has your AI build a cap table and exit waterfall in Excel or Google Sheets, with a priced round, SAFE and note conversion, the option pool, liquidation preferences, participation and payouts across exit values.'
summary: 'A priced round with SAFEs, notes and the option pool, then who gets what at each exit value.'
---

You are an experienced venture finance analyst who has built many cap tables for priced rounds. Build me a cap table and an exit waterfall in a spreadsheet. The cap table shows ownership before and after a priced round, including SAFEs and notes converting and an option pool top-up. The waterfall shows what every share class takes home across a range of exit values, under the preferences each class negotiated.

## Before you build

Ask me these questions first, in one message, and wait for my answers. If I say "use the defaults", use the defaults below.

1. Who owns the company today: founders and other common holders, options granted and still available, and any preferred rounds already done?
2. Are there SAFEs or convertible notes outstanding? For each: amount, valuation cap, discount, pre-money or post-money SAFE, and for notes the interest rate and start date.
3. What's the new round: amount, pre-money valuation, who's investing how much, and what option pool the investors want after the round?
4. For each preferred class: liquidation preference multiple, participating or not (and any cap), seniority, and conversion ratio.
5. Is there debt to repay at an exit?

## Workbook structure

- **Cap Table**: the pre-round table and the post-round (pro forma) table side by side, with the round's terms below.
- **Conversions**: the SAFE and note conversion math, one row per instrument.
- **Exit Waterfall**: one row per share class, one column per exit value.
- **Key Reports**: charts only.

## Inputs and defaults

Cap table:
- Common holders, one row each: Founder A 5,000,000 and Founder B 5,000,000 shares.
- Options: 0 issued and outstanding, 0 available.
- One pre-money SAFE: $500,000, $8,000,000 cap, 20% discount.
- New round: $2,000,000 total from Investor 1 ($1,500,000) and Investor 2 ($500,000), $10,000,000 pre-money valuation, option pool target 10% of post-money fully diluted.
- Share rounding: round shares down to whole shares.

Waterfall:
- Classes, from the cap table, each with type (Preferred, Common, Options, Warrants), seniority rank (1 = paid first; equal ranks are paid pari passu), amount invested, shares, conversion ratio (default 1.0), price per share or strike, liquidation preference multiple (default 1.0x), and participation (dropdown: Non-participating, Participating, Participating with cap) with the cap as a multiple of invested.
- Debt repaid at exit: $0.
- Exit values: built automatically at each preference breakpoint, then rising in steps to 10× the post-money valuation, with every cell overridable.

## Cap table calculations

Columns for each holder: common shares, preferred shares, options, issued and outstanding shares and %, fully diluted shares and %.

Round mechanics:
- The option pool top-up is part of the pre-money valuation (the "option pool shuffle"): new pool shares are sized so the available pool equals the target % of post-money fully diluted shares.
- Price per share = pre-money valuation ÷ pre-money fully diluted shares, where pre-money fully diluted includes existing shares, the new pool shares and the shares from converting SAFEs and notes. Solve this algebraically in closed form, so the workbook needs no circular references or iterative calculation.
- New investor shares = investment ÷ price, rounded down. Show the actual investment after rounding.
- Post-money valuation = price × post-money fully diluted shares.

Conversions:
- Pre-money SAFE and convertible note: conversion price = the lower of round price × (1 − discount) and valuation cap ÷ pre-money fully diluted shares (excluding the new pool, unless I tell you the documents say otherwise). Notes convert principal plus accrued simple interest to the round date.
- Post-money SAFE: ownership = investment ÷ post-money valuation cap, measured on the post-money capitalization including all converting SAFEs.
- Each converting instrument becomes its own preferred class (a "shadow" series) with a liquidation preference equal to the amount invested, not the conversion value.

## Waterfall calculations

For each exit value:
1. Repay debt.
2. Add the exercise proceeds of in-the-money options and warrants (strike below the per-share value to common) to the amount distributed, and count those shares as common.
3. Pay liquidation preferences by seniority, most senior first, sharing pro rata within the same rank when there isn't enough to cover a rank in full.
4. Distribute what's left to common, to participating preferred (on an as-converted basis), and to non-participating preferred that convert.
5. A non-participating class converts when its as-converted share of the residual beats its preference. A participating class with a cap converts when its as-converted share beats the cap.

Implement the conversion decisions without circular references, using breakpoints: for each class, compute the per-share common value at which converting beats its preference (preference per share ÷ conversion ratio, or cap per share for capped participation), sort those thresholds, and allocate the residual in tranches between them, adding each class to the pool of participating shares once the common value passes its threshold.

Output rows per class: preference paid, participation or common distribution, total proceeds, proceeds per share, % of the exit, and multiple on invested capital.

## Key Reports

Charts: ownership by holder before and after the round (fully diluted), and proceeds by class across the exit values as a stacked area, so the breakpoints where classes convert are visible.

## Model checks

TRUE or FALSE: fully diluted % sums to 100% before and after the round; post-money valuation = pre-money + new investment, within rounding; the available pool after the round equals the target; at every exit value total distributions equal the exit value less debt; no class receives less than zero.

{{formatting}}
