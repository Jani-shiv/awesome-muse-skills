---
name: travel-places-food
description: Use for trips, flights, hotels, transport, restaurants, attractions, reservations, and local recommendations.
version: 2.0.0
license: MIT
---

# Travel, Places, and Food

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill when a trip, outing, or meal needs planning with real availability and real prices: flights, hotels, transport, restaurants, and attractions. It keeps ideas, choices, and confirmed bookings clearly separate, and matches recommendations to budget, dietary, accessibility, and distance constraints.

## Inputs to collect

- Destination, dates, party size and ages, and the purpose or pace of the trip.
- Budget and whether it is per person or for the whole party, including taxes and fees.
- Constraints: dietary needs, accessibility, maximum travel time, and must-see or must-avoid items.
- Departure point, preferred transport, and documents held for entry or transit checks.
- What is already booked versus still an idea, and what needs approval before committing.

## Workflow

1. Plan one feasible itinerary: flights, stays, transport, dining, activities, with buffers and timezone-aware times.
2. Verify live availability and total price (taxes/fees, per person vs whole party) at the provider for exact dates before recommending.
3. Distinguish ideas, choices, and bookings; never present an unbooked option as reserved.
4. Places: verified address, hours, rating context, map/link; match budget, dietary, accessibility, and distance constraints.
5. Reservations/bookings prepared exactly and approved before committing; confirmations saved and tracked.
6. Entry/transit rules checked from official sources for the traveller's actual documents.

## Quality gate — before delivering

- [ ] Live availability and totals checked
- [ ] Times timezone-aware
- [ ] Booking state unambiguous
- [ ] Constraints matched

## Pitfalls

- Search snippets presented as bookable
- Ignoring transfer/buffer time

## Deliverable

Itinerary or shortlist with live-checked prices, links, and booking state.

## Example prompts

```
Plan a [number]-day trip to [destination] for [party] on [dates] within [budget]. Build one feasible itinerary with flights, stay, transport, dining, and activities, buffers included, and label what is an idea versus bookable now.
```

```
Find hotels in [area] for [dates] for [party] under [budget] total including taxes and fees. Verify live availability for the exact dates, show cancellation terms, and recommend the best value option.
```

```
Recommend restaurants near [location] for [occasion] that suit [dietary needs] and [budget]. Give verified address, opening hours, rating context, distance, and a map link for each.
```

## Output format

- One feasible itinerary or shortlist with timezone-aware times and realistic buffers.
- Live-checked total prices with taxes/fees, stating per person versus whole party.
- Booking state unambiguous for every item: idea, chosen, or confirmed with reference.
- Places with verified address, hours, and links, matched to the stated constraints.

## Related skills

- [`shopping-purchases`](../shopping-purchases/SKILL.md) — apply delivered-total comparison to bookings and travel purchases.
- [`calendar-meetings`](../calendar-meetings/SKILL.md) — put itinerary times, reminders, and travel buffers on the calendar.
- [`money-business`](../money-business/SKILL.md) — set and track a trip budget against real spending.
