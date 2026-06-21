# Flow Trace Template

## Flow Name

## Why This Flow Matters

## Trigger

| Trigger | Evidence |
| --- | --- |
|  |  |

## Call Chain

| Step | Code location | What happens | Data in/out | Failure behavior |
| --- | --- | --- | --- | --- |
| 1 |  |  |  |  |

## Sequence Diagram

```mermaid
sequenceDiagram
  participant Actor
  participant Entry
  participant Domain
  participant Store
  Actor->>Entry: trigger
  Entry->>Domain: dispatch
  Domain->>Store: read/write
  Store-->>Domain: result
  Domain-->>Entry: domain result
  Entry-->>Actor: response/result
```

## Data Lifecycle

| Data | Created | Read | Updated | Deleted/Expired | Owner |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

## Reliability Notes

- Validation:
- Authorization:
- Transactions:
- Idempotency:
- Retries:
- Timeouts:
- Backpressure:
- Observability:

## Design Explanation

Explain why the flow is structured this way and what tradeoffs it makes.

## Questions for the Learner

- Why does the flow enter through this layer?
- Which step owns business rules?
- What happens if storage fails?
- Which step would become slow first at higher scale?
- What test best captures the intended behavior?
