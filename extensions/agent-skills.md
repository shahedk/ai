# Agent Skills Quick-Start Guide

A curated starter guide to reusable [Agent Skills](https://agentskills.io), installation commands, and multi-agent setup patterns.

## What Is an Agent Skill?

An **Agent Skill** is a folder containing a `SKILL.md` file (plus optional helper scripts or reference docs) that teaches an AI coding agent a repeatable workflow, rule set, or tool integration. Most modern agents use **progressive disclosure**: they read only a skill's short name and description up front and load the full instructions only when a task matches—keeping your context window lean.

---

## 5-Minute Quick Start

### 1. Pick a Lean Starter Stack (Avoid Skill Bloat)
Do **not** install everything in the catalog at once. Stacking overlapping workflow packs bloats your context and introduces conflicting instructions. Start with:

* **1 Core Workflow Pack:** `Superpowers` *or* `Addy Osmani's Agent Skills`
* **2–3 Modular Utilities:** Cherry-picked from `Matt Pocock's Skills` (e.g., TDD, spec grilling, code review)
* **1 Scope Guardrail (Optional):** `Ponytail`
* **1 UI Skill (Frontend only):** `UI UX Pro Max`, `Unslop`, *or* `Impeccable`

### 2. Install Your First Skills

The fastest cross-agent way to install standard `SKILL.md` skills is the `skills` CLI (requires Node.js). Grab `<owner/repo>` from any GitHub link in the catalog below—running `npx skills add <owner/repo>` without `--skill` opens an interactive checklist so you don't need to memorize skill names up front:

```bash
# Preview available skill names in a repo without installing
npx skills add mattpocock/skills --list

# Interactive install into your current project (.agents/skills/)
npx skills add obra/superpowers

# Install globally across all projects
npx skills add mattpocock/skills -g

# Cherry-pick a specific skill by name (from --list or the repo's SKILL.md)
npx skills add mattpocock/skills --skill <skill-name>

# Useful management commands
npx skills list
npx skills update
npx skills remove <skill-name>
```

> **Note:** Not every tool in the catalog below is a plain `SKILL.md` pack. Plugins, full harnesses, and CLI/MCP tools have their own install commands—each row below includes a starting command, and you can check the linked GitHub README for agent-specific options.

### 3. Verify It Loaded
Start a fresh session in your coding agent and ask:
> *"What skills do you currently have available?"*

If your newly installed skill appears in the list, you're ready to go.

> **Security Tip:** Skills run with the same permissions as your coding agent. Briefly skim third-party `SKILL.md` files and any bundled scripts before installing them.

---

## Curated Skills Catalog

### Core Engineering Workflows
*Pick **one** of these as your primary workflow—don't stack them.*

| Skill | Type | Details |
| :--- | :--- | :--- |
| [**Superpowers**](https://github.com/obra/superpowers) | Cross-agent skills | Enforces a strict plan → test → code workflow, breaking projects into planned, tested features before writing code.<br><br>**Best for:** Everyday feature development where you want structured execution instead of ad-hoc coding.<br><br>**Install:** `npx skills add obra/superpowers` *(or in Claude Code: `/plugin marketplace add obra/superpowers-marketplace` then `/plugin install superpowers@superpowers-marketplace`)* |
| [**Addy Osmani's Agent Skills**](https://github.com/addyosmani/agent-skills) | Cross-agent skills | End-to-end engineering workflow covering spec, plan, build, test, review, and ship.<br><br>**Best for:** Full-lifecycle feature delivery when you want a complete, opinionated shipping pipeline.<br><br>**Install:** `npx skills add addyosmani/agent-skills` *(use `--list` to preview individual skill names)* |
| [**ECC (Everything Claude Code)**](https://github.com/affaan-m/ECC) | Full harness (skills, hooks, agents, commands) | All-in-one bundle combining planning, testing, subagents, hooks, and code review.<br><br>**Best for:** Setting up a comprehensive, batteries-included environment from a single repo.<br><br>**Install:** `npx ecc-universal@latest setup` *(or in Claude Code: `/plugin marketplace add https://github.com/affaan-m/ECC` then `/plugin install ecc@ecc`)* |
| [**gstack**](https://github.com/garrytan/gstack) | Workflow pack (Claude Code–oriented) | Assigns the agent distinct company roles (CEO, engineer, designer, QA) to review and build work.<br><br>**Best for:** Solo greenfield prototypes or MVPs where you want multi-perspective feedback.<br><br>**Install:** Clone `https://github.com/garrytan/gstack` and follow its setup README (requires Git + Bun). |

### Modular & Guardrail Utilities
*Lightweight, single-purpose skills that pair well with any core workflow.*

| Skill | Type | Details |
| :--- | :--- | :--- |
| [**Matt Pocock's Skills**](https://github.com/mattpocock/skills) | Cross-agent skills | Collection of small, modular skills for spec grilling, TDD, debugging, and code review.<br><br>**Best for:** Cherry-picking lightweight, single-purpose helpers without overhauling your whole setup.<br><br>**Install:** `npx skills add mattpocock/skills` *(interactive picker, or run with `--list` first to grab a specific `--skill <name>`)* |
| [**Ponytail**](https://github.com/DietrichGebert/ponytail) | Cross-agent skill | Constrains the agent to write only the exact code required for the task, with no extra refactoring.<br><br>**Best for:** Keeping pull requests small, focused, and easy to review in existing codebases.<br><br>**Install:** `npx skills add DietrichGebert/ponytail` *(or in Claude Code: `/plugin marketplace add DietrichGebert/ponytail` then `/plugin install ponytail@ponytail`)* |
| [**Caveman**](https://github.com/JuliusBrussee/caveman) | Cross-agent skill | Strips away conversational filler to reduce token usage and speed up responses.<br><br>**Best for:** Routine, well-defined coding tasks where you want faster output and lower token burn.<br><br>**Install:** `npx -y github:JuliusBrussee/caveman` *(auto-detects your installed agents)* |

### Codebase Context, Memory & Analysis
*Tools that extend how the agent indexes, remembers, or analyzes software.*

| Skill | Type | Details |
| :--- | :--- | :--- |
| [**Graphify**](https://github.com/Graphify-Labs/graphify) | Local CLI + skill | Converts a codebase into a local dependency/context graph (`tree-sitter`) so the AI can query structure without reading every file.<br><br>**Best for:** Onboarding a fresh AI session onto a large or unfamiliar repository quickly.<br><br>**Install:** `uv tool install graphifyy` (or `pipx install graphifyy`), then run `graphify install` to register the skill. |
| [**claude-mem**](https://github.com/thedotmack/claude-mem) | Claude Code plugin / hooks | Adds persistent memory across sessions so the agent retains past context and decisions.<br><br>**Best for:** Long-running projects where you don't want to repeatedly re-explain architecture or history.<br><br>**Install:** `npx claude-mem install` *(or in Claude Code: `/plugin marketplace add thedotmack/claude-mem` then `/plugin install claude-mem`)* |
| [**REA (Reverse Engineer Anything)**](https://github.com/morluto/rea) | MCP server + CLI + skills | Connects agents to local decompilers/analyzers to study how software products are structured and built. *(Use only on software you own or have permission to study.)*<br><br>**Best for:** Studying large project architectures or understanding how specific features work locally.<br><br>**Install:** `npx rea-agents setup` |

### Frontend & UI Design
*Pick **one** if you are building web interfaces.*

| Skill | Type | Details |
| :--- | :--- | :--- |
| [**Unslop**](https://github.com/heydamir/unslop) | Cross-agent skill | Strips out generic "AI slop" patterns from web and UI code. *(Note: [theclaymethod/unslop](https://github.com/theclaymethod/unslop) is a separate writing-focused skill.)*<br><br>**Best for:** Building dashboards and web apps that look custom-designed rather than AI-generated.<br><br>**Install:** `npx skills add heydamir/unslop` |
| [**Impeccable**](https://github.com/pbakaus/impeccable) | Cross-agent skills | Web design vocabulary and audit skills focused on clean, natural-looking frontend aesthetics.<br><br>**Best for:** Crafting polished landing pages and marketing sites.<br><br>**Install:** `npx impeccable install` *(then run `/impeccable init` inside your agent)* |
| [**UI UX Pro Max**](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Cross-agent skill | Generates a cohesive design system instead of one-off generic layouts.<br><br>**Best for:** Establishing consistent UI/UX standards across a multi-page frontend app.<br><br>**Install:** `npm install -g uipro-cli && uipro init --ai claude --global` *(or install via Claude Code marketplace: `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill`)* |

### Documents & Office Files

| Skill | Type | Details |
| :--- | :--- | :--- |
| [**Anthropic's Official Skills**](https://github.com/anthropics/skills) | Cross-agent skills | Dedicated utilities for creating and editing PDF, Word, PowerPoint, and Excel files.<br><br>**Best for:** Automating reports, decks, spreadsheets, or document generation alongside your code.<br><br>**Install:** `npx skills add anthropics/skills` *(use `--list` to pick individual document skills, or in Claude Code: `/plugin marketplace add anthropics/skills` then `/plugin install document-skills@anthropic-agent-skills`)* |

---

## Multi-Agent Setup & Best Practices

### 1. Use `.agents/skills` as Your Single Source of Truth
If you switch between multiple coding agents (e.g., **Claude Code**, **Google Antigravity**, **Gemini CLI**, **Codex**, **OpenCode**), avoid duplicating skills inside agent-specific folders.

Store skills in a central `.agents/skills/` directory following the [Agent Skills](https://agentskills.io) convention:

* **Global (user-wide):** `~/.agents/skills/<skill-name>/SKILL.md`
* **Project-local (repo-specific, shareable in Git):** `<repo>/.agents/skills/<skill-name>/SKILL.md`

Many modern agents (including Google Antigravity, Gemini CLI, and Codex) already discover project-local `<repo>/.agents/skills/` automatically without symlinks.

### 2. Symlinking Global Skills Across Agents (macOS / Linux)
If you manage skills manually instead of via `npx skills add`, create `~/.agents/skills` once and symlink each agent's global skills folder to it.

> **Important:** Before running `ln -sfn`, check if the target `skills/` folder already exists as a real directory. On macOS/Linux, `ln -sfn` will **not** replace an existing non-symlink directory—it will nest a `skills/skills` symlink inside it. Move any existing skills into `~/.agents/skills/` and delete the empty old folder first.

```bash
mkdir -p ~/.agents/skills

# Claude Code
mkdir -p ~/.claude
ln -sfn ~/.agents/skills ~/.claude/skills

# Gemini CLI
mkdir -p ~/.gemini
ln -sfn ~/.agents/skills ~/.gemini/skills

# Google Antigravity (global customization root is ~/.gemini/config/)
mkdir -p ~/.gemini/config
ln -sfn ~/.agents/skills ~/.gemini/config/skills

# Codex
mkdir -p ~/.codex
ln -sfn ~/.agents/skills ~/.codex/skills
```

*(On Windows, prefer `npx skills add <owner/repo> -g`, which handles cross-agent placement without manual POSIX symlinks.)*
