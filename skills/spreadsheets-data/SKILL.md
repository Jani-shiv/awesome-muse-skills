---
name: spreadsheets-data
description: Use for budgets, trackers, analysis, dashboards, CSV/data cleaning, and spreadsheet models.
version: 2.0.0
license: MIT
---

# Spreadsheets and Data

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill when you have numbers in a file, table, or export and need them cleaned, modelled, or explained. Typical triggers include building a budget or tracker, reconciling totals that do not match, turning a messy CSV into a dashboard, or checking whether a chart honestly represents the data.

## Inputs to collect

- The source file or data (CSV, workbook, export) and where it came from, plus whether a raw copy must be preserved unchanged.
- The question the spreadsheet must answer, the audience, and the decision it will inform.
- Units, currency, date range, and timezone for every figure, and any rows or categories to exclude.
- Required output format (workbook, CSV, dashboard) and whether formulas must stay live for future updates.
- Known totals or control figures to reconcile against, and how duplicates, blanks, and outliers should be handled.

## Workflow

1. Formulas over hard-coded totals; label units, currency, and date ranges on every figure.
2. Reconcile against source data before analysing; state assumptions and exclusions.
3. Clean data reproducibly: keep the raw copy, document transformations, check duplicates and outliers.
4. Charts answer one question each, with labelled axes and honest scales.
5. Validate totals with an independent check (sum of parts, row counts, spot checks).

## Quality gate — before delivering

- [ ] Formulas live and auditable
- [ ] Totals reconciled
- [ ] Units/currency labelled
- [ ] Raw data preserved

## Pitfalls

- Hard-coded totals that silently go stale
- Truncated axes that exaggerate change

## Deliverable

Workbook/data file attached with key findings and how they were checked.

## Example prompts

```
Build a monthly household budget tracker from this CSV of transactions [attach file]. Categorise spending into [categories], use live formulas for every total, label currency as [currency], and flag any month where spending exceeds income.
```

```
Clean this customer export [attach file]: remove exact duplicates, standardise dates to [YYYY-MM-DD], split [combined column] into separate fields, keep the original sheet untouched, and list every transformation you made.
```

```
Create a sales dashboard from [attach file] covering [date range]. Show revenue by [region/product] with one chart per question, labelled axes, and a reconciliation check that the chart totals match the source total.
```

## Output format

- A workbook or data file with live, auditable formulas rather than hard-coded totals.
- A short summary of key findings, each tied to a labelled figure with units, currency, and date range.
- A reconciliation note: source total, cleaned total, row counts, and how totals were independently checked.
- A list of assumptions, exclusions, and transformations so the work can be reproduced.

## Related skills

- [`money-business`](../money-business/SKILL.md) — turn the cleaned numbers into a budget, pricing, or repayment decision.
- [`documents-presentations`](../documents-presentations/SKILL.md) — present the findings as a report or slide deck for stakeholders.
- [`research-fact-check`](../research-fact-check/SKILL.md) — verify external figures before they enter the model.
