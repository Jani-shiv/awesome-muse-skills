---
name: devops-cloud
description: Use for Docker, Kubernetes, CI/CD, cloud platforms, infrastructure as code, observability, and hands-on lab assignments.
version: 2.0.0
license: MIT
---

# DevOps, Cloud, and Labs

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

## When to use

Use this skill for Docker, Kubernetes, CI/CD, cloud platforms, infrastructure as code, observability, and hands-on lab assignments. It also applies when comparing platforms on cost, region, and operational effort.

## Inputs to collect

- Goal or lab brief verbatim, including exact deliverables, screenshots, or grader expectations
- Environment: cloud or cluster, versions, quotas, region, and what already exists
- Current files (Dockerfile, manifests, pipeline config) and exact error output, if fixing something
- Placeholders you must replace yourself, such as registry usernames or account IDs
- Budget, scale, and managed-versus-self-hosted preferences for platform choices
- Rollback expectations and maintenance windows for production changes

## Workflow

1. Give commands in order with exact files (Dockerfile, YAML, manifests), placeholders clearly marked for the user to replace, and expected output at each step.
2. For labs: a screenshot/verification checklist the user can run on their own machine and account, in the order the grader expects.
3. Production changes: backup and rollback plan first, one change at a time, verify health after, never destructive commands on a guess.
4. Least-privilege credentials, secrets in a vault/secret manager, never in images, manifests, or chat.
5. Pin versions, state resource requests/limits, and check cluster/cloud quotas before scaling anything.
6. Observability before optimisation: logs, metrics, traces, and alerts that prove the system is healthy.
7. Compare platforms on the user's real constraints: cost at their scale, region, managed vs self-hosted effort, exit cost.

## Quality gate — before delivering

- [ ] Commands copy-paste ready in order
- [ ] Placeholders marked
- [ ] Rollback/health check included
- [ ] Costs and quotas checked

## Pitfalls

- Unpinned 'latest' everywhere
- Secrets baked into images
- Scaling before checking quotas

## Deliverable

Runnable files, ordered commands, expected output, and verification checklist.

## Example prompts

```
Complete this lab brief: [paste brief]. Give me the exact files (Dockerfile, YAML, manifests), commands in order with placeholders marked, expected output at each step, and a screenshot checklist in grader order.
```

```
My Kubernetes deployment [name] is failing with [exact error/status]. Diagnose from these manifests and events: [paste]. Give the smallest fix, how to verify health, and how to roll back.
```

```
Set up CI/CD for [project] on [platform]: build, test, image push, and deploy stages with pinned versions, secrets in a secret manager, and a rollback step. Explain each stage briefly.
```

## Output format

- Runnable files (Dockerfile, manifests, pipeline config) with versions pinned
- Commands in order, placeholders clearly marked, with expected output per step
- A verification or screenshot checklist matched to the brief or health checks
- Backup and rollback plan for production changes, one change at a time
- Cost, quota, and resource notes (requests/limits) checked before scaling

## Related skills

- [`coding`](../coding/SKILL.md) — build and fix the application being deployed.
- [`troubleshooting`](../troubleshooting/SKILL.md) — isolate cluster, network, and pipeline faults systematically.
- [`workflow-automation`](../workflow-automation/SKILL.md) — automate recurring operational and release tasks.
