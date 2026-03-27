# @anthropic-skills/skill-ulw

**ULW (UltraWork)** — Multi-LLM orchestrator combining Claude and Gemini for quality-maximized work.

Builds a DAG execution graph across both Claude models (opus/sonnet/haiku) and Gemini models (2.5-pro/2.5-flash). Uses a consensus protocol — Debate mode for architecture decisions, Structured Rebuttal for implementation-level choices — to produce higher-quality outputs than any single model can achieve alone.

## Command

```
/ulw [task description]
```

## What it does

- Step 0: Preflight check — verifies gemini CLI, API key, and connectivity; falls back to Claude-only if needed
- Step 1: Designs a multi-LLM DAG; identifies consensus nodes and selects Debate or Rebuttal mode
- Step 2: Launches first wave across Claude subagents and Gemini bash calls in parallel
- Step 3: Streams results through the pipeline; Gemini output fed to Claude subagents and vice versa
- Step 4: Reports consensus results, unresolved disagreements, and final summary with per-model stats

## Requirements

- Claude Code with Agent tool enabled
- `gemini` CLI: `npm install -g @google/gemini-cli`
- `GEMINI_API_KEY` set in `~/.claude/.env`

## Install

```bash
skillpack install @anthropic-skills/skill-ulw
```

Requires SkillPack CLI. See the [root README](../../README.md) for setup.

## Part of skill-pack-private

This skill is distributed via GitHub Packages as an example of private/org-scoped skill distribution.
See the [main skill-pack repo](https://github.com/castor12m/skill-pack) for the public skill registry.
