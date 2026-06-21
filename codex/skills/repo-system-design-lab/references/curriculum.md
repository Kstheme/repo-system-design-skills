# Repository System Design Curriculum

## Phase 0: Study Contract

Clarify the goal, time horizon, output format, and change policy. If the user does not specify, default to a read-only first pass.

## Phase 1: Repository Recon

Inspect README, docs, manifests, top-level directories, entrypoints, tests, deployment files, migrations, schemas, model definitions, and config.

Answer:

- What problem does this solve?
- What are the main runtime processes?
- What are the main modules?
- What external systems does it depend on?
- Where does user or system input enter?
- What files should a learner reread first?

## Phase 2: Architecture Model

Create component, deployable, data ownership, and dependency maps.

| Claim | Evidence | Confidence | Open question |
| --- | --- | --- | --- |
|  |  | High/Medium/Low |  |

## Phase 3: Core Flow Tracing

Pick 1-3 flows such as primary request, background job, auth lifecycle, persistence lifecycle, plugin lifecycle, sync/indexing/inference pipeline, or deployment/startup.

Capture trigger, entrypoint, validation, routing, domain operation, storage, side effects, error handling, retries, idempotency, locks, transactions, observability, and result.

## Phase 4: Design Tradeoffs

Analyze module boundaries, consistency, scaling boundaries, state ownership, extension points, and what the design optimizes or sacrifices.

## Phase 5: Optimization Lab

| Rank | Opportunity | Evidence | Expected benefit | Risk | Validation |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

Optimization categories: performance, reliability, scalability, maintainability, operability, and security.

## Phase 6: Active Learning

1. Ask the learner to explain one part of the system.
2. Compare their explanation to source evidence.
3. Correct one misunderstanding at a time.
4. Give a smaller follow-up task.
5. End with a review card.

Review card:

```text
Concept:
Source files:
What happens:
Why it is designed this way:
Failure mode:
Optimization idea:
Question to answer later:
```

## Final Study Note Template

```markdown
# System Design Study: <Project>

## One-Line Framing
## Architecture Overview
## Component Map
## Runtime and Deployment
## Data Model
## Core Flows
## Design Tradeoffs
## Scalability and Reliability
## Optimization Opportunities
## Files to Reread
## Questions I Should Be Able to Answer
## Open Questions
```
