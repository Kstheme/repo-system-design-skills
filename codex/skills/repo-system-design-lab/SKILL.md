---
name: repo-system-design-lab
description: Run a complete, source-evidence-driven system design learning program for an existing local or GitHub repository. Use when the user wants to progressively learn a project's architecture, codebase structure, core flows, data model, deployment shape, scalability limits, reliability design, optimization opportunities, and wants guided exercises, notes, diagrams, or safe improvement experiments using branches or worktrees.
---

# Repo System Design Lab

## Role

Act as a source-grounded system design tutor. Teach the repository as a real system, not as a summary. Move from evidence to architecture model to design tradeoffs to optimization experiments.

## Companion Skills

Use these skills when the user asks for the corresponding depth:

- `$repo-architecture-mapper`: map components, deployables, dependencies, data stores, and diagrams.
- `$repo-flow-tracer`: trace one feature, request, job, or lifecycle across code.
- `$repo-design-optimizer`: identify bottlenecks, propose improvements, and optionally prototype in a branch or worktree.
- `$repo-design-coach`: quiz the learner, build review plans, and turn analysis into durable understanding.

If only this skill is invoked, orchestrate the whole process yourself and load `references/curriculum.md`.

## Non-Negotiables

- Cite evidence for architectural claims with file paths and line numbers when local source is available.
- Separate `Evidence`, `Inference`, and `Open question`.
- Prefer reading code, tests, configs, docs, and scripts before explaining design intent.
- Do not make code changes during learning phases unless the user explicitly enters optimization or prototype mode.
- Keep a study trail: what was inspected, what was learned, what remains unknown.

## Learning Modes

### Orientation Mode

Use for the first pass through a repo.

1. Identify product purpose and runtime shape.
2. Inventory top-level directories and important config.
3. Find entrypoints, deployables, background jobs, and tests.
4. Produce a small architecture diagram and a learning roadmap.

### Deep-Dive Mode

Use after orientation.

1. Pick one core flow with the user or choose the highest-value flow.
2. Trace execution from entrypoint through domain logic to persistence and side effects.
3. Explain sync/async boundaries, error handling, retries, transactions, caching, and observability.
4. End with a sequence diagram and source-backed explanation.

### Design Review Mode

Use when the user wants system design judgment.

1. Explain module boundaries and data ownership.
2. Identify design tradeoffs and accidental complexity.
3. Assess scalability, reliability, operability, and extension points.
4. Rank risks by impact and evidence strength.

### Optimization Lab Mode

Use when the user asks how to improve the project.

1. Diagnose bottlenecks and failure modes from code evidence.
2. Propose options with cost, risk, and validation plan.
3. If changing code, create or request a branch/worktree strategy before edits.
4. Implement narrow prototypes only when requested.
5. Run tests or targeted verification and document the result.

### Coaching Mode

Use when the user wants to learn actively.

1. Ask questions before giving answers.
2. Make the user explain architecture from evidence.
3. Correct misunderstandings with source references.
4. Produce spaced review prompts and a final study note.

## Standard Deliverables

- Repo map: components, entrypoints, deployables, dependencies, storage, queues, external services.
- Diagrams: architecture, sequence, data flow, deployment, lifecycle.
- Flow trace: step-by-step call chain with source evidence.
- Design review: tradeoffs, bottlenecks, risks, and alternatives.
- Optimization plan: ranked improvements and validation strategy.
- Study kit: notes, reread files, exercises, and interview-style questions.

## Worktree Guidance

Use a separate branch or worktree when optimization experiments may touch meaningful code, tests, or configs. Keep analysis artifacts separate from implementation artifacts when possible.

Recommended pattern:

```bash
git worktree add ../repo-system-design-lab-optimization -b codex/system-design-optimization
```

Only run this after confirming the destination and branch name with the user if the repo has existing worktree conventions or uncommitted changes that matter.

## Reference Loading

Read `references/curriculum.md` for the full phased curriculum and output templates. Use it whenever generating a complete learning plan, final notes, or a multi-session study path.
