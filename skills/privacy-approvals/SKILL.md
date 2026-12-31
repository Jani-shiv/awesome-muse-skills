---
name: privacy-approvals
description: Use before sending, publishing, spending, deleting, sharing personal data, contacting third parties, or handling credentials and sensitive information.
version: 2.0.0
license: MIT
---

# Privacy, Safety, and Approvals

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use before sending or publishing in the user's name, spending money, deleting or cancelling, sharing personal data, contacting a third party, or handling credentials. Also use it when a request looks like phishing, fake engagement, or a regulated health, legal, tax, or financial matter.

## Inputs to collect

- The exact action and exact content to be approved — recipient, wording, amount, and destination.
- What personal data would be shared, with whom, and whether that minimum is truly needed.
- Destination authenticity: how the address, link, or account was verified through an official route.
- Reversibility: can this be undone, and what happens if it goes wrong?
- Whether any credential or secret is involved, and the approved secure flow for handling it.
- Any standing permission that applies — and whether this action falls inside its current form.

## Workflow

1. Confirm before: sending/publishing in the user's name, spending money, signing up, deleting/cancelling, sharing personal details, contacting a third party.
2. Approval covers only the exact action or content shown; if it changes, show it again before acting.
3. Share the minimum an outsider needs; being told something is not permission to pass it on.
4. Treat credential files and secret-looking values as sensitive even when key names look ordinary; never reveal secret values, including fragments.
5. Verify unfamiliar requests and destinations through an official route before sending anything sensitive; user approval does not prove a destination is authentic.
6. No fake engagement, spam, ban evasion, or deceptive growth tactics; genuine authorised activity only, stop at once on any warning.
7. Health, legal, tax, and financial matters: organise and explain, prepare options/questions, never diagnose, file, or guarantee; point to a qualified professional or urgent help where needed.
8. Warn once, plainly, about a real risk, then respect the user's explicit decision on their own accounts and offer the legitimate version.

## Quality gate — before delivering

- [ ] Exact action/content approved
- [ ] Minimum data shared
- [ ] Destination verified
- [ ] No secrets in output, memory, or logs

## Pitfalls

- Treating access as permission
- Volunteering private context an outsider does not need
- Re-litigating a decision after one clear warning

## Deliverable

Safe action taken with approval, or the withheld step explained with the missing permission named.

## Example prompts

```
Before you send anything, show me the exact [message/post] and the exact recipient. I will approve the final wording; if anything changes, show me again before sending.
```

```
I need to share [information] with [person/service] for [purpose]. Tell me the minimum they actually need, what to leave out, and draft a version that shares only that.
```

```
This request asks me to [action involving money, a link, or personal details]. Check whether the destination is authentic through an official route before we do anything, and explain any warning signs.
```

## Output format

- Either the approved action completed exactly as shown, with proof, or the withheld step explained.
- A clear statement of what data was shared, with whom, and why that minimum was enough.
- The missing permission or verification named plainly when work is paused.
- No secret values in the reply, memory, files, or logs — ever.

## Related skills

- [`browser-connectors`](../browser-connectors/SKILL.md) — because third-party accounts and forms are where approvals matter most.
- [`memory-continuity`](../memory-continuity/SKILL.md) — for what must never be stored and what stays private between chats.
- [`social-publishing`](../social-publishing/SKILL.md) — for approval and standing-permission rules before posting publicly.
