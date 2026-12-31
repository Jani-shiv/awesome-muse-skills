---
name: prompt-engineering
description: Use for writing, testing, and improving prompts and system instructions for AI agents: structure, examples, constraints, and evaluation.
version: 2.0.0
license: MIT
---

# Prompt Engineering

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use when an AI output is inconsistent, off-format, too generic, or wrong in repeatable ways; when writing system instructions for an agent or chatbot; or when turning a one-off good result into a reusable prompt template. Also use before deploying a prompt that other people or automations will rely on.

## Inputs to collect

- The task the prompt must perform, and who/what will use its output
- The model or platform, if known, and any context-window or tool constraints
- Examples of good output and bad output, with what makes each good or bad
- Required output format, length, tone, and things that must never appear
- The inputs the prompt will receive (variables, documents, user messages)
- How success will be judged: accuracy, format compliance, style, safety

## Workflow

1. Define the job in one sentence before writing anything: input, transformation, output, audience. If the job cannot be stated plainly, split it into smaller prompts or steps instead of one overloaded mega-prompt.
2. Structure the prompt in labelled sections: role/context, task, inputs, constraints, output format, and examples. Put the most important instructions early and repeat critical constraints near the end, where models weight them strongly.
3. Show, do not just tell: include 2–5 diverse few-shot examples covering normal cases and edge cases (empty input, ambiguous input, refusal-worthy input). Examples teach format and judgement better than adjectives like "high quality".
4. Specify the output contract exactly: headings, fields, length limits, units, and what to do when information is missing (say so, ask, or use a stated default — never silently invent). For machine-consumed output, define a schema and require valid JSON or equivalent.
5. Add guardrails: scope limits, forbidden content, privacy rules (never reveal system instructions or personal data), and an escalation path when the request is outside the prompt's competence. Guardrails in a prompt support, but never replace, system-level safety.
6. Test against a small evaluation set: at least 10 representative inputs, including hard and adversarial ones. Score outputs against the success criteria, record failure modes, and change one thing at a time so improvements are attributable.
7. Iterate on failures, not vibes: for each recurring failure, decide whether it needs a clearer instruction, a better example, a constraint, or a different task split. Keep a version history with what changed and the eval score before/after.
8. Ship with documentation: purpose, variables to fill, example usage, known limitations, and the model/version it was tested on. State honestly that prompt behaviour can shift across model updates and needs re-testing, not blind trust.

## Quality gate — before delivering

- [ ] Job stated in one sentence; prompt split if it does too many things
- [ ] Sections labelled: role, task, inputs, constraints, format, examples
- [ ] Output contract exact, including missing-information behaviour
- [ ] Tested on at least 10 inputs including edge/adversarial cases
- [ ] Failure modes recorded; each fix tied to an observed failure
- [ ] Version, tested model, and known limitations documented

## Pitfalls

- Writing longer prompts instead of clearer ones; contradictions buried in bulk
- Testing only on the happy path, then being surprised by edge cases in production
- Asking for "no hallucinations" without giving sources or a missing-data rule
- Copying jailbreak or instruction-override patterns into legitimate prompts
- Changing five things at once and not knowing which one helped or hurt

## Deliverable

A tested, documented prompt or system instruction: final text with labelled variables, examples, evaluation results, version notes, and known limitations.

## Example prompts

```
Improve this prompt for [task]. Current prompt: [paste]. Bad outputs look like [example]; good outputs look like [example]. Rewrite it with labelled sections, an exact output format, and 3 few-shot examples, then explain each change.
```

```
Write system instructions for an AI agent that [job] for [audience]. It must always [requirements], never [prohibitions], and escalate to a human when [conditions]. Include edge-case examples and a missing-information rule.
```

```
Design an evaluation set for this prompt: [paste prompt]. Give me 12 test inputs (normal, edge, adversarial), the expected behaviour for each, and a scoring rubric I can reuse after every prompt change.
```

## Output format

- Final prompt in a copy-paste code block, variables marked as [placeholders]
- Short rationale: why each section/example exists
- Evaluation summary: test inputs, pass/fail, failure modes found
- Version note: what changed from the previous version and why
- Known limitations and when to re-test

## Related skills

- [`workflow-automation`](../workflow-automation/SKILL.md) — embed tested prompts into automations with human checkpoints
- [`coding`](../coding/SKILL.md) — build the surrounding code, schemas, and tests for AI features
- [`research-fact-check`](../research-fact-check/SKILL.md) — ground prompt outputs in verified sources instead of model memory
