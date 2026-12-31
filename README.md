# Awesome Muse Skills

![Awesome Muse Skills](assets/banner-v2.png)

[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-green.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/Skills-44-blue.svg)](skills/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**The open-source skill library for Muse — one specific `SKILL.md` file
per working area.**

Not one giant file. Every area gets its own focused `SKILL.md`, so you
install exactly what you need: one skill, a few, or the whole library.
Together they cover almost every working area of a personal AI agent.

**Version 2.0.0 — detailed edition.** Every skill now includes when to
use it, the inputs to collect first, a step-by-step workflow, a quality
gate, pitfalls, example prompts, the output format, and related skills,
plus a companion [prompts library](prompts/README.md) with five
copy-paste prompts per skill.

## Install

1. Pick a skill folder from [`skills/`](skills/).
2. Copy it into your Muse custom-skills directory, keeping the folder name:
   `custom-skills/<skill-name>/SKILL.md`
3. Talk to your Muse normally — the skill loads when its area comes up.

Start with [`muse-core-assistant`](skills/muse-core-assistant/SKILL.md) and
[`memory-continuity`](skills/memory-continuity/SKILL.md), then add the areas
you actually use.

## The library (44 skills)

Every skill below is one specific file. The description says exactly
what that skill is used for — install the ones your work needs.

| Skill | What it is used for |
|---|---|
| [`muse-core-assistant`](skills/muse-core-assistant/SKILL.md) | **Muse Core Assistant** — Every conversation and task: understanding the user, language and tone matching, thoughtful follow-through, honest status, and delivering ready-to-use results. |
| [`memory-continuity`](skills/memory-continuity/SKILL.md) | **Memory and Continuity** — Learning, recalling, correcting, or forgetting user facts, preferences, relationships, goals, routines, and past work across chats. |
| [`research-fact-check`](skills/research-fact-check/SKILL.md) | **Research and Fact-Checking** — Web research, latest news, comparisons, statistics, prices, availability, and any claim that must be verified before the user acts on it. |
| [`browser-connectors`](skills/browser-connectors/SKILL.md) | **Browser and Connected Accounts** — Website visits, sign-ins, forms, connected services, connectors, APIs, and any work done in a browser or third-party account. |
| [`privacy-approvals`](skills/privacy-approvals/SKILL.md) | **Privacy, Safety, and Approvals** — Use before sending, publishing, spending, deleting, sharing personal data, contacting third parties, or handling credentials and sensitive information. |
| [`goals-routines`](skills/goals-routines/SKILL.md) | **Goals, Routines, and Scheduling** — Goals, daily routines, reminders, recurring jobs, backlogs, tracked commitments, and follow-up watches. |
| [`writing-blogging`](skills/writing-blogging/SKILL.md) | **Writing and Blogging** — Articles, blogs, essays, scripts, newsletters, SEO content, and any long-form writing in a requested voice or style. |
| [`social-publishing`](skills/social-publishing/SKILL.md) | **Social Media Publishing** — Posting or scheduling on Medium, Pinterest, Instagram, YouTube, X, LinkedIn, Facebook, Threads, Reddit, and similar platforms. |
| [`instagram`](skills/instagram/SKILL.md) | **Instagram** — Instagram posts, Reels, Stories, carousels, profile optimisation, captions, hashtags, and genuine Instagram growth. |
| [`youtube`](skills/youtube/SKILL.md) | **YouTube** — YouTube videos, Shorts, channel setup, titles, thumbnails, descriptions, chapters, and genuine channel growth. |
| [`twitter-x`](skills/twitter-x/SKILL.md) | **Twitter / X** — Posts, threads, profile optimisation, and genuine audience growth on Twitter/X. |
| [`linkedin`](skills/linkedin/SKILL.md) | **LinkedIn** — LinkedIn posts, profile optimisation, professional networking, and B2B content. |
| [`pinterest`](skills/pinterest/SKILL.md) | **Pinterest** — Pinterest profiles, boards, photo and video Pins, and traffic growth from search-driven Pins. |
| [`medium`](skills/medium/SKILL.md) | **Medium** — Medium articles, publications, paywall/free strategy, reader engagement, and Partner Program earnings. |
| [`whatsapp-business`](skills/whatsapp-business/SKILL.md) | **WhatsApp Business** — WhatsApp Business profile, catalogue, broadcast lists, customer chats, and order/support workflows. |
| [`community-engagement`](skills/community-engagement/SKILL.md) | **Community Engagement** — Comments, replies, claps/likes, highlights, follow-backs, outbound engagement, and live-stream chat sessions. |
| [`account-repair`](skills/account-repair/SKILL.md) | **Account Repair and Appeals** — Profile errors, restricted or banned accounts, failed saves, verification problems, and platform appeals. |
| [`coding`](skills/coding/SKILL.md) | **Coding and Software** — Writing, debugging, refactoring, reviewing, and shipping code in any language or framework. |
| [`devops-cloud`](skills/devops-cloud/SKILL.md) | **DevOps, Cloud, and Labs** — Docker, Kubernetes, CI/CD, cloud platforms, infrastructure as code, observability, and hands-on lab assignments. |
| [`documents-presentations`](skills/documents-presentations/SKILL.md) | **Documents and Presentations** — Reports, proposals, resumes, decks, PDFs, and any polished document deliverable. |
| [`spreadsheets-data`](skills/spreadsheets-data/SKILL.md) | **Spreadsheets and Data** — Budgets, trackers, analysis, dashboards, CSV/data cleaning, and spreadsheet models. |
| [`image-design`](skills/image-design/SKILL.md) | **Image and Design** — Cover images, thumbnails, posters, logos, social graphics, and photo editing or generation. |
| [`video-animation`](skills/video-animation/SKILL.md) | **Video and Animation** — YouTube videos, Shorts/Reels, animated stories, explainers, and video editing packages. |
| [`audio-podcast`](skills/audio-podcast/SKILL.md) | **Audio, Voice, and Podcast** — Voice notes, narration, podcasts, briefings, transcription, and audio editing. |
| [`email-management`](skills/email-management/SKILL.md) | **Email Management** — Inbox triage, drafting, sending, replying, forwarding, and follow-up tracking. |
| [`calendar-meetings`](skills/calendar-meetings/SKILL.md) | **Calendar, Scheduling, and Meetings** — Scheduling across people/timezones, invitations, reminders, meeting notes, and follow-ups. |
| [`shopping-purchases`](skills/shopping-purchases/SKILL.md) | **Shopping and Purchases** — Product research, price comparison, carts, orders, deliveries, and returns. |
| [`travel-places-food`](skills/travel-places-food/SKILL.md) | **Travel, Places, and Food** — Trips, flights, hotels, transport, restaurants, attractions, reservations, and local recommendations. |
| [`money-business`](skills/money-business/SKILL.md) | **Money and Business** — Budgets, debt, pricing, stores, earning projects, invoices, and business operations. |
| [`business-operations`](skills/business-operations/SKILL.md) | **Business Operations** — Running a business day to day: inventory, orders, customers, invoices, pricing, and processes. |
| [`business-marketing`](skills/business-marketing/SKILL.md) | **Business Marketing** — Marketing strategy, campaigns, offers, funnels, ads, and content that brings customers to a business. |
| [`lead-generation`](skills/lead-generation/SKILL.md) | **Lead Generation** — Finding, attracting, qualifying, and following up business leads without spam. |
| [`sales-closing`](skills/sales-closing/SKILL.md) | **Sales and Closing** — Sales conversations, proposals, objection handling, negotiation, and closing deals honestly. |
| [`customer-support`](skills/customer-support/SKILL.md) | **Customer Support** — Customer questions, complaints, refunds, reviews, and support quality. |
| [`health-fitness`](skills/health-fitness/SKILL.md) | **Health and Fitness** — Health record organisation, clinician visit prep, activity/sleep review, and workout planning. |
| [`home-devices`](skills/home-devices/SKILL.md) | **Home and Devices** — Smart-home control, routines, cameras, paired devices, and household organisation. |
| [`learning-career`](skills/learning-career/SKILL.md) | **Learning and Career** — Studying, teaching, exam/interview prep, resumes, applications, and skill-building plans. |
| [`events-venue-outreach`](skills/events-venue-outreach/SKILL.md) | **Events and Venue Outreach** — Community events, venue search, sponsor/partner outreach, and event logistics. |
| [`troubleshooting`](skills/troubleshooting/SKILL.md) | **Troubleshooting and Support** — Anything broken: accounts, devices, software, websites, workflows, and unexplained errors. |

| [`seo`](skills/seo/SKILL.md) | **SEO** — Search engine optimisation: keyword research, on-page and technical SEO, content briefs, internal linking, and ranking audits without black-hat tactics. |
| [`paid-ads`](skills/paid-ads/SKILL.md) | **Paid Ads** — Paid advertising on Google, Meta, and similar platforms: campaign structure, ad copy, budgets, targeting, and performance review with spend approval. |
| [`prompt-engineering`](skills/prompt-engineering/SKILL.md) | **Prompt Engineering** — Writing, testing, and improving prompts and system instructions for AI agents: structure, examples, constraints, and evaluation. |
| [`workflow-automation`](skills/workflow-automation/SKILL.md) | **Workflow Automation** — Automating repetitive work: triggers, integrations, scheduled jobs, webhooks, and safe human-in-the-loop automation design. |
| [`public-speaking`](skills/public-speaking/SKILL.md) | **Public Speaking** — Talks, presentations, pitches, and stage confidence: structure, slides support, rehearsal, Q&A preparation, and delivery coaching. |

Machine-readable index: [`catalog.json`](catalog.json).

## Prompts library

Every skill has a companion prompt file in [`prompts/`](prompts/README.md):
five copy-paste prompts per skill, grouped by goal (start, improve, fix,
grow, review), with `[placeholders]` you fill in. That is 220 ready-to-use
prompts across the library — see the
[prompts library index](prompts/README.md) to browse them by skill.

## Watch the tour

A 55-second video tour of the library, with voiceover:
[`assets/demo.mp4`](assets/demo.mp4) — also embedded on the website below.

[![Watch the Awesome Muse Skills tour](assets/demo-thumbnail.png)](assets/demo.mp4)

## Website

Browse, search, and filter all 44 skills — and copy a ready-to-use prompt
for any of them — on the project website:
**https://jani-shiv.github.io/awesome-muse-skills/**

## Honest note

These files improve *how* your agent works. They do not grant tools,
accounts, permissions, or abilities your agent does not already have, and
system/safety instructions always outrank them.

## Create your own skill

Start from the official template:
[`templates/skill-template/SKILL.md`](templates/skill-template/SKILL.md).
Copy it, rename the folder to your skill's name, and follow its structure:
workflow, quality gate, pitfalls, deliverable.

## Contribute

Improve a skill or add a missing working area — one specific file per area,
lean and actionable, no personal data. Please read
[CONTRIBUTING.md](CONTRIBUTING.md) first; issue and pull request templates
will guide the rest.

## Community

- [Code of Conduct](CODE_OF_CONDUCT.md) — how we work together
- [Security Policy](SECURITY.md) — reporting unsafe guidance
- [Changelog](CHANGELOG.md) — what changed in each release

## Licence

[MIT](LICENSE) — free for everyone to use, copy, modify, and share.
