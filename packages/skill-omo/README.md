# @anthropic-skills/skill-omo

**OMO (Oh-My-OpenCode)** — Conductor-mode task orchestrator for Claude Code.

Analyzes complex requests, decomposes them into subtasks, assigns the right model (opus/sonnet/haiku) to each, and executes in parallel or sequentially based on dependencies.

## Command

```
/omo [task description]
```

## What it does

- Phase 1: Decomposes the task into independent subtasks and maps dependencies
- Phase 2: Assigns the optimal model and subagent type to each subtask
- Phase 3: Runs independent subtasks in parallel; sequential where dependencies require it
- Phase 4: Integrates results and reports to the user

## Install

```bash
skillpack install @anthropic-skills/skill-omo
```

Requires SkillPack CLI. See the [root README](../../README.md) for setup.

## Part of skill-pack-private

This skill is distributed via GitHub Packages as an example of private/org-scoped skill distribution.
See the [main skill-pack repo](https://github.com/castor12m/skill-pack) for the public skill registry.
