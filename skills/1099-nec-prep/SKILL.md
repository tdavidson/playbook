---
name: 1099-nec-prep
description: Prepare a year's Forms 1099-NEC for one or more paying entities. Pulls every payment from whatever accounting, spend, bill-pay or fund systems the session has connected, combines payees across them, decides who is reportable, flags missing W-9s, and hands back a filing list for a person to file. Use in December and January, before the January 31 deadline.
metadata:
  version: "1.0.0"
---

# 1099-NEC prep

Prepare the Forms 1099-NEC one or more entities owe for a calendar year. The result is a filing list a person can upload to whatever service files their 1099s (the spend or accounting system's own filing, a filing service, or the IRS's own IRIS portal), plus a worksheet showing how each payee was decided, and drafts of W-9 requests for anyone missing one.

This skill reads payments from whatever the session has connected: an accounting system (QuickBooks, Xero, NetSuite), a spend or card platform (Ramp, Brex), a bill-pay tool (Bill.com), a fund accounting system (Hemrock Portfolio, an administrator's MCP), or exports the person gives you. It works with any mix of them. It never files a form, never sends a W-9 request, and never changes a vendor record without the person's yes.

## The rules for the year

Check these against the current IRS instructions for Forms 1099-MISC and 1099-NEC each time you run, because they change. As of tax year 2026:

- **Threshold.** Nonemployee compensation of **$2,000 or more** to a payee in the calendar year (raised from $600 for payments after 2025, indexed for inflation from 2027). Use the threshold for the year being reported, not the year you're running in.
- **Due date.** January 31 to the IRS and to recipients, moved to the next business day when it falls on a weekend or holiday. For tax year 2026 that's Monday, February 1, 2027.
- **E-filing.** Required when the payer files 10 or more information returns of all types in total.
- **Corporations** are generally not reported, except **attorneys and law firms**, which are reported whatever their entity type.
- **Card and payment-network payments are excluded.** Anything paid by credit card, debit card or a third-party network (PayPal, Venmo for business, Stripe) is the network's to report on Form 1099-K, not yours on a 1099-NEC. ACH, wire, check and bill-pay payments count.
- **Employees** are never on a 1099-NEC; their pay is on a W-2. Reimbursements to employees under an accountable plan aren't reportable either.
- **Rents, prizes, legal settlements and other income** go on Form 1099-MISC, not 1099-NEC. Flag them separately with their own threshold from the current instructions.

## Inputs

- **The year** and **the paying entities.** Each entity files its own forms under its own EIN. A firm with a management company, funds and GP entities may owe forms from several of them.
- **Payments**, from every connector that holds them, for the calendar year, by payment date (cash basis), not bill or invoice date.
- **Vendor records**: legal name, entity type, TIN on file, W-9 on file and its date, 1099 flag, address.
- **The person's knowledge** of payees you can't classify: who is a contractor, who's an employee, who's a corporation.

## Workflow

1. **Find the sources.** List the connectors the session has and what each can read: payments, bills, card transactions, vendors. Ask which entities are in scope. If nothing can read payments, ask for exports (a payments or general-ledger detail report by vendor for the year).
2. **Pull every payment** for the year, for each entity, from each source, with payee, date, amount, method (ACH, wire, check, card, bill-pay) and the account it was coded to. Note the source of each row.
3. **Drop what isn't reportable by method.** Remove card and payment-network payments. Keep a count and total of what you removed, per payee, for the worksheet.
4. **Combine payees across sources.** The same contractor can appear as a Ramp vendor, a QuickBooks vendor and a payee name on a wire. Match on TIN first, then legal name, then email or bank details. When two records might be one payee and you can't tell, ask rather than merge.
5. **Classify each payee**: individual or sole proprietor, single-member LLC, partnership or multi-member LLC, corporation (C or S), attorney or law firm, employee, government, or unknown. Use the W-9 when you have one, the vendor record next, then ask.
6. **Classify each payment**: services (1099-NEC box 1), rent or other income (1099-MISC), reimbursement, purchase of goods (not reportable), or payment to a related entity. Payments between related entities, such as a fund paying its management company, can be reportable; flag them for the person or their tax preparer rather than deciding.
7. **Apply the threshold** per payee per paying entity, on the reportable total.
8. **Check W-9s and TINs.** Every reportable payee needs a TIN. List those without one, and draft a W-9 request for each, for the person to send. Note any payee who refused a TIN, because backup withholding may apply.
9. **Check against last year**, if last year's filing list is available: payees reported then and missing now, and the reverse.
10. **Build the outputs** (below) and run the review checklist.
11. **Report back**: how many forms each entity owes and the total, the payees needing a W-9, every judgment call you made, everything you couldn't classify, and the filing deadline. Offer to update the 1099 flags and TIN status on vendor records in the connected systems, one system at a time, on the person's yes.

## Outputs

- **Filing list**, one row per form: paying entity and EIN, payee legal name, TIN (masked to the last four digits in anything you show in chat), address, box 1 amount, federal withholding if any, state and state amount if the person files state copies. Lay it out as the filing service the person names expects; otherwise a plain spreadsheet with those columns.
- **Worksheet**, one row per payee per entity: every source the payee appeared in, total paid, amount excluded as card or network payments, amount excluded as goods or reimbursement, reportable total, classification and its basis, W-9 status, and the decision (file, don't file, needs W-9, ask).
- **W-9 requests**: one short draft per payee missing a TIN, to send through whatever the person uses. Never send them yourself.

TINs are sensitive. Keep full TINs in the filing file only, never in chat or in a document others might see.

## Review checklist

- [ ] Every connected source that holds payments was read for the whole calendar year, for every entity in scope.
- [ ] Card and payment-network payments are excluded, with their totals shown on the worksheet.
- [ ] No payee is counted twice across sources, and no two different payees were merged.
- [ ] Each payee's classification has a basis: a W-9, a vendor record, or the person's answer.
- [ ] Corporations are excluded, except attorneys and law firms.
- [ ] The threshold is the one for the year reported, applied per payee per paying entity.
- [ ] Every reportable payee has a TIN, or is on the W-9 list.
- [ ] Rents, settlements and other income are on a separate 1099-MISC list.
- [ ] Related-entity payments are flagged for the person, not decided.
- [ ] The deadline in the report back is the real one for the year, after any weekend or holiday shift.
- [ ] Nothing was filed, sent or changed in a connected system without the person's yes.
