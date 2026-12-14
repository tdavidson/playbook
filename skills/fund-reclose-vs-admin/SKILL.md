---
name: fund-reclose-vs-admin
description: Re-close a fund in Hemrock Portfolio and reconcile every partner's capital to the fund's outside administrator. Tie the fund first, fix every input, verify, then close once.
---

# Fund re-close against the administrator

Goal: at every year-end in scope, each partner matches the fund administrator to within a few dollars on every figure an LP sees (commitment, called, unfunded, paid-in, distributions and ending capital), the fund balance sheet matches line by line, and the app's reports show the same numbers as the ledger. The app does the math, and no year is closed twice.

Ending capital alone is not enough. Called, unfunded, paid-in and distributions are computed separately from the partner capital balances, so a partner can tie on capital and still be wrong on every LP report.

The core rule: **do not close anything until the inputs are right.** Closing year by year while still discovering problems forces reopen and re-close cycles, and hand entries sized on top of an unexplained gap go wrong when the gap is later fixed.

## Standing rules
- Match the administrator at every date through the last closed year, even where it looks wrong. Say so whenever it looks wrong. Corrections start in the current year.
- Let the app do the math: post source events (rounds, marks, notices, exits, transfers) and review what the close calculates. Hand entries only to reproduce a real administrator treatment the app cannot model (for example an administrator carry error), never as a plug.
- Any fund-level gap is an error to explain, however small. Per-partner cent or whole-dollar rounding is the only accepted drift; never book entries to chase it.
- Never change a share price away from the administrator's.
- Stage every change with stage_run, describe it in plain words, and approve only on an explicit yes sent after staging. Confirm the active fund before each call.

## Phase 0: data hygiene (before any comparison)
- One entity per subscriber. List entities and investors in the fund (lp_list_investors, list_entities) and look for near-duplicate names (punctuation, "LLC" vs "LLC,", trusts with and without dates). Merge duplicates (lp_merge_entities) before reconciling, because the administrator has one partner where the app has two.
- Refer to every entity by id in staged steps, never by name.
- Check that the position set (query_lps lp_positions) holds only this vehicle's partners. Look-through or associate members showing as partners of the main fund are a reporting bug.
- Commitment history must be dated as the administrator dates it (initial close, later closes, transfers), not flat from the first date.

## Phase 1: tie the fund total for every year in scope (no closes)
1. Get the administrator's data for this fund: partner allocations by bucket (the capital account roll-forward) and its journal entries, from its connector, data export or reports. Leave out receivable and payable buckets such as capital call receivable, deferred capital calls and distributions payable, so you compare booked capital only. Get monthly totals by bucket, and per-partner cumulative and in-year figures at each year-end.
2. Get the app side: query_ledger on the partner capital lines grouped by month and source, plus income and expense by account.
3. Compare month by month, bucket by bucket: contributions, distributions, management fees, operating income, realized, unrealized, carry. Record every difference over a few cents.
4. Drill into each difference at the source level: the administrator's journal entries by company and asset (unrealized gain, realized gain and cost). Compare cumulative unrealized per company and share class, not period changes, because administrators often reverse and rebook marks.
5. Compare the balance sheet, not just capital: every non-capital account (cash, escrow and holdback receivables, accrued interest, due to or from the GP, payables) against the administrator's general ledger at each year-end.
6. Write the full list of input fixes for all years before changing anything.

## Phase 2: fix partner inputs for all years
- Check commitments and transfers (lp_commitments) against the administrator for every partner and date.
- Capital moves between partners must use sourceType 'contribution', 'distribution' or 'transfer'. 'manual' capital moves are not counted as contributions or distributions in the carry split, which skews it.
- After any commitment or transfer change, list every year that change affects and re-split all of them (reallocate_vehicle) in the same run.
- A transfer moves the whole interest: commitment, called, unfunded, paid-in and distributions history, not only capital. After any transfer, check the receiving and giving partners' called and unfunded against the administrator on the transfer date.
- Check signs on every capital move before staging: a credit to partner capital increases it, a debit decreases it.

## Phase 3: apply and verify each fix before any close
- Apply source fixes in runs that contain no close_period step.
- After each fix, query the ledger and confirm it moved by exactly the expected amount. Then re-run the Phase 1 comparison for the affected months.
- Size any hand entry from the administrator's own figure, not from app balances, because app balances may still carry other gaps.

## Phase 4: close once, then check every partner
- Close through the end of scope in one run (it pauses at the request limit; call approve_action again when list_runs shows paused).
- Expected checks in the run: the GP and a few key LPs at each year-end, and the trial balance.
- Afterwards compare every partner at every year-end to the administrator on each figure, not just ending capital: commitment, called, unfunded, paid-in, distributions, fees, carry and ending capital. Take the administrator side by partner and bucket, and the app side from query_lps (lp_positions, capital_accounts).

## Phase 5: check what LPs actually see
The ledger can be right while reports are wrong. After the close, for every partner:
- LP report cards (lp_live_report) and statements (lp_statement): called, unfunded, paid-in, distributions, NAV, TVPI, DPI and IRR match the ledger and the administrator.
- fund_register and fund_performance totals equal the sum of partners.
- Shared snapshots and already-sent statements: list any that predate the re-close and say which need reissuing.
- Tax book and K-1 figures for affected years: flag that they need rechecking.
Report any mismatch as a reporting bug to fix in the app, not as a ledger entry.

## App behaviour to know
- P&L is split to partners when an entry is posted, using the commitments known at that moment. Commitment changes do not re-split old entries until reallocate_vehicle runs.
- A manual LP-to-GP entry of X nets only X × (1 − carry rate) after the close's carry true-up. Gross it up by 1 / (1 − carry rate).
- A mark with a share price posts price × shares and ignores the dollar input. That price also values every class of the company. To match an administrator dollar mark, record the difference as a value-only mark (no price) dated at least one day after the priced mark; a same-day value-only mark books nothing.
- Administrators often reverse marks at exit as part of the realization entry. Add a matching reversal on the exit date.
- In stage_run, reopen_period, void_entry and update_investment take no activeFund. post_entry, record_investment, reallocate_vehicle and close_period do.
- approve_action can time out while the run keeps going. Check list_runs before calling it again. A failed approval consumes the pending action; restage it.
- update_investment can re-derive an exit's semantics (cost, realized split). Check the ledger after any edit to an exited investment.
- An entity name can match more than one record. Use ids.

## Reporting
Lead with the result: the GP and a few LPs against the administrator at each year-end, the fund-total gap, and anything left with its cause. Save progress and the administrator's year-end targets after each phase, so the next session picks up where this one stopped.
