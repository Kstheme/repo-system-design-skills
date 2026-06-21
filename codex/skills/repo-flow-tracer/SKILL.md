---
name: repo-flow-tracer
description: Trace a concrete behavior through a repository from entrypoint to result. Use when the user asks how a feature, request, command, background job, event, data lifecycle, plugin hook, startup path, authentication path, or failure path works across files and modules.
---

# Repo Flow Tracer

## Goal

Turn one behavior into a clear, source-backed execution story. The learner should understand what calls what, what data changes, what can fail, and why the flow is designed that way.

## Flow Selection

If the user does not name a flow, choose one that teaches the most architecture: main request, CLI command, background job, startup, auth lifecycle, data ingestion, plugin lifecycle, or error recovery.

## Trace Procedure

1. Identify the trigger and entrypoint.
2. Follow routing/dispatch to the first domain operation.
3. Trace validation, parsing, authorization, and context construction.
4. Trace domain logic, side effects, storage, external calls, and emitted events.
5. Inspect tests for expected behavior and edge cases.
6. Identify error handling, retries, idempotency, locks, transactions, timeouts, cancellation, and observability.
7. Produce a sequence diagram and a call chain table.

## Evidence Standards

- Cite source files and line numbers for each step.
- Prefer concrete symbols: function, class, method, route, command, table, topic, queue, config key.
- Mark missing evidence as an open question.

## Output

Use `references/flow-template.md` for complete flow traces. Keep the first answer compact if the repo is large: start with the first 8-15 steps and ask whether to continue deeper.
