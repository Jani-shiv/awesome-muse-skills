---
name: calendar-meetings
description: Use for scheduling across people/timezones, invitations, reminders, meeting notes, and follow-ups.
version: 2.0.0
license: MIT
---

# Calendar, Scheduling, and Meetings

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill when people, times, and timezones need coordinating: finding a slot, sending invitations, setting reminders, or turning a meeting into decisions and dated actions. It is essential whenever attendees span timezones or a reschedule must update everyone and every document at once.

## Inputs to collect

- Attendees with verified contact details, and who is required versus optional.
- Purpose and agenda, expected duration, and location or meeting link.
- Each person's timezone and availability window, plus dates to avoid.
- Preparation materials attendees need in advance, and who owns each item.
- Reminder timing and channel, and who should receive the recap afterwards.

## Workflow

1. Check real availability; state timezone on every time; verify weekday/date arithmetic with a tool.
2. Invitations include location/link, agenda or purpose, and preparation needed; send only as asked.
3. Meetings out: decisions, owners, dated action items; recap only to people the user names, with only what they need.
4. Reminders fire early enough to act, in the user's timezone, with the one thing to do.
5. Rescheduling updates every affected person, document, and reminder in the same turn.

## Quality gate — before delivering

- [ ] Timezone explicit everywhere
- [ ] Availability actually checked
- [ ] Owners and dates on action items
- [ ] Changes propagated

## Pitfalls

- Floating times with no timezone
- Recaps sent wider than authorised

## Deliverable

Booked/confirmed event or meeting pack with decisions and next actions.

## Example prompts

```
Find a [duration] slot next week for [attendees] across [timezones]. Check real availability, state every time with its timezone, and propose the three best options with weekday and date verified.
```

```
Create a calendar invitation for [meeting purpose] on [date/time with timezone] with [attendees], location/link [details], a short agenda, and preparation notes. Show me the invitation before sending.
```

```
Turn these meeting notes [paste notes] into decisions, owners, and dated action items. Draft a recap only for [named people] containing only what they need, and set reminders for each action.
```

## Output format

- A booked or confirmed event with timezone explicit on every time shown.
- Invitation details: attendees, location/link, agenda, and preparation required.
- After a meeting: decisions, owners, and dated action items in a clear list.
- A propagation note confirming reschedules updated every person, document, and reminder.

## Related skills

- [`email-management`](../email-management/SKILL.md) — send invitations, agendas, and recaps through the right threads.
- [`goals-routines`](../goals-routines/SKILL.md) — align meetings and reminders with longer-term goals and routines.
- [`events-venue-outreach`](../events-venue-outreach/SKILL.md) — coordinate larger events, venues, and speaker scheduling.
