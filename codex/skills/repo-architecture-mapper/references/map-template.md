# Architecture Map Template

## Product Framing

| Question | Answer | Evidence |
| --- | --- | --- |
| What problem does it solve? |  |  |
| Who calls or uses it? |  |  |
| What is the primary runtime shape? |  |  |

## Repository Topology

| Path | Responsibility | Why it matters |
| --- | --- | --- |
|  |  |  |

## Runtime Units

| Unit | Entrypoint | Trigger | Dependencies | Evidence |
| --- | --- | --- | --- | --- |
| API/server |  | HTTP/RPC/etc. |  |  |
| Worker/job |  | queue/cron/event |  |  |
| CLI |  | command |  |  |
| Library |  | import/API |  |  |

## Component Diagram

```mermaid
flowchart LR
  Client["Client"] --> Entry["Entrypoint"]
  Entry --> Domain["Domain Logic"]
  Domain --> Store["Storage"]
  Domain --> External["External Systems"]
```

## Dependency Map

| Dependency | Type | Used by | Purpose | Evidence |
| --- | --- | --- | --- | --- |
|  | DB/cache/queue/API/filesystem/library |  |  |  |

## Data Ownership

| Entity/Data | Owner module | Storage | Lifecycle | Evidence |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## First Files to Read

| File | Why read it |
| --- | --- |
|  |  |

## Open Questions

- 
