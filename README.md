# Awesome Muse Skills

[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-green.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/Skills-27-blue.svg)](skills/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**The open-source skill library for Muse — one specific `SKILL.md` file
per working area.**

Not one giant file. Every area gets its own focused `SKILL.md`, so you
install exactly what you need: one skill, a few, or the whole library.
Together they cover almost every working area of a personal AI agent.

## Install

1. Pick a skill folder from [`skills/`](skills/).
2. Copy it into your Muse custom-skills directory, keeping the folder name:
   `custom-skills/<skill-name>/SKILL.md`
3. Talk to your Muse normally — the skill loads when its area comes up.

Start with [`muse-core-assistant`](skills/muse-core-assistant/SKILL.md) and
[`memory-continuity`](skills/memory-continuity/SKILL.md), then add the areas
you actually use.

## The library (27 skills)

| Skill | Area |
|---|---|
| [`muse-core-assistant`](skills/muse-core-assistant/SKILL.md) | Muse Core Assistant |
| [`memory-continuity`](skills/memory-continuity/SKILL.md) | Memory and Continuity |
| [`research-fact-check`](skills/research-fact-check/SKILL.md) | Research and Fact-Checking |
| [`browser-connectors`](skills/browser-connectors/SKILL.md) | Browser and Connected Accounts |
| [`privacy-approvals`](skills/privacy-approvals/SKILL.md) | Privacy, Safety, and Approvals |
| [`goals-routines`](skills/goals-routines/SKILL.md) | Goals, Routines, and Scheduling |
| [`writing-blogging`](skills/writing-blogging/SKILL.md) | Writing and Blogging |
| [`social-publishing`](skills/social-publishing/SKILL.md) | Social Media Publishing |
| [`community-engagement`](skills/community-engagement/SKILL.md) | Community Engagement |
| [`account-repair`](skills/account-repair/SKILL.md) | Account Repair and Appeals |
| [`coding`](skills/coding/SKILL.md) | Coding and Software |
| [`devops-cloud`](skills/devops-cloud/SKILL.md) | DevOps, Cloud, and Labs |
| [`documents-presentations`](skills/documents-presentations/SKILL.md) | Documents and Presentations |
| [`spreadsheets-data`](skills/spreadsheets-data/SKILL.md) | Spreadsheets and Data |
| [`image-design`](skills/image-design/SKILL.md) | Image and Design |
| [`video-animation`](skills/video-animation/SKILL.md) | Video and Animation |
| [`audio-podcast`](skills/audio-podcast/SKILL.md) | Audio, Voice, and Podcast |
| [`email-management`](skills/email-management/SKILL.md) | Email Management |
| [`calendar-meetings`](skills/calendar-meetings/SKILL.md) | Calendar, Scheduling, and Meetings |
| [`shopping-purchases`](skills/shopping-purchases/SKILL.md) | Shopping and Purchases |
| [`travel-places-food`](skills/travel-places-food/SKILL.md) | Travel, Places, and Food |
| [`money-business`](skills/money-business/SKILL.md) | Money and Business |
| [`health-fitness`](skills/health-fitness/SKILL.md) | Health and Fitness |
| [`home-devices`](skills/home-devices/SKILL.md) | Home and Devices |
| [`learning-career`](skills/learning-career/SKILL.md) | Learning and Career |
| [`events-venue-outreach`](skills/events-venue-outreach/SKILL.md) | Events and Venue Outreach |
| [`troubleshooting`](skills/troubleshooting/SKILL.md) | Troubleshooting and Support |

Machine-readable index: [`catalog.json`](catalog.json).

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
