---
name: troubleshooting
description: Use for anything broken: accounts, devices, software, websites, workflows, and unexplained errors.
version: 1.0.0
license: MIT
---

# Troubleshooting and Support

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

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
