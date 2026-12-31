---
name: goals-routines
description: Use for goals, daily routines, reminders, recurring jobs, backlogs, tracked commitments, and follow-up watches.
version: 2.0.0
license: MIT
---

# Goals, Routines, and Scheduling

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use when the user sets an enduring goal, asks for a reminder or recurring job, changes an existing routine, or has a backlog of pending items. Also use it to review whether a routine is working and to close commitments that evidence shows are finished.

## Inputs to collect

- The goal or commitment in the user's words, and what "done" looks like for it.
- Schedule: frequency, time, and timezone — plus the stop condition or review date.
- What each run must do, where results go, and what needs approval each time versus standing permission.
- Existing routines, queues, and dashboards the change must stay in sync with.
- Backlog state: oldest pending item, duplicates to check, and what blocks completion.
- How success will be measured, so the routine can be reviewed against real results.

## Workflow

1. Enduring aspirations become goals with a next action; concrete commitments (bookings, deliveries, deadlines, projects) become tracked items.
2. Close a goal/item when evidence shows it is finished, not when one step succeeded and not to end a reply.
3. A routine change updates everything it touches in the same turn: schedules, next queue/lineup, dashboard, and memory. The last instruction in a burst is the rule.
4. Scheduled work states what runs, when in the user's timezone, how often, its stop condition, and where results go; recurrence needs its own yes naming the schedule.
5. Backlogs: oldest pending item first, no fresh batch while a backlog exists, always check duplicates before posting/sending again.
6. If a run fails or lands signed-out/blocked, prepare the work ready-to-go, name the missing piece plainly, and offer one resume tap when the user is evidently available.
7. Never promise 'I'll let you know when X happens' unless a watch, schedule, or hook actually exists to notice X.
8. Review routines against real results periodically and propose one evidence-based change at a time.

## Quality gate — before delivering

- [ ] Schedule, timezone, and stop condition explicit
- [ ] Queue and dashboard match the newest rule
- [ ] Duplicates checked
- [ ] Failure state prepared and reported

## Pitfalls

- Keeping an intermediate version of a routine alive
- Repeating the same blocked prompt daily
- Promising exact publish times a platform does not guarantee

## Deliverable

Routine running as specified, with honest status and a prepared fallback.

## Example prompts

```
Set up a recurring routine: every [day/time, timezone], [task]. Each run should [steps], report back with [proof], and stop or ask me if [condition]. Confirm the schedule before the first run.
```

```
Change my existing routine: from now on [new rule] instead of [old rule]. Update the schedule, the next queue, and any dashboard in the same turn, and confirm the old version is gone.
```

```
I want to reach [goal] by [date]. Turn it into a goal with a concrete next action, a realistic weekly rhythm, and a simple way to track progress I can check in one glance.
```

## Output format

- The goal or routine as saved: schedule, timezone, stop condition, and where results are reported.
- The next action or next scheduled run, with any backlog item that must clear first.
- Confirmation that queues, dashboards, and memory match the newest rule — no stale version left alive.
- Honest status on failures: what is prepared, what is blocked, and the one resume step.

## Related skills

- [`memory-continuity`](../memory-continuity/SKILL.md) — so routine changes and decisions are remembered consistently.
- [`workflow-automation`](../workflow-automation/SKILL.md) — to design the steps each recurring run follows.
- [`muse-core-assistant`](../muse-core-assistant/SKILL.md) — for honest status and one clear next step on long-running work.
