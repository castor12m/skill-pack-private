# skill-pack-private

A template repository demonstrating how to host **private or org-scoped Claude Code skills** via [GitHub Packages](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry).

This repo ships three example orchestrator skills (omo, lol, ulw) under the placeholder scope `@anthropic-skills`. Fork it, swap in your org scope, and you have a private skill registry that your team can install with the [SkillPack CLI](https://github.com/castor12m/skill-pack).

---

## Included Skills

| Package | Command | Description |
|---------|---------|-------------|
| `@anthropic-skills/skill-omo` | `/omo` | Oh-My-OpenCode — conductor-mode task orchestrator |
| `@anthropic-skills/skill-lol` | `/lol` | Live Orchestration Loop — DAG-based pipeline orchestrator |
| `@anthropic-skills/skill-ulw` | `/ulw` | UltraWork — multi-LLM orchestrator (Claude + Gemini) |

---

## Prerequisites

- A GitHub account (individual or org) with Packages enabled
- Node.js 18+
- [SkillPack CLI](https://github.com/castor12m/skill-pack) installed:
  ```bash
  npm install -g skillpack
  ```
- A GitHub Personal Access Token with `read:packages` scope (for installing) or `write:packages` scope (for publishing)

---

## Setup Guide

### Step 1 — Fork this repository

Click **Fork** on GitHub. Your fork will be at `https://github.com/<your-org>/skill-pack-private`.

### Step 2 — Replace the scope

The placeholder scope `@anthropic-skills` must be replaced with your own GitHub org or username scope (e.g., `@mycompany`).

Run this in the repo root:

```bash
# macOS/Linux
find packages -name "package.json" -exec \
  sed -i '' 's/@anthropic-skills/@mycompany/g' {} \;
```

Or edit the three `packages/*/package.json` files manually — update the `name` field in each.

Also update `publishConfig.registry` if you are using a self-hosted GitHub Enterprise instance.

### Step 3 — Configure npm for GitHub Packages authentication

Create or edit `~/.npmrc`:

```
@mycompany:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=YOUR_GITHUB_TOKEN
```

Replace `@mycompany` with your actual scope and `YOUR_GITHUB_TOKEN` with a token that has `read:packages` (for install) or `write:packages` (for publish).

> Security note: Never commit your token to the repository. The `.npmrc` file in your home directory is the right place for it.

### Step 4 — Publish the packages

From the repo root:

```bash
npm install
npm publish --workspaces
```

Or use the included GitHub Actions workflow (see below) to publish from CI.

### Step 5 — Install skills with SkillPack

Once the packages are published, anyone with the right GitHub token and `~/.npmrc` configured can install:

```bash
skillpack install @mycompany/skill-omo
skillpack install @mycompany/skill-lol
skillpack install @mycompany/skill-ulw
```

The skills will be installed to `~/.claude/skills/` and immediately available as `/omo`, `/lol`, and `/ulw` in Claude Code.

---

## GitHub Actions — Publishing Workflow

The included workflow at `.github/workflows/publish.yml` publishes to GitHub Packages on manual trigger only. This is intentional — you should review what gets published before triggering.

To use it:

1. Go to **Actions** in your forked repo
2. Select **Publish to GitHub Packages**
3. Click **Run workflow**
4. Choose `all` or a specific package

The workflow uses `GITHUB_TOKEN` automatically — no extra secrets needed for publishing to the same repository's package registry.

> Important: The workflow scope annotation (`@anthropic-skills`) in `publish.yml` must also be updated to your org scope. Edit the `scope` field under `setup-node`.

---

## How to Add a New Skill

1. Create a new directory under `packages/`:
   ```
   packages/skill-myskill/
   ├── package.json   ← name: @mycompany/skill-myskill
   ├── skill.json     ← name, command, entry, files
   ├── SKILL.md       ← the skill prompt loaded by Claude Code
   └── README.md
   ```

2. Follow the `package.json` pattern from any existing package (add `publishConfig`, `repository`, `files`).

3. In `skill.json`, set the command that users will type in Claude Code:
   ```json
   {
     "name": "myskill",
     "command": "/myskill",
     "entry": "SKILL.md",
     "files": ["SKILL.md"]
   }
   ```

4. Publish:
   ```bash
   npm publish --workspace packages/skill-myskill
   ```

---

## Repository Structure

```
skill-pack-private/
├── package.json                    ← npm workspaces root
├── README.md                       ← this file
├── .github/
│   └── workflows/
│       └── publish.yml             ← manual publish workflow
└── packages/
    ├── skill-omo/
    │   ├── package.json
    │   ├── skill.json
    │   ├── SKILL.md
    │   └── README.md
    ├── skill-lol/
    │   ├── package.json
    │   ├── skill.json
    │   ├── SKILL.md
    │   └── README.md
    └── skill-ulw/
        ├── package.json
        ├── skill.json
        ├── SKILL.md
        └── README.md
```

---

## Related

- [skill-pack](https://github.com/castor12m/skill-pack) — The public SkillPack CLI and public skill registry
- [GitHub Packages npm registry docs](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry)
- [Claude Code documentation](https://docs.anthropic.com/claude/docs/claude-code)
