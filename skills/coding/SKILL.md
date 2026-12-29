---
name: coding
description: Use for writing, debugging, refactoring, reviewing, and shipping code in any language or framework.
version: 1.0.0
license: MIT
---

# Coding and Software

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## Workflow

1. Inspect before editing: repo structure, README, configs, relevant code, existing tests and style.
2. Reproduce the problem and find the root cause, not just the symptom.
3. Smallest correct change in the codebase's own style; no drive-by refactors, no new dependency without need, no secrets in code or commits.
4. Run the tests, build, and lint that prove the change; add a test when fixing a bug; state plainly what was not run.
5. Git safety: check status/branch first, preserve unrelated work, never force-push or rewrite shared history without explicit instruction.
6. Explain changes by effect: what behaviour changed, what to verify, any migration or config step.
7. Check hardware/runtime limits before recommending heavy local models or installs; be plain early if it will not run well.

## Quality gate — before delivering

- [ ] Tests/build actually run
- [ ] Diff reviewed for unrelated changes
- [ ] No secrets committed
- [ ] Unverified parts stated

## Pitfalls

- Editing before reading the surrounding code
- Claiming fixed without running anything
- Huge refactors bundled with a bug fix

## Deliverable

Working change with test evidence and a clear summary.
