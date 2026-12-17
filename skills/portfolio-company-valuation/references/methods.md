# Methods

Three methods, weighed into one enterprise value, then bridged to equity and allocated to the share classes. Which ones apply depends on the company.

| Company | Calibration to last round | Market multiples | DCF |
| --- | --- | --- | --- |
| Pre-revenue | Primary | Not meaningful | Rarely credible |
| Early revenue, forecast under two years | Yes | Primary (NTM or trailing revenue) | Leave out, say why |
| Scaling, credible three- to five-year forecast | Yes | Yes | Yes |
| Profitable or near it | Yes | Yes (revenue and EBITDA) | Yes, weighted higher |

The fund's valuation policy overrides this table where it says more.

## Calibration to the last round

The last arm's-length round is a market transaction in the company's own shares, so it's the best single piece of evidence at its date. Calibration makes the model agree with it, then lets the model move as the evidence moves.

1. **Back-solve at the round date.** Find the equity value that, run through the allocation (below), produces the round's price per share for the class issued. A post-money valuation is not the equity value: preferred shares carry rights that common shares don't, so the implied total equity value is usually lower than price × fully diluted shares.
2. **Read the implied inputs.** From that equity value, bridge back to enterprise value and divide by the company's revenue at the round date (trailing or NTM, matching the comps). Compare that implied multiple with the comps' median at the same date. The gap is the calibration adjustment: the premium or discount the market applied to this company against its peers.
3. **Roll forward.** At the quarter end, apply the calibration adjustment to the comps' multiple as of the quarter end, and multiply by the company's revenue as of the quarter end. Where the company's growth or margin has moved materially against plan since the round, adjust the premium or discount and say why.
4. **Pre-revenue companies.** Hold the back-solved value, then adjust for milestones met or missed (product, regulatory, key hires, customers), for time elapsed against cash runway, and for any new financing evidence. Describe each adjustment and its size.

A round more than 12 months old, a down-round environment, or a round with unusual terms (large liquidation preferences, ratchets, an inside-only round) carries less weight. Say so.

## Market multiples

1. **Choose the comps.** Five to fifteen public companies with the same business model, and as close as possible on growth, gross margin and scale. Add recent private transactions in the sector if the person supplies them. Record why each comp is in the set.
2. **Pick the metric.** EV / NTM revenue for growth companies, EV / trailing revenue when no forecast exists, EV / EBITDA for profitable ones. Use the same metric for the comps and the company.
3. **Price as of the quarter end.** Enterprise value = market capitalization + debt + preferred + minority interest − cash, all at the quarter end. Name the data source.
4. **Place the company in the range.** Start from the median and move toward the upper or lower quartile on growth, retention and margin against the set. A regression of multiple on growth across the comps is a good check when the set is big enough.
5. **Apply the calibration adjustment** from the last round (above). Don't stack a separate private-company discount on top of a calibrated multiple; the calibration already holds it.

## DCF

Use it when the company has a forecast the partners believe in for at least three years.

1. **Forecast** revenue, gross margin, operating expenses, capital expenditure and working capital, year by year, from the company's plan. Note where you changed the plan and why. Management plans tend to be optimistic; the discount rate covers that in part, not entirely.
2. **Discount rate.** Venture-stage rates reflect the risk that the plan doesn't happen. Typical ranges, from the AICPA guide on valuing portfolio company investments of venture capital and private equity funds: startup 50 to 70%, first stage 40 to 60%, second stage 35 to 50%, later stage or pre-IPO 20 to 35%. Pick within the range by how proven the business is, and state it.
3. **Terminal value.** An exit multiple on the final year (from the comps, consistent with the market method) or a perpetual growth rate at a mature cost of capital. Show both as a check. If terminal value is more than 80% of the total, say so in the memo, because the DCF then rests mainly on that one assumption.
4. **Calibrate.** Set the discount rate that makes the DCF match the last round at its date, then hold it at the quarter end unless the company's risk has changed.

## Reconciliation

Weigh the methods into one enterprise value. A typical weighting for a revenue-stage company is market 50 to 70%, DCF 0 to 30%, calibrated last round the rest. State the weights and the reason. If the methods disagree by more than 30%, find out why before weighing them.

## Equity bridge

Equity value = enterprise value + cash and equivalents − debt − debt-like items (accrued interest, deferred revenue only when it's financing in substance, unpaid transaction costs). Use quarter-end balances. SAFEs and convertible notes are converted in the allocation, not subtracted here, unless they will clearly be repaid in cash.

## Allocation to share classes

The fund's shares are worth their share of the equity value under the company's preference stack, not equity value × ownership.

- **Current value method**: allocate as if the company were sold today at the equity value, through the waterfall. Use it when an exit is near or the company is late stage.
- **Scenario waterfall (PWERM)**: three or four exit scenarios (downside, base, upside, and a failure case), each with a value, a date and a probability; run the waterfall in each, discount to the quarter end, and weigh by probability. Use it for most venture-stage companies, since it captures the value of preferences in bad outcomes.
- **Option pricing method**: the standard for early-stage companies with a long, uncertain path to exit. Use it only if the person asks for it or the fund's policy requires it, and note that it needs a volatility and a time to exit.

In each waterfall: liquidation preferences in order of seniority, participation and caps, conversion when common is worth more than the preference, options and warrants exercised when in the money, SAFEs and notes converted on their terms. Discounts for lack of marketability, if the policy uses them, apply to the fund's shares after allocation and are stated separately.

## Range and sensitivities

Show how the fund's value moves with the two inputs that matter most: usually the multiple and NTM revenue, or the discount rate and the terminal multiple. The range is the band those sensitivities produce for reasonable inputs. The proposed mark sits inside it.

## When last quarter's support was one multiple

Many funds start from a one-page rationale: ARR × a chosen multiple × the fund's ownership percentage, with the multiple taken from published survey ranges. Treat that as last quarter's method and carry its useful parts forward (the KPI, the source of each figure, the reasoning for where the company sits in the range), then close these gaps and say in the memo that the method was extended and why:

- **A range, not a citation.** Survey and blog ranges are a cross-check. The multiple comes from named public comps priced at the quarter end, adjusted for the company's growth, margin, scale and retention against them, and private transactions where the person has them.
- **Top of the range needs evidence.** Placing a company at the high end requires showing it beats the comps on the drivers that set the multiple (usually growth and profitability, often net retention). Fast growth alone rarely gets a private company the top public multiple, since a private, smaller, less liquid company usually trades below its public peers.
- **The KPI's date.** The figure must be as of the quarter end, or the nearest figure known at that date. A board deck or update delivered after the quarter end can be used for a quarter-end figure only if it reports that date's actual; it can't bring in later results.
- **Equity value × ownership is not the fund's value.** The multiple gives an enterprise value. Bridge it to equity value with quarter-end cash and debt, then allocate through the preference stack, since the fund's preferred shares and the common don't share pro rata (see the allocation section). State whether ownership is on issued or fully diluted shares.
- **Calibrate it.** Check that the same method, at the last round's date and metrics, reproduces the round price. If it doesn't, the gap is part of the roll-forward.
- **Show the range.** A single point with no sensitivity gives the auditor nothing to test.
