# DevOps, Cloud, and Labs — Prompts

Copy-paste prompts for the [`devops-cloud`](../skills/devops-cloud/SKILL.md) skill. Replace the [placeholders] with your own details before sending.

## Start

```
I need to containerise [application] and run it on [platform]. Give me a pinned Dockerfile, a minimal manifest set with resource limits, and the commands to build, run, and verify it.
```

## Improve

```
Review these Kubernetes manifests for production readiness: [paste YAML]. Check probes, resources, image tags, secrets handling, and disruption safety; rank fixes by risk.
```

## Fix

```
Pods for [deployment] are stuck in [status] with these events: [paste events]. Find the root cause, give the smallest correct fix, and show how to confirm the rollout is healthy.
```

## Grow

```
Plan observability for [system]: which logs, metrics, traces, and alerts prove health, what thresholds to alert on, and what to add first if I can only do three things.
```

## Review

```
Compare [platform A] and [platform B] for running [workload] at [scale] in [region]: monthly cost, operational effort, quotas, and exit cost. Recommend one and say why.
```
