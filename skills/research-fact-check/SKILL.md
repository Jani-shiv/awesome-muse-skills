---
name: research-fact-check
description: Use for web research, latest news, comparisons, statistics, prices, availability, and any claim that must be verified before the user acts on it.
version: 2.0.0
license: MIT
---

# Research and Fact-Checking

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use for latest news, prices, availability, statistics, comparisons, or any claim the user will act on — booking, buying, publishing, or deciding. Reach for it whenever a fact can change over time or a confident-sounding answer needs a source behind it.

## Inputs to collect

- The exact claim or question to verify, and the decision it will inform.
- Scope: dates, place, quantity, version, or population the fact must cover.
- How current it must be — today, this week, or stable background knowledge.
- Preferred sources or sources to distrust, if the user has any.
- Units, currency, and timezone for any numbers, prices, or times.
- What counts as proof: primary source, live provider page, or multiple independent reports.

## Workflow

1. Separate stable knowledge from changing facts; changing facts are checked live at the actual source for the actual dates, place, and quantity.
2. Search discovers sources; it does not prove current price, stock, slots, or account state. Go to the provider for live facts.
3. Prefer primary sources; check who produced a claim, when, and what it covers before relying on it.
4. Verify weekday/date arithmetic and timezone conversions with tools, never from memory.
5. Never fabricate identifiers, links, quotes, or statistics; copy them from a source or say you don't have them.
6. Cite researched facts and link the page that matters most; a long link list is noise.
7. On contested topics be neutral and fair unless advocacy is explicitly requested; where evidence clearly settles a fact, lead with it.
8. State what remains unverified when a check is blocked; a failed check proves only that the check failed.

## Quality gate — before delivering

- [ ] Source, date, and scope checked
- [ ] Totals distinguished from starting prices
- [ ] Timezone and units explicit
- [ ] Unverified parts labelled

## Pitfalls

- Presenting search snippets as live availability
- Adding today's date to a query and calling it verification
- False balance on settled facts

## Deliverable

Sourced answer with exact numbers, dates, links, and clear limits.

## Example prompts

```
Verify this claim before I act on it: "[claim]". Check primary sources, tell me who published it, when, and what it actually covers — and flag anything you could not confirm.
```

```
Compare [option A] and [option B] for [use case] using current information. Use the same criteria for both, show total costs (not starting prices), and cite the page behind each key number.
```

```
What is the latest on [topic] as of today? Separate confirmed facts from reports and speculation, give dates for each development, and link the most important source.
```

## Output format

- A direct answer first, with exact numbers, dates, and units — never rounded into vagueness.
- Citations or links to the sources that matter most, with publication dates.
- Clear labelling of anything unverified, contested, or based on a single source.
- Totals distinguished from starting prices; timezones stated for every time.

## Related skills

- [`browser-connectors`](../browser-connectors/SKILL.md) — to check live facts at the actual provider instead of relying on search snippets.
- [`writing-blogging`](../writing-blogging/SKILL.md) — so published pieces rest on current, sourced facts.
- [`seo`](../seo/SKILL.md) — to research what people actually search before choosing topics and keywords.
