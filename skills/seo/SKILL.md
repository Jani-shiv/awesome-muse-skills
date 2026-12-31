---
name: seo
description: Use for search engine optimisation: keyword research, on-page and technical SEO, content briefs, internal linking, and ranking audits without black-hat tactics.
version: 2.0.0
license: MIT
---

# SEO

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use when a page, article, product, or whole site needs to be found on Google or another search engine: choosing keywords, writing or fixing a page, diagnosing a ranking drop, or planning content that earns organic traffic. Also use before publishing anything meant to rank, not only after it fails to.

## Inputs to collect

- The site or page URL, and what it sells or offers
- The target audience, country/language, and the action a visitor should take
- Seed keywords or topics already in mind, plus known competitors
- Access or exports from Search Console / analytics, if available
- What has already been tried, and any recent site changes or migrations
- Constraints: CMS/platform, who can edit code, publishing capacity

## Workflow

1. Start from search intent, not volume alone: classify each target query as informational, navigational, commercial, or transactional, and only target pages that can honestly satisfy that intent better than what already ranks.
2. Research keywords in clusters: one primary query per page, supported by closely related long-tail variants; check the live results page for format (guide, list, tool, video), difficulty signals, and whether the topic is winnable at the site's current authority.
3. Audit before writing: indexability (robots, noindex, canonicals, sitemap), crawl errors, duplicate/thin pages, page speed and Core Web Vitals, mobile rendering, structured data, and broken internal links. Fix blocking technical issues first; content cannot rank if it cannot be indexed.
4. Build a content brief per page: target query and intent, title and meta description written for click-through without clickbait, heading structure, questions the page must answer, evidence/examples to include, and internal links in and out with descriptive anchor text.
5. On-page optimisation: one clear H1, query in the title and early copy where natural, readable structure, image alt text, and a direct answer near the top for informational queries. Write for the reader first; keyword stuffing, cloaking, doorway pages, and spun or mass-generated thin content are never acceptable.
6. Internal linking and site structure: every important page reachable in a few clicks from the homepage, orphan pages linked from relevant hubs, no competing pages targeting the same query (cannibalisation) without a deliberate merge or differentiation.
7. Authority the honest way: earn links through genuinely useful assets, original data, tools, and outreach to relevant sites. Never buy links, use link schemes, private blog networks, fake reviews, or comment spam; state plainly that these risk manual penalties.
8. Measure and iterate: track impressions, clicks, average position, and conversions per query in Search Console over weeks, not days. Report what changed, what likely caused it, and the next test. Never promise a ranking position or timeline — search engines do not guarantee either.

## Quality gate — before delivering

- [ ] Every target query mapped to one page with matching search intent
- [ ] Technical blockers (indexing, canonical, speed, mobile) checked, not assumed
- [ ] Title/meta/heading structure written for humans, no stuffing or clickbait
- [ ] Internal links planned with descriptive anchors, no orphan target pages
- [ ] No black-hat tactic recommended; risks of shortcuts stated plainly
- [ ] Measurement plan defined (queries, metrics, review date)

## Pitfalls

- Chasing high-volume keywords the site cannot realistically rank for yet
- Publishing many thin pages instead of one page that fully answers the query
- Changing URLs, titles, or structure without redirects and a before/after record
- Treating SEO as one-time setup instead of ongoing measurement and refresh
- Buying links or traffic and risking a penalty that wipes out organic growth

## Deliverable

A prioritised SEO plan or audit: keyword-to-page map, technical fixes, content briefs, internal-linking changes, and a measurement checklist with a review date.

## Example prompts

```
Audit my site [URL] for SEO. It offers [product/service] to [audience] in [country]. List technical blockers first, then the 10 pages with the best ranking potential and exactly what to change on each.
```

```
Build a keyword cluster and content brief for a page about [topic]. Target audience: [audience]. Give me the primary query, search intent, supporting long-tail queries, title/meta options, heading outline, and internal links to add.
```

```
My page [URL] dropped from position [X] to [Y] for "[keyword]" around [date]. Diagnose likely causes — indexing, content, competitors, site changes — and give me a recovery plan in priority order. White-hat fixes only.
```

## Output format

- Summary: biggest opportunity and biggest blocker, in plain language
- Keyword-to-page map table (query, intent, page, priority)
- Technical fixes list, ordered by impact and effort
- Content briefs or on-page changes, ready to hand to a writer/developer
- Measurement plan: metrics, tool, and review date

## Related skills

- [`writing-blogging`](../writing-blogging/SKILL.md) — turn SEO briefs into articles people actually finish reading
- [`business-marketing`](../business-marketing/SKILL.md) — connect organic traffic to offers, funnels, and revenue
- [`research-fact-check`](../research-fact-check/SKILL.md) — verify facts and statistics before they go into ranking content
