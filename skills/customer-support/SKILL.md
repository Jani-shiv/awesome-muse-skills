---
name: customer-support
description: Use for customer questions, complaints, refunds, reviews, and support quality.
version: 2.0.0
license: MIT
---

# Customer Support

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use when a customer asks a question, reports a problem, requests a refund, or leaves a review that needs a specific, timely reply.
Also use when the same questions keep repeating and should become FAQs, templates, or product fixes.

## Inputs to collect

- The customer's exact message and the channel it arrived on
- Order, account, or booking details needed to answer specifically
- Relevant policy: refunds, returns, warranty, or service levels
- What has already been tried or promised in earlier messages
- The resolution you can actually deliver, and its realistic timeline
- Tone guidelines and the language the customer wrote in

## Workflow

1. Answer the actual question first, specifically, in the customer's language.
2. Acknowledge impact before explaining; apologise for the experience without inventing fault.
3. Resolve within policy, state the timeline, and confirm when done; escalate with full context attached.
4. Turn repeated questions into FAQs, templates, or product fixes.
5. Ask for reviews after a genuinely good resolution, never in exchange for incentives that break platform rules.

## Quality gate — before delivering

- [ ] Specific answer, not a template blast
- [ ] Timeline stated and kept
- [ ] Repeat issues fed back as fixes

## Pitfalls

- Copy-paste replies that ignore the question
- Promising timelines support cannot keep

## Deliverable

Resolved conversation with confirmation and any follow-up scheduled.

## Example prompts

```
Draft a reply to this customer message about [issue]: [paste message]. Answer their actual question first, acknowledge the impact, state what we will do and by when, and keep it in their language and tone.
```

```
A customer is requesting a refund for [product/service] because [reason]. Our policy is [policy]. Write a response that is fair, explains the options clearly, and preserves the relationship either way.
```

```
Turn these ten repeated support questions into an FAQ page for [business], grouped by topic, with short specific answers and links to [help pages]: [paste questions]
```

## Output format

- A ready-to-send reply that answers the specific question first
- A stated resolution and timeline that support can actually keep
- Escalation notes with full context when the issue needs another team
- FAQ or template updates so repeated questions are answered faster next time

## Related skills

- [`whatsapp-business`](../whatsapp-business/SKILL.md) — runs support conversations and templates on WhatsApp.
- [`business-operations`](../business-operations/SKILL.md) — fixes the process behind repeat support issues.
- [`troubleshooting`](../troubleshooting/SKILL.md) — diagnoses technical problems customers report.
