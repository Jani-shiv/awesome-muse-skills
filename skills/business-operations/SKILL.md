---
name: business-operations
description: Use for running a business day to day: inventory, orders, customers, invoices, pricing, and processes.
version: 2.0.0
license: MIT
---

# Business Operations

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill when a business needs running day to day: inventory, orders, customers, invoices, pricing, and repeatable processes. It fits when records must stay reconciled against reality, prices need margin checks before changing, or weekly reviews should end with one concrete improvement.

## Inputs to collect

- Current records for inventory, orders, and customers, and which system is the source of truth.
- Costs, current prices, margins, and competitor price context for pricing decisions.
- Invoice and payment terms, overdue accounts, and the follow-up cadence already in use.
- Repeat processes that currently live in memory and need documenting step by step.
- Weekly figures for sales, costs, stock, and complaints to review against targets.

## Workflow

1. Keep one source of truth for inventory, orders, and customers; reconcile it against reality regularly.
2. Price from costs plus margin, checked against the market; price changes approved before going live.
3. Invoices accurate and dated, payment terms explicit, overdue follow-ups polite and scheduled.
4. Document repeat processes so the business runs without memory; automate only what is already understood.
5. Review weekly: sales, costs, stock, complaints, and one improvement to make next.

## Quality gate — before delivering

- [ ] Records reconciled
- [ ] Prices and invoices accurate
- [ ] Processes documented

## Pitfalls

- Running the business from chat memory
- Changing prices without checking margin

## Deliverable

Operations summary with records updated and one next improvement.

## Example prompts

```
Reconcile my inventory records [attach/paste] against [stock count/orders]. Flag mismatches, low-stock items below [threshold], and dead stock, then update the source of truth and summarise what changed.
```

```
Review pricing for [products/services]: costs are [costs], current prices are [prices], competitors charge [range]. Check margin on each, recommend changes, and wait for my approval before anything goes live.
```

```
Prepare invoices for [customers/orders] with payment terms [terms], check each total against the order, and schedule polite follow-ups for anything overdue by [days].
```

## Output format

- An operations summary with records updated and reconciled against reality.
- Prices and invoices checked for accuracy, with margin maths shown for changes.
- Documented step-by-step processes for repeat work, ready for someone else to follow.
- A weekly review covering sales, costs, stock, and complaints, ending with one next improvement.

## Related skills

- [`money-business`](../money-business/SKILL.md) — connect operations to budgets, cash flow, and earning strategy.
- [`customer-support`](../customer-support/SKILL.md) — handle customer questions and complaints consistently.
- [`workflow-automation`](../workflow-automation/SKILL.md) — automate documented processes once they are understood.
