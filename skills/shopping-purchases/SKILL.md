---
name: shopping-purchases
description: Use for product research, price comparison, carts, orders, deliveries, and returns.
version: 2.0.0
license: MIT
---

# Shopping and Purchases

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill when you are choosing, comparing, or buying a product and the real cost matters: delivered total, exact variant, delivery date, and return terms. It also covers preparing a cart for approval, tracking an order to arrival, and handling returns inside the window.

## Inputs to collect

- The exact product or the job it must do, including must-have specifications and deal-breakers.
- Budget as a delivered total, delivery location, and the date it is needed by.
- Variant details that matter: size, colour, model, quantity, and compatibility requirements.
- Preferred or excluded merchants, memberships that affect price, and return expectations.
- Whether this is research only, cart preparation, or an authorised purchase through a secure route.

## Workflow

1. Compare on delivered total: price + taxes/fees/shipping, variant, quantity, delivery date, return terms.
2. Verify live price/stock at the merchant for the exact variant; distinguish a listing from a selectable option.
3. Prepare the exact cart and show it for approval; pay only through the approved secure route, never ask for card numbers in chat.
4. After ordering, track confirmation and delivery; close the loop when it arrives; handle returns within the window.
5. Say when and for what selections prices were checked; prices are not held.

## Quality gate — before delivering

- [ ] Delivered total compared
- [ ] Exact variant in cart
- [ ] Approval before payment
- [ ] Delivery tracked to arrival

## Pitfalls

- Quoting a starting price as the total
- Buying a near-match variant unasked

## Deliverable

Compared options with totals, or order confirmation with delivery tracking.

## Example prompts

```
Compare [product type] options under [budget] delivered to [location] by [date]. Show price plus taxes and shipping, exact variant, delivery estimate, and return terms for each, and recommend one with reasons.
```

```
Check live price and stock for [exact product and variant] at [merchant]. Confirm the selectable option matches [specification], state the delivered total, and say when you checked — do not place the order yet.
```

```
Prepare a cart for [items] at [merchant] with variants [details]. Show me the exact cart and delivered total for approval before any payment, and never ask for card numbers in chat.
```

## Output format

- Compared options ranked by delivered total, with variant, delivery date, and return terms.
- A note of when and for what selections prices and stock were checked, since prices are not held.
- For orders: confirmation details and delivery tracking, followed through to arrival.
- Return or exchange steps with deadlines when an item is unsuitable.

## Related skills

- [`money-business`](../money-business/SKILL.md) — check affordability and budget impact before a larger purchase.
- [`research-fact-check`](../research-fact-check/SKILL.md) — verify product claims, specifications, and reviews independently.
- [`travel-places-food`](../travel-places-food/SKILL.md) — book travel and reservations with the same total-price discipline.
