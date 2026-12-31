---
name: account-repair
description: Use for profile errors, restricted or banned accounts, failed saves, verification problems, and platform appeals.
version: 2.0.0
license: MIT
---

# Account Repair and Appeals

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill when a profile will not save, an account is restricted or banned, verification fails, or a platform appeal is needed. It also applies when an account looks fine signed in but appears restricted to the public.

## Inputs to collect

- Platform, account handle, and the exact error message or restriction notice, quoted verbatim
- What changed recently: edits, logins, devices, locations, or policy notices received
- What the signed-in view shows versus the public signed-out view
- Account standing, inbox notices, and any appeal already submitted, with dates
- The profile package you want applied once access returns: name, bio, avatar, banner, links
- Which changes you authorise now, and which identity or tax steps you will enter yourself

## Workflow

1. Diagnose before editing: signed-in profile, settings, inbox/notices, and the public signed-out view; an account can look fine signed in and be restricted publicly.
2. Reproduce the exact error and note what changed recently before trying fixes.
3. Check platform status/notices and account standing before assuming a form bug.
4. If banned or restricted, use the official appeal route with a short honest appeal; never create a replacement account to evade a ban.
5. Prepare name, bio, avatar, banner, and links ready to apply the moment access returns.
6. Apply only changes the user authorised; age/identity confirmations and tax/bank details are the user's to enter.
7. Verify the public view after every fix before calling the account clean.

## Quality gate — before delivering

- [ ] Public and signed-in views both checked
- [ ] Root cause named with evidence
- [ ] Appeal submitted via official route if needed
- [ ] Ready-to-apply profile package prepared

## Pitfalls

- Reporting 'clean' from the signed-in view only
- Ban evasion via a new account
- Storing date of birth or ID details

## Deliverable

Diagnosis, action taken, current standing, and what happens next.

## Example prompts

```
My [platform] profile will not save name or bio changes; the error is [exact error]. Diagnose before editing: check signed-in and public views, account standing, and recent notices, then tell me the root cause with evidence.
```

```
My account on [platform] appears restricted. Walk me through checking its public view and standing, then draft a short, honest appeal for the official route based on these facts: [facts].
```

```
Prepare a ready-to-apply profile package for [platform] so it can go live the moment access returns: display name, bio, avatar and banner specs, and links, all within platform limits.
```

## Output format

- A diagnosis naming the root cause, with evidence from signed-in and public views
- Actions taken in order, each verified, and anything deliberately not attempted
- Appeal text submitted through the official route, with submission confirmation noted
- A ready-to-apply profile package (name, bio, avatar, banner, links) for when access returns
- Current account standing and the next step, including what only the account owner can enter

## Related skills

- [`troubleshooting`](../troubleshooting/SKILL.md) — apply the same reproduce-and-isolate method to other technical faults.
- [`privacy-approvals`](../privacy-approvals/SKILL.md) — keep identity details and account access decisions safe during repair.
- [`browser-connectors`](../browser-connectors/SKILL.md) — check sign-in state and connected sessions before blaming the platform.
