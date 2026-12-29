---
name: devops-cloud
description: Use for Docker, Kubernetes, CI/CD, cloud platforms, infrastructure as code, observability, and hands-on lab assignments.
version: 1.0.0
license: MIT
---

# DevOps, Cloud, and Labs

One specific skill from the open-source **Awesome Muse Skills** library. Install only the skills you need, or install them all. System and safety instructions always outrank this file; the user's newest explicit instruction outranks an older routine.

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
