# Coaching Template

## Study Plan

| Session | Goal | Source files | Exercise | Done when |
| --- | --- | --- | --- | --- |
| 1 | Repo orientation |  | Draw component map |  |
| 2 | Core flow |  | Trace call chain |  |
| 3 | Data model |  | Explain ownership |  |
| 4 | Reliability |  | Analyze failure path |  |
| 5 | Optimization |  | Rank improvements |  |

## Quiz

### Warm-Up

1. What does this project do?
2. What starts the system?
3. What are the top three modules?

### Source-Grounded

1. Which file shows the main entrypoint?
2. Which tests reveal expected behavior?
3. Where is configuration loaded?
4. Where is persistence handled?
5. Where does the system call external services?

### System Design

1. What can scale horizontally?
2. What state prevents easy scaling?
3. Which data requires strong consistency?
4. Which operation needs idempotency?
5. What failure mode is most dangerous?

### Optimization

1. What is the likely first bottleneck?
2. What metric would confirm it?
3. What is the smallest safe improvement?
4. What complexity would that improvement add?
5. How would you roll it back?

## Review Card

```text
Topic:
Source evidence:
My explanation:
Correct explanation:
Design principle:
Failure mode:
Optimization idea:
Next question:
```
