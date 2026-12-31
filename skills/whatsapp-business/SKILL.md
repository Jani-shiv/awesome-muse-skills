---
name: whatsapp-business
description: Use for WhatsApp Business profile, catalogue, broadcast lists, customer chats, and order/support workflows.
version: 2.0.0
license: MIT
---

# WhatsApp Business

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill when setting up a WhatsApp Business profile and catalogue, writing quick replies and broadcast messages, or handling customer chats, orders, and support. It also applies when message quality or opt-in practice needs fixing before it risks the number.

## Inputs to collect

- Business name, category, hours, address or service area, and what you sell
- Catalogue items with prices, photos, and availability, if catalogue work is in scope
- The most common customer questions and the correct answers to each
- How contacts opted in, and how opt-outs are recorded and honoured
- Order flow: confirmation, total, delivery time, and payment methods accepted
- Example customer conversations, if replies or tone need improving

## Workflow

1. Profile complete: business name, category, hours, address, catalogue with clear prices and photos.
2. Use quick replies and labels for common questions; every customer gets a specific answer, not a blast.
3. Broadcast only to opted-in contacts with relevant offers; respect opt-outs immediately.
4. Orders: confirm items, total, delivery time, and payment method in chat before dispatch.
5. Never spam, buy number lists, or message people who did not consent.

## Quality gate — before delivering

- [ ] Catalogue and profile current
- [ ] Opt-in respected
- [ ] Order totals confirmed in chat

## Pitfalls

- Broadcast spam that gets the number banned
- Pitching before answering the customer's question

## Deliverable

Ready catalogue/profile or handled customer conversation with next step.

## Example prompts

```
Set up my WhatsApp Business profile for [business type]: profile text, category, hours, and a catalogue structure for [products/services] with clear prices and photo guidance for each item.
```

```
Write quick replies for my 8 most common questions: [list questions]. Each reply should answer specifically, sound human, and end with one clear next step. Include labels to organise chats.
```

```
Draft a broadcast message about [offer] for opted-in customers only. Keep it relevant and short, include price and how to order, and add a clear opt-out line.
```

## Output format

- A complete profile and catalogue ready to publish, with prices and photos checked
- Quick replies and chat labels mapped to common questions and order stages
- Broadcast copy written for opted-in contacts, with opt-out respected
- Handled customer conversations with items, total, delivery time, and payment confirmed in chat
- A clear next step for each open conversation, with nothing left unanswered

## Related skills

- [`customer-support`](../customer-support/SKILL.md) — handle difficult questions and complaints beyond WhatsApp.
- [`sales-closing`](../sales-closing/SKILL.md) — move confirmed interest to a completed, paid order.
- [`business-operations`](../business-operations/SKILL.md) — connect chats to inventory, delivery, and daily operations.
