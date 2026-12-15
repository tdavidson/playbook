---
name: lp-quarterly-letter
description: Draft a fund's quarterly or year-end investor letter in the fund's own structure and voice, from the figures in whatever fund administration or fund accounting MCP the session has connected, and hand it back as an editable draft for the partners.
metadata:
  version: "3.0.0"
---

# Quarterly investor letter

Draft one investor letter for one fund entity and one quarter. The facts come from the fund's own systems, read through whatever fund administration or fund accounting connector the session has (Hemrock Portfolio, the fund administrator's MCP, or the fund's accounting system), and from what the partners tell you. This skill is the process and the rules. How the letter is laid out and how it reads belong to the fund: its last letter sent, and any template or style guide the partners give you.

Before anything else, find out which connectors the session has and what each one can read: the fund's entities, capital accounts, performance figures, portfolio holdings and marks, company updates. Use the connector that holds each kind of figure, and say which one each figure came from. If no connector can read the fund's figures, stop and ask the person to connect one, or to give you the fund's quarter-end reports as files. Never draft figures from memory.

## Inputs

- **Entity**: the fund vehicle the letter is for.
- **Period**: year and quarter. A Q4 letter may also be the year-end letter.
- **The fund's figures as of the quarter end**: from the connectors. Fund performance (gross and net), capital called and distributed, NAV, and each portfolio company's cost, value and ownership.
- **Company information**: the quarter's updates, KPIs, financings, markdowns, write-offs and exits, from the connector that holds portfolio monitoring, or from what the partners give you.
- **The last letter sent**: for fixed text, structure, company display names and continuity. If a connector stores letters, read the newest final one. Otherwise ask the person for it. A draft is not what was sent.
- **The fund's template**, if there is one: its sections, voice, examples and house rules. Without one, follow the last letter sent, then the general structure and voice in this folder.
- **Partner notes**: their view of the market and the quarter, valuation decisions, new investment terms, events after quarter end, and anything to stress or leave out. Ask once at the start. If no one is there to answer, leave marked placeholders.

## Where each figure comes from

- **Net figures** (net TVPI, DPI, net IRR) are the fund administrator's. Read them from the administrator's connector or its quarter-end statement. Never compute them yourself.
- **Gross figures** (gross IRR, gross MOIC) come from the fund's portfolio or performance system.
- **Capital accounts and NAV** come from the administrator or the fund's accounting system, whichever the fund treats as the books of record. Ask the person if it isn't clear.
- When two connectors disagree on the same figure as of the same date, don't pick one. Show the person both, with their sources, and use the one they choose.
- Every figure is as of the quarter end, whether or not the quarter is closed. If one isn't available as of that date, leave a placeholder and list it as missing.

## Fund profile

The fixed facts of a fund, which change rarely and are copied, not written: its legal and short names, the firm's name, the stage of the fund (investing or harvesting), company display names and former names, any standing footnotes, the administrator or other parties the letter names, and the signatories. Take them from the fund's template or saved profile when a connector has one, otherwise from the last letter sent for the same entity. Never take one fund's profile into another fund's letter.

## Workflow

1. **Confirm the fund and entity.** List what the connectors can see and confirm with the person which fund and entity the letter is for. If a connector works one fund at a time, switch to the right one and say so.
2. **Get the template and the last letter sent.** Read the fund's template if there is one, and the last final letter for this entity.
3. **Gather the figures.** Read the fund's performance, capital and NAV figures and each company's figures as of the quarter end, noting the connector and as-of date of each. Read the quarter's company updates. Treat an update marked confidential as background only, never quoted. Text written before the quarter is background, not news.
4. **Check the figures tie.** NAV should equal the sum of the capital accounts, and the portfolio's value should match the holdings. Called capital, distributions and NAV should agree between the administrator and the fund's books. Raise any break with the person before writing. Never explain a break yourself.
5. **Read the last letter for continuity**: what was flagged, what was expected, each company's description and display name. Never carry one of its figures forward as current.
6. **Size each company section** (see "Sizing each company section").
7. **Write the letter** in the fund's structure and voice.
8. **Review it** against the checklist below and fix every failure. If a connector offers a letter check or verification tool, run it too and fix what it flags.
9. **Save it as a draft.** If a connector stores letters, save it there as an unshared draft. Otherwise keep it in the document from step 10.
10. **Make the document** the partners will edit (see "Output document").
11. **Report back**: the document, the source of every fund figure, the missing information, the judgment calls you made and every placeholder still open. Never mark a letter final and never send or share it: a person does both.

## Output document

Every run ends with a document the partners can edit and send.

- **Format**: the one the person wants. Without a preference, a Claude doc when the session has them, otherwise a Word file. Make a Google Doc only on request, with Google Drive connected, and a PDF only on request, always alongside an editable copy.
- **Layout**: the fund's structure, with real headings, tables and lists. Highlight placeholders so they are easy to find.
- **Missing information** stays out of the document. Give it in the report back, or as comments in a Claude doc.
- **Keep them in step.** Once the partners have finished editing, offer to save their version wherever the draft was saved, so next quarter's letter begins from the text investors received.

## Keeping funds separate

- Write each letter from its own entity's figures and its own fund profile.
- Never mention another fund's position, cost, marks, ownership or expectations for a company, even one both funds hold.
- Text the partners share across letters (a market view, a firm overview) is theirs. Keep it as they wrote it and never add a reference to another fund yourself.
- Anything about the firm's other funds appears only at the level the partners write it.

## Structure

Use the fund's structure when it has one: its sections, their order, headings, fixed paragraphs and tables. Without one, use this general outline and leave out what does not apply:

- **Heading**: the fund's name, the letter's title and the period.
- **Opening**: a greeting and one sentence placing the fund at the quarter end, from its figures.
- **Market commentary**: the partners' own section. Write it only from their notes and from data the person provides, citing it by name. Otherwise leave a placeholder.
- **Year in review**: in a year-end letter, the partners' view of the year, from their notes.
- **Fund performance**: a table of the fund's figures exactly as the sources give them, each with its gross or net basis and its source. Gross and net figures come from different systems that calculate returns differently, so never reconcile them, swap one for the other, or flag the difference. If a figure is missing, leave a placeholder and list it as missing; never work it out from other figures. Copy the fund's fixed definitions from the last letter sent.
- **Valuation changes**: when marks moved, which positions changed and why, in the terms of the fund's valuation policy.
- **Portfolio summary**: a table of the companies with their status and the figures the fund shows.
- **New investments**: each investment closed in the quarter: the company, the founders and the terms, from the fund's records, partner notes or deal documents only.
- **Company updates**: one section per company, in the order of the last letter sent, with new companies last (see "Sizing each company section").
- **After the quarter**: events after quarter end the partners want reported, with their dates, kept out of the quarter's figures.
- **Closing**: a short close and the signatories.

## Sizing each company section

- **A full update this quarter**: what happened and what it means, then the company's reported figures with their periods.
- **Figures only**: a sentence or two stating them plainly, then the figures.
- **An event only** (a financing, markdown, write-off or exit): the event first, then the fund's resulting position.
- **Nothing new**: one sentence that says so. Do not repeat last quarter's figures or pad it.
- **Events** are stated in the company's own section, in plain terms (markdown, down round, write-off, exit), even when another section, such as valuation changes, already mentions them.

Treat any stored company description as undated background that may be old. Never present it as news, and never repeat its plans or forecasts once their dates have passed.

## Voice

Write in the fund's voice: its template and the last letter sent. Without them, use `references/voice.md` and `references/examples.md` in this folder. A fund's house rules win over the voice and examples. The examples use invented companies and figures: copy their shape, never their facts.

These hold whatever the voice says.

**Numbers**
- Give each figure the period or date it belongs to.
- Use only figures from the connectors, the company updates and the partner notes.
- For a change, use the change the source reports, or give both values ("$900K, down from $1.1M in Q2"). Never compute a growth rate, burn, runway or total yourself.
- Keep the reported currency.
- Keep each fund metric's gross or net basis, and state it as the source gives it.

**Confidentiality**
- Never name or describe an investor in the fund.
- For an update marked confidential, describe customers, pipeline, pricing and contract values generically unless the partners confirm otherwise.
- Say so when a financing is not yet public, in the words the fund uses.

## Review checklist

- [ ] The sections, their order, the fixed paragraphs and the signatories match the fund's structure and the last letter sent.
- [ ] Each number can be found in a connector, an update or the partner notes, matching in value and period, and its source is in the report back.
- [ ] Nothing derived: no growth rates, burn, runway or sums you worked out.
- [ ] The performance table shows the fund's figures exactly as given, as of the quarter end, each with its basis; nothing recomputed or swapped; any gap is a placeholder listed as missing.
- [ ] Any break between the administrator and the fund's books was raised with the person, not explained away.
- [ ] Each event is named for what it is: a markdown, down round, write-off or exit.
- [ ] Background text is never passed off as news from the quarter.
- [ ] No other fund's positions or expectations appear.
- [ ] No investor named, and no confidential detail without the partners' confirmation.
- [ ] Bad news is stated early and plainly, and the house rules are followed.
- [ ] Names are spelled as in the sources and the summary table.
- [ ] Every date is a real date and none is in the future.
- [ ] The document exists, has no missing-information section, and every placeholder is in the report back.
