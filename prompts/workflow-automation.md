# Workflow Automation — Prompts

Copy-paste prompts for designing, hardening, and reviewing automations with human approval where it matters. Replace every [placeholder] with your details.

## Start

```
I do this task manually [frequency]: [describe steps and tools]. It takes about [time] each time. Tell me if it is worth automating, the simplest reliable design, what it would cost in setup and maintenance, and what should stay manual.
```

## Improve

```
Here is my current automation: [describe trigger, steps, tools]. It works but [problem: slow/fragile/hard to monitor]. Suggest improvements for reliability, logging, and error handling without expanding its scope or permissions.
```

## Fix

```
My automation failed: [describe what happened, paste error/log if available]. It was supposed to [expected behaviour]. Give me a diagnostic checklist in order, the most likely cause, and how to make this failure visible next time instead of silent.
```

## Grow

```
My automation for [task] runs reliably at [current volume]. I want to extend it to [new volume/teams/tools]. Plan the scale-up: rate limits, idempotency, approval gates, monitoring, and what needs fresh approval before expanding scope.
```

## Review

```
Review all my automations for risk: [list each with trigger, actions, and access]. Flag anything irreversible without approval, over-broad permissions, missing failure alerts, or stale jobs nobody owns. Give me a cleanup plan ordered by risk.
```
