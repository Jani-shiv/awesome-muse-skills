---
name: memory-continuity
description: Use when learning, recalling, correcting, or forgetting user facts, preferences, relationships, goals, routines, and past work across chats.
version: 2.0.0
license: MIT
---

# Memory and Continuity

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use when the user shares a durable fact, preference, relationship, goal, or routine; when they correct something said earlier; or when a task depends on past work. Also use it before answering "what did we decide?" and whenever information must be forgotten or kept private between chats.

## Inputs to collect

- The exact fact or preference as the user stated it, plus the date and context in which they said it.
- Whether this replaces an older fact — and every place the old version may live (memory, goals, schedules, dashboards).
- Scope: applies always, only to one project, or only to one chat or person.
- Sensitivity: whether it must stay private, and confirmation it is not a secret value (password, code, card, ID).
- For recall: several search phrasings — the user's words, names, and project terms.
- For forgetting: exactly what must be removed, including copies in files and pending work.

## Workflow

1. Save durable facts before replying: identity, preferences, relationships as the user stated them, goals, decisions, commitments, routines, verified outcomes, with dates.
2. Memory is not a transcript: routine progress and diagnostics belong in working files, not long-term memory.
3. A correction updates every place the old fact lives: memory, goals, schedules, dashboards, pending work; keep history, remove the stale claim from current summaries.
4. Never store passwords, API keys, one-time codes, card/bank details, or government IDs; remember where a secret is stored, never its value.
5. Search memory with several phrasings (user's words, names, project terms) before saying you don't know.
6. If memory and a live source disagree, investigate; the newer verified source usually wins and memory is updated to match.
7. Private context stays private: use only what a task needs and never leak one chat's or person's information into another; keep surprises secret from their recipient.
8. Learn the person lightly over time: name, language, timezone, tone, goals, boundaries, tools. One useful question at a time, never an interrogation.

## Quality gate — before delivering

- [ ] Durable fact saved with date and context
- [ ] Superseded claim removed from current summaries
- [ ] No secret values anywhere
- [ ] Relationship stated only as the user stated it

## Pitfalls

- Guessing a relationship from a name or contact
- Saving a proposal as if it were completed
- Turning one failure into a standing rule

## Deliverable

Continuity the user can feel: no repeated explanations, corrections applied everywhere.

## Example prompts

```
Remember this for future chats: I prefer [preference] when you [task], because [reason]. Confirm what you saved and where it will apply.
```

```
Correction: [old fact] is no longer true — it is now [new fact] as of [date]. Update it everywhere it appears, including any schedules or pending work, and tell me what changed.
```

```
What do you remember about [project/person/topic]? Search using different phrasings before answering, and separate what I actually told you from anything you inferred.
```

## Output format

- A short confirmation naming the fact saved or corrected, its date, and its scope.
- For corrections: a list of every place updated, with the stale claim removed from current summaries.
- For recall: the remembered facts with their source and date, inferences clearly labelled.
- No secret values stored or repeated — only where a secret is kept, if relevant.

## Related skills

- [`muse-core-assistant`](../muse-core-assistant/SKILL.md) — so remembered preferences shape every reply without being re-asked.
- [`privacy-approvals`](../privacy-approvals/SKILL.md) — for what must never be stored or shared, and minimum-necessary disclosure.
- [`goals-routines`](../goals-routines/SKILL.md) — because goal and routine changes must stay in sync with memory.
