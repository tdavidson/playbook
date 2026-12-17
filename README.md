# Hemrock playbook

The prompts and Claude skills I publish on [hemrock.com/library](https://hemrock.com/library), one file each, so every change has a history.

- `prompts/models/` has one prompt per Hemrock model. Each has your AI build that model in Excel or Google Sheets. `_formatting.md` holds the spreadsheet house rules that every model prompt includes.
- `prompts/tasks/` has prompts for one job each: audit a model after AI edits it, check a cap table against the documents, and others.
- `skills/<name>/` has one Claude skill per folder: `SKILL.md`, plus a `references/` folder when the skill reads other files.
  - `lp-quarterly-letter`: drafts a fund's quarterly investor letter from Hemrock Portfolio.
  - `fund-reclose-vs-admin`: re-closes a fund in Hemrock Portfolio and reconciles it to the fund administrator.
  - `portfolio-company-valuation`: values a portfolio company at a quarter end with market multiples, a DCF and a calibration to the last round, and writes the valuation memo.
  - `1099-nec-prep`: prepares a year's 1099-NEC filing list and W-9 requests from whatever accounting, spend or bill-pay connectors the session has.

## Using a skill

Copy the skill's folder into your skills folder (for Claude Code, `~/.claude/skills/`), or add its files to a Claude Project. Claude reads `SKILL.md` first.

## Using a prompt

Open the file, copy everything below the front matter, and paste it into Claude, ChatGPT or any chat model. Every prompt also has a page with a copy button on hemrock.com/library.

The Hemrock skill for editing Hemrock's models lives in its own repository, [skill-hemrock](https://github.com/tdavidson/skill-hemrock).

## Licenses

The skills are Apache 2.0 (see `LICENSE`). The prompts are CC BY 4.0 (see `prompts/LICENSE.md`). Use and change them freely, with credit.

Each one is checked before it's published here, but none of it is advice. Check any model you build against a case you've worked out by hand.
