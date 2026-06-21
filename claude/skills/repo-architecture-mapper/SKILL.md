---
name: repo-architecture-mapper
description: Map a repository's architecture from source evidence. Use when the user wants component diagrams, module boundaries, deployable/process maps, dependency inventories, data store and queue identification, API surface maps, or a first-pass system design overview of a local or GitHub project.
---

# Repo Architecture Mapper

## Goal

Produce a source-backed architecture map that lets a learner see what the system is, how it runs, what it depends on, and where to start reading.

## Procedure

1. Inspect repository orientation files: README, docs, manifests, configs, CI, deployment files, tests.
2. Detect runtime shape: web app, API, CLI, library, worker, scheduler, framework, extension/plugin, agent, data pipeline, desktop/mobile app.
3. Identify entrypoints and deployables.
4. Identify major modules and ownership boundaries.
5. Identify storage, queues, caches, external services, auth, file system use, and network APIs.
6. Produce diagrams and a learning map.

## Evidence Rules

- Cite files and line numbers for every important claim.
- If line numbers are not practical, cite exact files and the symbol/config name.
- Mark uncertain architectural intent as inference.

## Recommended Search Patterns

```bash
rg --files
rg "main|server|listen|router|route|controller|handler|worker|queue|cron|schedule|migration|schema|model|repository|service|config|docker|compose|k8s|terraform|helm|health|metrics|trace|logger" .
```

## Language Hints

- JavaScript/TypeScript: `package.json`, framework config, `src`, `app`, `pages`, `routes`, API handlers, workers, tests.
- Python: `pyproject.toml`, `requirements*.txt`, `src`, app factories, routers, tasks, models, migrations, tests.
- Go: `go.mod`, `cmd`, `internal`, `pkg`, server setup, interfaces, storage implementations.
- Java/Kotlin: `pom.xml`, `build.gradle`, Spring config, controllers, services, repositories, entities.
- Rust: `Cargo.toml`, `src/main.rs`, `src/lib.rs`, crates, features, async runtime, storage layers.

## Outputs

Use `references/map-template.md` when producing a full architecture map.

Minimum output: product framing, runtime units, component map, entrypoints, dependency map, first files to read, and open questions.
