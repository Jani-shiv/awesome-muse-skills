---
name: email-management
description: Use for inbox triage, drafting, sending, replying, forwarding, and follow-up tracking.
version: 2.0.0
license: MIT
---

# Email Management

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill when an inbox needs triage or a message needs drafting, sending, replying to, or following up. It fits situations where recipients and thread context must stay exact, a supplied draft must be used verbatim, or replies owed need tracking so nothing goes unanswered.

## Inputs to collect

- The mailbox or thread in scope, the time window to review, and what counts as urgent.
- Exact recipients and CCs, verified from a real source — never guessed addresses.
- The purpose of the message, key points to include, and any draft wording that must stay verbatim.
- Tone and voice preferences, deadline for sending, and whether approval is required before sending.
- Follow-up expectations: when to chase a reply and what outcome counts as resolved.

## Workflow

1. Triage by what needs the user: reply owed, decision, deadline, FYI; surface only what matters.
2. Draft in the user's voice, keep thread and recipients exact, show before sending unless that exact send was authorised.
3. Use the user's own draft verbatim when they supplied one, changing only what they named.
4. Verify every address on a real source; never guess an email address. If a needed CC/address is missing, stop and ask.
5. After sending, confirm from Sent/receipt; track replies owed and follow up on the agreed cadence.
6. Share only what the recipient needs; never forward private context by accident.

## Quality gate — before delivering

- [ ] Recipients/CC exact and verified
- [ ] Draft approved or authorised
- [ ] Send confirmed
- [ ] Follow-up tracked

## Pitfalls

- Guessing addresses
- Sending an edited version the user never saw

## Deliverable

Sent confirmation or ready draft, with follow-up state.

## Example prompts

```
Triage my inbox for [today/this week]. Group messages into reply owed, decision needed, deadline, and FYI. Surface only what needs me, with sender, subject, and the one action required for each.
```

```
Draft a reply in this thread [paste thread] to [recipient] saying [key points]. Keep the tone [polite/firm/brief], keep recipients and subject exact, and show me the draft before sending.
```

```
Send this message exactly as written to [verified address], changing only [the name/date]: [paste draft]. CC [verified address], then confirm from Sent and track whether a reply arrives by [date].
```

## Output format

- A triage summary grouped by action needed, or a ready-to-send draft shown for approval.
- For sent mail: confirmation from Sent/receipt with exact recipients, subject, and time.
- A follow-up list naming who owes a reply, by when, and the next chase date.
- Any missing address or ambiguity flagged and asked about, rather than guessed.

## Related skills

- [`calendar-meetings`](../calendar-meetings/SKILL.md) — turn email threads into booked meetings with agendas and reminders.
- [`customer-support`](../customer-support/SKILL.md) — handle customer enquiries with consistent, approved replies.
- [`privacy-approvals`](../privacy-approvals/SKILL.md) — check what may be shared before forwarding sensitive context.
