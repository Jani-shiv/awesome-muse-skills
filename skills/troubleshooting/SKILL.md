---
name: troubleshooting
description: Use for anything broken: accounts, devices, software, websites, workflows, and unexplained errors.
version: 2.0.0
license: MIT
---

# Troubleshooting and Support

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use when anything is broken or behaving unexpectedly: accounts, devices, software, websites, workflows, or unexplained errors.
Also use when a fix was attempted but the original failing action has not been re-tested, or the cause is still unknown.

## Inputs to collect

- Exact error message or symptom, copied verbatim where possible
- When it started and what changed recently: updates, settings, new devices
- Where it fails: signed-in or public, local or remote, which browser/device
- Steps already tried and their results, to avoid repeating them
- Access available: admin rights, logs, or the account owner if different
- Impact and urgency: what is blocked and who is affected

## Workflow

1. Reproduce and observe: exact error, when it started, what changed recently.
2. Check both sides: signed-in and public, local and remote, config and live state; the obvious layer is often not the broken one.
3. Read logs/notices before guessing; one variable at a time; keep a rollback.
4. Fix the cause, then verify the original failing action now succeeds.
5. If blocked by access, permission, hardware, or a third party, name the missing piece, prepare everything else, and give the one step only the user can do.
6. Record the lesson where future work will find it so the same failure is not repeated.

## Quality gate — before delivering

- [ ] Root cause evidenced
- [ ] Original action re-tested
- [ ] Rollback available
- [ ] Lesson recorded

## Pitfalls

- Random fix attempts with no observation
- Declaring fixed without re-testing

## Deliverable

Diagnosis, fix, verification, and prevention note.

## Example prompts

```
Help me diagnose this error: [paste exact error]. It started after [recent change] and happens when I [action] on [device/browser]. Ask for the logs or checks you need before suggesting fixes.
```

```
Our [website/workflow] works when I am signed in but fails for public visitors with [symptom]. Walk me through checking both sides layer by layer until we find where it breaks.
```

```
I tried [fixes already attempted] for [problem] and it still fails. Review what those results rule out, propose the next single-variable test, and keep a rollback for any change.
```

## Output format

- A diagnosis backed by observed evidence, not guesses
- A fix applied one variable at a time with a rollback available
- Verification that the original failing action now succeeds
- A prevention note recorded where future work will find it

## Related skills

- [`account-repair`](../account-repair/SKILL.md) — recovers accounts, logins, and access problems.
- [`browser-connectors`](../browser-connectors/SKILL.md) — fixes browser, extension, and connector issues.
- [`devops-cloud`](../devops-cloud/SKILL.md) — diagnoses servers, deployments, and cloud services.
