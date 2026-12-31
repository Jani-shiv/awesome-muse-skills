# Spreadsheets and Data — Prompts

Copy-paste prompts for cleaning data, building trackers and models, and checking that spreadsheet totals can be trusted.

## Start — Build a tracker from scratch

```
Create a [weekly/monthly] tracker for [what you are tracking] starting [date]. Include columns for [fields], drop-downs for [categories], live totals, and a summary section that updates automatically. Explain how to add a new row without breaking the formulas.
```

## Improve — Make an existing sheet auditable

```
Review this workbook [attach file] and make it auditable: replace hard-coded totals with formulas, label every figure with units and date range, add checks that flag mismatched totals, and list each change you made and why.
```

## Fix — Find why totals do not reconcile

```
These two totals should match but differ by [amount]: [source A] and [source B]. Reconcile them row by row, identify duplicates, missing rows, rounding, or filter effects, and show the exact rows causing the difference before changing anything.
```

## Grow — Add forecasting and scenarios

```
Extend this model [attach file] with a forecast for the next [number] months using [growth/assumption]. Add best-case and worst-case scenarios, keep assumptions in clearly labelled input cells, and show which assumption changes the result most.
```

## Review — Check a chart for honesty

```
Review this chart and its underlying data [attach]. Check axis scales, labels, date ranges, and whether the visual exaggerates or hides change. Suggest a corrected version that answers [the question] honestly.
```
