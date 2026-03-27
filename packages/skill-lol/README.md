# @anthropic-skills/skill-lol

**LOL (Live Orchestration Loop)** — Pipeline-based real-time DAG orchestrator for Claude Code.

Models work as a directed acyclic graph (DAG). Nodes fire the moment their dependencies are satisfied — no waiting for full phases to complete. Results stream through the pipeline in producer-consumer pairs.

## Command

```
/lol [task description]
```

## What it does

- Step 1: Designs an execution graph (DAG) from the task; visualizes it as ASCII
- Step 2: Launches the first wave — all dependency-free nodes in parallel
- Step 3: As each node completes, immediately hands off to dependent nodes (Eager Execution)
- Step 4: Reports partial results as leaf nodes complete; final summary at the end

## Install

```bash
skillpack install @anthropic-skills/skill-lol
```

Requires SkillPack CLI. See the [root README](../../README.md) for setup.

## Part of skill-pack-private

This skill is distributed via GitHub Packages as an example of private/org-scoped skill distribution.
See the [main skill-pack repo](https://github.com/castor12m/skill-pack) for the public skill registry.
