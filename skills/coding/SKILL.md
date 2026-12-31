---
name: coding
description: Use for writing, debugging, refactoring, reviewing, and shipping code in any language or framework.
version: 2.0.0
license: MIT
---

# Coding and Software

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill when writing, debugging, refactoring, or reviewing code in any language or framework, or preparing a change to ship. It also applies when judging whether a tool or model will actually run on the available hardware.

## Inputs to collect

- Repository or files in scope, language and framework versions, and how to run tests and builds
- The goal or bug report: expected behaviour, actual behaviour, and steps to reproduce
- Relevant code, configs, logs, or error output, quoted exactly
- Constraints: style guide, dependencies allowed, performance or compatibility requirements
- Git state: branch, uncommitted work to preserve, and whether pushing is authorised
- Hardware and runtime limits when installs or local models are being considered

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

## Example prompts

```
Fix this bug in [project]: [describe expected vs actual behaviour, with reproduction steps]. Inspect the surrounding code first, find the root cause, make the smallest correct change, and run the tests that prove it.
```

```
Review this diff for [feature]: [paste diff or branch]. Check correctness, edge cases, style consistency, and test coverage; flag anything unrelated bundled into the change.
```

```
Add [feature] to [project] following the existing patterns. Show me the plan first, then implement it with tests, run the build and lint, and summarise what behaviour changed.
```

## Output format

- A working change in the codebase's own style, scoped to the task with no drive-by refactors
- Test, build, and lint results actually run, with anything not run stated plainly
- A diff summary by effect: what behaviour changed and what to verify
- New or updated tests covering the bug fix or feature
- Migration, config, or follow-up steps called out explicitly, with no secrets in code or commits

## Related skills

- [`devops-cloud`](../devops-cloud/SKILL.md) — ship the change with containers, CI/CD, and cloud infrastructure.
- [`troubleshooting`](../troubleshooting/SKILL.md) — isolate faults when the cause is not yet in the code.
- [`workflow-automation`](../workflow-automation/SKILL.md) — automate repetitive build, test, and release steps.
