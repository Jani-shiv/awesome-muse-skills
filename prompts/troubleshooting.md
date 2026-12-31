# Troubleshooting and Support — Prompts

Copy-paste prompts for the Troubleshooting and Support skill. Replace the [placeholders] with your own details before sending.

## Start

```
Something broke: [describe symptom]. Guide me through reproducing it and collecting the exact error, timing, and recent changes before we change anything.
```

## Improve

```
Here are the logs from [system] around the failure at [time]: [paste logs]. Identify the first real error, separate it from follow-on noise, and explain the likely cause.
```

## Fix

```
[Service] fails only for [group/condition] but works for others. Design tests that isolate whether it is permissions, configuration, or data.
```

## Grow

```
We fixed [incident]. Write a short prevention checklist and monitoring checks so this failure is caught early next time.
```

## Review

```
Review this incident summary: [paste]. Check that root cause, fix, verification, and rollback are all evidenced, and list what is still unproven.
```
