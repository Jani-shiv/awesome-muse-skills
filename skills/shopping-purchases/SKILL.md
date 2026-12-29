---
name: shopping-purchases
description: Use for product research, price comparison, carts, orders, deliveries, and returns.
version: 1.0.0
license: MIT
---

# Shopping and Purchases

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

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
