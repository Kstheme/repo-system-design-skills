---
name: repo-design-optimizer
description: Analyze and improve a repository's system design safely. Use when the user asks how to optimize architecture, scalability, performance, reliability, maintainability, observability, security, modularity, data flow, deployment, or wants ranked improvement proposals, validation plans, or branch/worktree-based prototypes.
---

# Repo Design Optimizer

## Goal

Teach optimization as system design practice. Diagnose from evidence, rank opportunities, design experiments, and only modify code when the user asks for implementation.

## Optimization Workflow

1. Establish the target quality: latency, throughput, cost, reliability, maintainability, scalability, security, or operability.
2. Gather evidence from code, tests, configs, docs, issues if available, and runtime commands when safe.
3. Identify constraints and non-goals.
4. Rank opportunities by impact, confidence, effort, and risk.
5. Propose alternatives with tradeoffs.
6. Define validation: tests, benchmark, logs, metrics, load test, failure injection, or static check.
7. If implementation is requested, use a branch or worktree for nontrivial changes.

## Worktree and Branch Policy

Before making nontrivial optimization edits:

- Check git status.
- If the worktree has unrelated changes, do not overwrite them.
- Prefer a new branch for small changes.
- Prefer a new worktree for experiments that may touch many files or compare designs.
- Explain the rollback path.

Ask before creating a worktree because it writes outside the current directory.

## Optimization Categories

- Performance: hot paths, N+1, batching, caching, indexes, serialization, startup, memory, concurrency.
- Reliability: idempotency, retries, timeouts, transactions, durability, recovery, dead-lettering.
- Scalability: statelessness, partitioning, queue boundaries, backpressure, fanout, sharding.
- Maintainability: module boundaries, interfaces, dependency direction, configuration, tests.
- Operability: logging, metrics, traces, health checks, feature flags, migrations.
- Security: authorization boundaries, secret handling, validation, dependency exposure.

## Output

Use `references/optimization-template.md` for ranked proposals and experiment plans. When teaching, explain not just what to change but what system design principle the change demonstrates.
