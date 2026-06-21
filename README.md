# Repo System Design Skills

Reusable skills for learning the system design of real codebases with Codex or Claude Code.

This project packages a five-skill workflow that turns a GitHub repository into a source-grounded system design course: architecture mapping, flow tracing, optimization planning, and active coaching.

Chinese documentation: [README_zh.md](./README_zh.md)

## What Is Included

```text
repo-system-design-skills/
  codex/
    skills/                 # Codex format, includes agents/openai.yaml
      repo-system-design-lab/
      repo-architecture-mapper/
      repo-flow-tracer/
      repo-design-optimizer/
      repo-design-coach/
  claude/
    skills/                 # Claude Code format, SKILL.md + references
      repo-system-design-lab/
      repo-architecture-mapper/
      repo-flow-tracer/
      repo-design-optimizer/
      repo-design-coach/
```

## Skill Set

| Skill | Purpose |
| --- | --- |
| `repo-system-design-lab` | Orchestrates the full learning curriculum from repo orientation to optimization lab. |
| `repo-architecture-mapper` | Builds source-backed architecture maps, component diagrams, dependency maps, and data ownership views. |
| `repo-flow-tracer` | Traces a concrete feature, request, job, startup path, or lifecycle across files. |
| `repo-design-optimizer` | Finds architecture improvement opportunities and plans safe branch/worktree experiments. |
| `repo-design-coach` | Quizzes the learner, corrects explanations with source evidence, and creates review cards. |

## Install For Codex

### Project-local install

Copy the Codex skills into the target repository:

```bash
mkdir -p /path/to/target-repo/.codex
cp -R codex/skills /path/to/target-repo/.codex/
```

Example:

```bash
git clone https://github.com/Kstheme/Study-Planner.git
cd repo-system-design-skills
mkdir -p ../Study-Planner/.codex
cp -R codex/skills ../Study-Planner/.codex/
```

### Global install

Copy the individual skill folders into your global Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R codex/skills/* ~/.codex/skills/
```

Then use prompts such as:

```text
Use $repo-system-design-lab to learn this repository system design step by step.
Start read-only. First build the repo map, then choose the most important flow to trace.
All claims must cite source files.
```

## Install For Claude Code

### Project-local install

Copy the Claude Code skills into the target repository:

```bash
mkdir -p /path/to/target-repo/.claude
cp -R claude/skills /path/to/target-repo/.claude/
```

Example:

```bash
git clone https://github.com/Kstheme/Study-Planner.git
cd repo-system-design-skills
mkdir -p ../Study-Planner/.claude
cp -R claude/skills ../Study-Planner/.claude/
```

Then open Claude Code in the target repo and invoke:

```text
Use $repo-system-design-lab to help me learn this repository system design step by step.
Start read-only and build the architecture map first.
```

## Recommended Workflow

Use the skills in rounds. Each round should have a narrow learning goal.

1. **Orientation** with `repo-system-design-lab`
   - Learn what the project does.
   - Verify docs against source.
   - Identify runtime units, entrypoints, external dependencies, and core flows.

2. **Architecture mapping** with `repo-architecture-mapper`
   - Draw layered architecture, runtime, dependency, and data ownership diagrams.
   - Explain why each module belongs where it does.

3. **Flow tracing** with `repo-flow-tracer`
   - Trace one core flow from UI/API/CLI entrypoint to domain logic, storage, external services, and result.

4. **Optimization review** with `repo-design-optimizer`
   - Rank bottlenecks and design risks.
   - Create validation plans before code changes.
   - Use a branch or worktree for experiments.

5. **Active learning** with `repo-design-coach`
   - Answer questions one at a time.
   - Get source-backed corrections.
   - Build review cards and interview-style explanations.

## Tutorial: Learning Kstheme/Study-Planner

Target project: [Kstheme/Study-Planner](https://github.com/Kstheme/Study-Planner)

`Study-Planner` is a useful case study because it combines Streamlit UI, application use cases, domain models, agent workflow orchestration, RAG, persistence, and real/fake infrastructure adapters.

### Round 1: Repository Orientation

```text
Use $repo-system-design-lab to learn Kstheme/Study-Planner system design step by step.
This round is read-only.
Verify README/docs/system-design.md against source code and output:
1. One-line product framing
2. Main modules and responsibilities
3. Runtime entrypoints
4. External dependencies
5. Five core flows worth tracing
All claims must cite source files.
```

Expected focus:

- `study_planner/interfaces/streamlit/app.py`
- `study_planner/application/`
- `study_planner/domain/models.py`
- `study_planner/agents/planner_workflow.py`
- `study_planner/infrastructure/`

### Round 2: Architecture Maps

```text
Use $repo-architecture-mapper to analyze Kstheme/Study-Planner.
Produce:
1. Layered architecture diagram
2. Runtime/deployment diagram
3. Data ownership map
4. Fake vs real mode switch map
Explain each module boundary with source evidence.
```

Study the separation between:

- `interfaces/streamlit`: rendering and user interaction.
- `application`: use-case orchestration.
- `domain`: dependency-light data model.
- `agents`: workflow and planning nodes.
- `infrastructure`: LLM, RAG, database, and settings adapters.

### Round 3: Study Plan Generation Flow

```text
Use $repo-flow-tracer to trace "configure study goal -> generate study plan -> save plan".
Start from Streamlit, then follow GenerateStudyPlanUseCase, PlannerWorkflow, domain models, validation, and persistence.
Output a call chain table, sequence diagram, reliability notes, and source-backed design tradeoffs.
```

### Round 4: Agent Workflow

```text
Use $repo-flow-tracer to deeply analyze PlannerWorkflow.
Explain profile, knowledge, resource, planner, critic, output, repair loop, fake/real LLM switching, errors, and debug trace.
End by asking me five questions to check understanding.
```

### Round 5: RAG Flow

```text
Use $repo-flow-tracer to trace "material upload -> parse -> chunk -> embed/index -> retrieve -> answer -> cite".
Explain local services vs real services and the roles of Milvus/PostgreSQL/LLM.
```

### Round 6: Persistence And State

```text
Use $repo-flow-tracer to analyze Study-Planner state and persistence.
Focus on Streamlit session_state, StorageService, InMemory repositories, and Postgres repositories.
Answer: what is the source of truth, where can state diverge, and how should the design be improved?
```

### Round 7: Review And Replan

```text
Use $repo-flow-tracer to trace "task progress -> review report -> replan decision -> adjusted plan -> save".
Explain how completed tasks are preserved, how adjusted plans are validated, and which failure scenarios matter.
```

### Round 8: System Design Review

```text
Use $repo-design-optimizer to review Study-Planner architecture.
Do not edit code yet.
Rank issues across performance, reliability, scalability, maintainability, observability, and security.
For each issue, include evidence, impact, priority, fix options, and validation.
```

### Round 9: Safe Optimization Experiment

```text
Use $repo-design-optimizer to design a safe experiment for the top-ranked improvement.
Inspect git status first.
Recommend branch or worktree strategy, files likely touched, smallest useful change, tests, benchmark/verification, and rollback.
Do not implement until I confirm.
```

### Round 10: Coaching

```text
Use $repo-design-coach to quiz me on Study-Planner system design.
Ask one question at a time.
After I answer, correct me using source evidence.
Start at Level 1 and gradually move to Level 5.
```

## Good Prompt Pattern

For most repositories, this is a strong opening prompt:

```text
Use $repo-system-design-lab to study this repository as a system design case study.
Start read-only.
First produce a source-backed architecture map, then propose three high-value flows to trace.
Separate Evidence, Inference, and Open questions.
Do not optimize or edit code until I explicitly ask.
```

## Notes

- These skills are intentionally source-evidence driven. They should cite files and line numbers whenever possible.
- Start with read-only analysis before optimization.
- Use `repo-design-optimizer` with a branch or worktree when experimenting with real changes.
- The Claude Code version omits Codex-specific `agents/openai.yaml` metadata.
