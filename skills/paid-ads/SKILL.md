---
name: paid-ads
description: Use for paid advertising on Google, Meta, and similar platforms: campaign structure, ad copy, budgets, targeting, and performance review with spend approval.
version: 2.0.0
license: MIT
---

# Paid Ads

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use when planning, launching, or reviewing paid campaigns on Google Ads, Meta (Facebook/Instagram), LinkedIn, YouTube, or similar platforms: choosing objectives, structuring campaigns, writing ad copy, setting budgets, or diagnosing why ads are not converting. Also use before any spend increase.

## Inputs to collect

- The offer: product/service, price, landing page URL, and what counts as a conversion
- Monthly/daily budget ceiling and the maximum acceptable cost per conversion
- Target audience: location, demographics, interests, existing customer lists
- Platform accounts available and whether conversion tracking is installed
- Past campaign data, if any: spend, clicks, conversions, best/worst ads
- Compliance constraints: industry rules, claims that cannot be made, brand guidelines

## Workflow

1. Define the economics before the ads: conversion value, target cost per acquisition, and break-even ROAS. If the numbers cannot work at realistic click costs, say so before spending anything.
2. Verify tracking first: conversion tags/pixels installed and test-fired, UTM parameters planned, landing page loading fast on mobile with one clear call to action. Never launch spend against broken measurement.
3. Structure campaigns by intent and funnel stage, not by guesswork: separate prospecting from retargeting, branded search from generic, and one clear objective per campaign so budgets and learning stay clean.
4. Build targeting in layers: location and language first, then audience signals (search keywords, interests, lookalikes from real customers), with negative keywords/audiences to exclude irrelevant traffic from day one.
5. Write ad copy with honest claims: specific benefit, proof where available, clear call to action, and message match with the landing page. No misleading before/after, fake urgency, guaranteed results, or claims the product cannot support; check platform ad policies for the category.
6. Set budget caps and approval gates: daily and lifetime caps, a test budget for new campaigns, and explicit user approval before launching, raising budgets, or expanding to a new platform. Start small, prove conversion, then scale in steps (for example 20–30% at a time) while watching cost per conversion.
7. Review on a schedule with enough data: judge ads by cost per conversion and conversion rate, not clicks or CTR alone; kill clear losers, refresh fatigued creative, and change one variable at a time so results are interpretable.
8. Report honestly: spend, conversions, cost per conversion, and what was learned, including campaigns that failed. Never guarantee ROAS, sales, or lead volume — platforms auction attention; outcomes depend on offer, market, and budget.

## Quality gate — before delivering

- [ ] Conversion tracking verified working before any spend
- [ ] Daily/lifetime budget caps set, with explicit approval to launch
- [ ] Target cost per acquisition and break-even point stated
- [ ] Ad claims honest, policy-compliant, and matched to the landing page
- [ ] Negative keywords/audiences and exclusions in place
- [ ] Review date and kill/scale criteria agreed in advance

## Pitfalls

- Launching before conversion tracking works, then optimising blind
- Scaling budget fast and resetting platform learning or blowing past profitable CPA
- Judging ads by clicks/CTR while ignoring cost per conversion
- Sending paid traffic to a slow or generic homepage instead of a matched landing page
- Promising guaranteed returns to justify spend

## Deliverable

A campaign plan ready to build: structure, audiences/keywords, ad copy variants, budget caps with approval points, tracking checklist, and a review schedule with kill/scale rules.

## Example prompts

```
Plan a Google Search campaign for [product/service] in [location]. Budget cap: [amount]/day, target cost per [lead/sale]: [amount], landing page: [URL]. Give me campaign structure, keyword groups, negative keywords, 3 ad variants per group, and what to check before launch.
```

```
Review my Meta ads results: spend [amount], clicks [number], conversions [number], cost per conversion [amount], best ad [description], worst ad [description]. Tell me what to kill, what to scale, and the next 3 tests — with budget caps.
```

```
Write 5 ad copy variants for [offer] aimed at [audience] on [platform]. Angle each differently (pain, proof, curiosity, offer, objection) without misleading claims or fake urgency, and match each to a landing-page headline.
```

## Output format

- Economics summary: target CPA, break-even ROAS, budget caps
- Campaign structure table (campaign, objective, audience/keywords, budget)
- Ad copy variants, labelled by angle
- Pre-launch checklist: tracking, landing page, policy, approvals
- Review plan: metrics, thresholds, and dates for kill/scale decisions

## Related skills

- [`seo`](../seo/SKILL.md) — pair paid search with organic rankings so you are not renting all your traffic
- [`business-marketing`](../business-marketing/SKILL.md) — align campaigns with positioning, offers, and the wider funnel
- [`lead-generation`](../lead-generation/SKILL.md) — turn ad clicks into qualified leads with follow-up that converts
