---
name: events-venue-outreach
description: Use for community events, venue search, sponsor/partner outreach, and event logistics.
version: 2.0.0
license: MIT
---

# Events and Venue Outreach

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use when a community or business event needs a venue, sponsor, partner, or speaker, and outreach must be verified and tracked.
Also use when event logistics — date, headcount, facilities, budget terms — need confirming before anyone is contacted.

## Inputs to collect

- Event facts: date with verified weekday, start/end times, and expected headcount
- Budget terms exactly as briefed: free community partner, sponsored, or paid — never substituted
- Facilities needed: seating, projector, power, setup access, accessibility
- Preferred area and how far attendees will travel
- The user's own outreach draft, if one exists, and who must be copied
- Candidate venues or partners already considered, and any to exclude

## Workflow

1. Confirm event facts first: date, verified weekday, start/end, headcount, setup access, facilities, budget terms (free/community partner vs paid — never substitute).
2. Verify every venue/contact on a real page; never guess email addresses.
3. Use the user's own draft verbatim, changing only what they named; keep required CCs; missing address means stop and ask.
4. Shortlist with evidence: past community hosting, capacity, location, contact route.
5. Track outreach state per venue (sent, replied, confirmed) and follow up on cadence; confirm the final venue in writing.

## Quality gate — before delivering

- [ ] Free vs paid terms honoured exactly
- [ ] Contacts verified
- [ ] Draft used verbatim
- [ ] Outreach state tracked

## Pitfalls

- Substituting a paid hall for a free-partner brief
- Customising a draft the user wanted verbatim

## Deliverable

Verified shortlist and outreach pack ready to send, with tracking state.

## Example prompts

```
Find venue options for a [type of event] on [date] for [headcount] people in [area]. The venue must be [free as a community partner / within budget of amount] with [facilities]. Verify each venue and contact route on a real page; do not guess email addresses.
```

```
Using my draft exactly as written, changing only the venue name, prepare outreach emails for [venue list]. Keep [person] in CC and flag any venue where a verified contact address is missing: [paste draft]
```

```
Build an outreach tracker for [event] with columns for venue, contact, date sent, reply, terms offered, and next follow-up, pre-filled with [candidate list].
```

## Output format

- A verified shortlist with capacity, location, facilities, terms, and contact evidence
- Outreach messages ready to send, using the user's draft verbatim where provided
- A tracking table showing sent, replied, and confirmed state per venue
- A written confirmation checklist for the final venue

## Related skills

- [`community-engagement`](../community-engagement/SKILL.md) — builds the audience and community around the event.
- [`email-management`](../email-management/SKILL.md) — manages outreach threads and follow-ups.
- [`calendar-meetings`](../calendar-meetings/SKILL.md) — holds dates, setup times, and speaker schedules.
