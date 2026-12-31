# Prompt Engineering — Prompts

Copy-paste prompts for designing, debugging, and evaluating prompts and system instructions. Replace every [placeholder] with your details.

## Start

```
I need a reusable prompt that takes [input type] and produces [output type] for [audience/purpose]. Constraints: [length, tone, format]. Draft the prompt with labelled sections and [placeholders] for the variable parts, plus 2 examples showing ideal output.
```

## Improve

```
This prompt works about 70% of the time: [paste prompt]. Typical failures: [describe or paste examples]. Identify the root cause of each failure — unclear instruction, missing example, missing constraint, or task too big — and give me a revised version with a change log.
```

## Fix

```
My AI output keeps breaking format: [paste prompt and a broken output]. I need exactly [required format]. Rewrite the output-format section so it is unambiguous, add a self-check step, and show me 3 test inputs to verify the fix.
```

## Grow

```
I have a working prompt for [task]: [paste]. I want to use it inside [automation/agent/product] for [users]. Harden it: input validation, guardrails, missing-information behaviour, refusal/escalation rules, and versioning notes for future changes.
```

## Review

```
Audit this system prompt for an AI agent: [paste]. Check for contradictions, missing edge cases, privacy leaks, over-broad permissions, and instructions the model cannot actually follow. Return issues by severity with exact replacement wording for each.
```
