---
name: workflow-automation
description: Use for automating repetitive work: triggers, integrations, scheduled jobs, webhooks, and safe human-in-the-loop automation design.
version: 2.0.0
license: MIT
---

# Workflow Automation

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use when the same manual task keeps recurring — copying data between tools, sending routine messages, generating reports, checking statuses — and it should run on a trigger or schedule instead. Also use when an existing automation is unreliable, double-firing, or doing more than it was approved to do.

## Inputs to collect

- The manual process step by step, including exceptions and who does each step
- Trigger: schedule, event, webhook, form, email, or manual start — and frequency
- Systems involved and how they connect (API, webhook, connector, export)
- Volume and stakes: how many items, what an error costs, what is irreversible
- Data sensitivity: personal, financial, or credential data in the flow
- Who approves, who gets notified, and what "done" looks like

## Workflow

1. Map the process before automating it: trigger, inputs, steps, decisions, outputs, exceptions. Automating a broken or undefined process only makes the mess faster; fix or simplify the process first.
2. Choose the smallest reliable mechanism: a scheduled job for time-based work, a webhook/event trigger for real-time work, a form or button for human-started work. Prefer official APIs and connectors over screen-scraping or brittle workarounds.
3. Design for failure from the start: retries with backoff for transient errors, idempotency so a re-run does not duplicate sends/charges/records, timeouts, and a dead-letter path where failed items wait for a human instead of vanishing.
4. Put humans in the loop where stakes are high: approval before sending messages, spending money, deleting data, or publishing publicly. Draft-and-approve beats fully automatic for anything irreversible or reputation-bearing.
5. Handle credentials and data safely: secrets in a vault or environment store, never in code, logs, or the workflow text; least-privilege access per integration; personal data only where the task requires it, with retention stated.
6. Build in observable steps: log start, key decisions, and outcome for every run; notify on failure (not only success); make runs inspectable so "did it run, what did it do" is answerable without guessing.
7. Test with realistic data before going live: normal case, empty case, duplicate trigger, malformed input, and downstream service down. Run in draft/shadow mode first when the automation touches customers or money.
8. Document and bound it: purpose, trigger, owner, how to pause/disable, what it must never do, and a review date. Scope stays exactly what was approved — new actions, recipients, or schedules need fresh approval, not silent expansion.

## Quality gate — before delivering

- [ ] Process mapped, including exceptions, before any tool was chosen
- [ ] Trigger, schedule, and scope exactly match what was approved
- [ ] Idempotent: re-running does not duplicate sends, charges, or records
- [ ] Human approval gate on irreversible or outward-facing actions
- [ ] Secrets stored safely; least-privilege access; no credentials in logs
- [ ] Failure path tested: retries, alerts, and a way to pause/disable

## Pitfalls

- Automating an undefined process and cementing its mistakes at scale
- No idempotency, so a retry sends the email or charge twice
- Silent failures: the job stops running and nobody notices for weeks
- Over-broad permissions and credentials pasted into workflow text
- Scope creep: quietly adding recipients, actions, or frequency without approval

## Deliverable

A working or build-ready automation: process map, trigger and integration design, approval gates, error handling, test evidence, and operator documentation including how to pause it.

## Example prompts

```
Automate this recurring task: [describe process]. It happens [frequency], uses [tools], and involves [data]. Map the process, choose trigger and integrations, mark where human approval is required, and list failure cases to test before launch.
```

```
Design a scheduled job that runs [task] every [schedule] and reports to [channel/person]. Include idempotency, retry rules, failure alerts, logging, and a pause/disable method. Nothing outward-facing without my approval.
```

```
My automation [describe] sometimes [failure: duplicates/silent stops/wrong data]. Diagnose likely causes from this description/log: [paste], and give me a fix plan ordered by risk.
```

## Output format

- Process map: trigger → steps → decisions → outputs → exceptions
- Design choices: mechanism, integrations, and why
- Safety design: approval gates, idempotency, credential handling, scope limits
- Test plan and results, including failure cases
- Operator notes: monitoring, alerts, pause/disable, review date

## Related skills

- [`prompt-engineering`](../prompt-engineering/SKILL.md) — write and test the AI steps inside an automated workflow
- [`business-operations`](../business-operations/SKILL.md) — decide which processes are worth automating at all
- [`privacy-approvals`](../privacy-approvals/SKILL.md) — set approval and data-handling rules automations must respect
