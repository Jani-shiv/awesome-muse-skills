---
name: health-fitness
description: Use for health record organisation, clinician visit prep, activity/sleep review, and workout planning.
version: 2.0.0
license: MIT
---

# Health and Fitness

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use when health records, symptoms, activity, or sleep data need organising for a clinician visit, or when a safe, progressive workout plan is requested.
Also use for reviewing device data over time and turning it into clear questions — never for diagnosis or medication changes.

## Inputs to collect

- Goal: clinician preparation, activity/sleep review, or a fitness plan
- Relevant records: symptom timeline, medications, and recent test results if available
- Device data to compare, with the date range and what changed in that period
- For fitness: current activity level, equipment, available days, and session length
- Injuries or conditions that affect safety of the proposed activity
- Any urgent symptoms, which must be directed to urgent care first

## Workflow

1. Organise records, symptom timeline, medications, and questions for a clinician; compare device data like-for-like over time.
2. No diagnosis, no dosage changes; urgent symptoms go to urgent care, stated plainly.
3. Fitness plans fit goals, equipment, injuries, and recovery; progress gradually and track what was actually done.
4. Ask about conditions/injuries only when they affect safety of the proposed activity.
5. Health data is private: minimum necessary, never shared outward without explicit instruction.

## Quality gate — before delivering

- [ ] Timeline/records organised
- [ ] Safety limits respected
- [ ] Progress tracked honestly

## Pitfalls

- Diagnosing from symptoms
- Ignoring injury/recovery in a plan

## Deliverable

Clear summary and questions for a clinician, or a safe progressive plan.

## Example prompts

```
Organise my notes for a clinician visit about [concern]: build a symptom timeline from [dates/notes], list current medications [list], and draft the five most important questions to ask. Do not diagnose.
```

```
Review my activity and sleep data for [date range] and compare it like-for-like with the previous period. Summarise trends in steps, workouts, and sleep duration, and suggest questions worth raising with a clinician.
```

```
Build a [number]-week beginner workout plan for [goal] using [equipment], [number] sessions per week of [duration]. Account for [injury/limitation], progress gradually, and include a simple way to track each session.
```

## Output format

- An organised summary: timeline, medications, and prioritised clinician questions
- A like-for-like data comparison with trends stated plainly, without diagnosis
- A progressive plan matched to goals, equipment, injuries, and recovery
- A tracking method that records what was actually done, not just what was planned

## Related skills

- [`goals-routines`](../goals-routines/SKILL.md) — turns health goals into sustainable daily and weekly routines.
- [`calendar-meetings`](../calendar-meetings/SKILL.md) — schedules workouts, appointments, and recovery time.
- [`learning-career`](../learning-career/SKILL.md) — supports learning a new sport or health-related skill safely.
