# Agent Skills & Plugins (`claude-skills`)

Shared skills, plugins, MCP server notes, and links for **Claude Code** and **Gemini on Antigravity**.

> **Standalone `speedrun` repo:** [`Laumerz84/speedrun`](https://github.com/Laumerz84/speedrun) (public) holds the standalone `speedrun` skill + shared `FASTEST_PATHS.md` catalog (`skills/speedrun` in this repo mirrors it).

## Quick Install (`speedrun` Skill)

Clone the standalone public repo directly into your agent's skills folder:

- **Claude Code** (global):
  - Windows (PowerShell):
    ```powershell
    git clone https://github.com/Laumerz84/speedrun.git "$env:USERPROFILE\.claude\skills\speedrun"
    ```
  - macOS / Linux:
    ```bash
    git clone https://github.com/Laumerz84/speedrun.git ~/.claude/skills/speedrun
    ```

- **Google Antigravity / Gemini** (global):
  - Windows (PowerShell):
    ```powershell
    git clone https://github.com/Laumerz84/speedrun.git "$env:USERPROFILE\.gemini\antigravity\skills\speedrun"
    ```
  - macOS / Linux:
    ```bash
    git clone https://github.com/Laumerz84/speedrun.git ~/.gemini/antigravity/skills/speedrun
    ```

> Tip: Add your own browser path, OS rules, and machine inventory to `~/.claude/CLAUDE.md` or `~/.gemini/GEMINI.md` / `AGENTS.md` — `speedrun` reads your persistent copy book alongside [`FASTEST_PATHS.md`](skills/speedrun/FASTEST_PATHS.md) automatically.

---

## Plugins

| Plugin | What it does | Install (Claude Code) |
| --- | --- | --- |
| **superpowers** ([obra/superpowers](https://github.com/obra/superpowers)) | A library of working habits for Claude: brainstorming before building, writing plans, systematic debugging, test-driven development, code review, git worktrees. Claude picks the right one for the task. | `/plugin install superpowers@claude-plugins-official` |

Heads-up: superpowers is eager. It asks questions before building and pushes test-first coding.
If that's too much, tell your agent in `CLAUDE.md` / `AGENTS.md` when to skip it (see "Our house rules" below).

## Skills

| Skill | What it does | Install |
| --- | --- | --- |
| **speedrun** ([`Laumerz84/speedrun`](https://github.com/Laumerz84/speedrun), mirrored in [`skills/speedrun`](skills/speedrun/SKILL.md)) | Runs any setup, deploy, auth, or admin job as fast as possible across **Claude Code** and **Gemini on Antigravity**. Always checks [`FASTEST_PATHS.md`](skills/speedrun/FASTEST_PATHS.md) and your copy book, hunts for faster API/CLI routes, hands the user only the exact clicks/logins/terms it can't do, writes winning routes back to your copy book, and offers to PR/push new fast paths to [`Laumerz84/speedrun`](https://github.com/Laumerz84/speedrun). | `git clone https://github.com/Laumerz84/speedrun.git ...` (see Quick Install above) |
| **no-ai-slop** ([petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop)) | Edits writing so it sounds less like AI while keeping your voice (cuts "it's not X, it's Y", "here's the thing", fake-deep endings...). `/no-ai-slop <text>` edits; `/no-ai-slop is this slop? <text>` only flags. | `npx skills add petergyang/no-ai-slop --skill no-ai-slop --global --yes` |

Built in, nothing to install: the Claude desktop app already has skills for Word, PowerPoint, Excel and PDF files, deep research, scheduling, and browser / computer use; Antigravity includes builtin skills and subagents for browser automation, workflows, and plugins.

## MCP servers (extra tools)

| Server | What it does | Install (Claude Code) | Worth it? |
| --- | --- | --- | --- |
| **ollama-handoff** | Hands small jobs (summaries, extraction, commit messages) to a local Ollama model to save Claude usage. Needs [Ollama](https://ollama.com) running. | `uv tool install ollama-handoff` then `claude mcp add -s user ollama-handoff -- ollama-handoff` | Yes, if you run Ollama |
| **desktop-commander** | Files and terminal commands. | `claude mcp add -s user desktop-commander -- npx -y @wonderwhy-er/desktop-commander@latest` | Optional: Claude Code & Antigravity already have file and terminal tools |
| **windows-mcp** | Clicks, types and takes screenshots in Windows apps. | `claude mcp add -s user windows-mcp -- uvx windows-mcp serve` | Optional: often fails to connect; built-in computer use / browser tools do the same |

Needs: [Node.js](https://nodejs.org) for `npx`, [uv](https://docs.astral.sh/uv/) for `uv` / `uvx`.

## Our own tools (Laumerz84)

| Repo | What |
| --- | --- |
| [speedrun](https://github.com/Laumerz84/speedrun) | Autonomous setup & admin skill + shared `FASTEST_PATHS.md` catalog for Claude Code and Antigravity |
| [ui-report-tool](https://github.com/Laumerz84/ui-report-tool) | Hotkey screenshots with arrows and notes, sent straight to your agent as a report |
| [app-launcher](https://github.com/Laumerz84/app-launcher) | One small window to start and stop your tools |
| [utilitybelt](https://github.com/Laumerz84/utilitybelt) | Terminal dashboard: PC health, disk space, running agent chats |
| [codebase-dashboard](https://github.com/Laumerz84/codebase-dashboard) | Code stats and git activity for any folder, in the browser |

## Our house rules (optional)

Put lines like these in `%USERPROFILE%\.claude\CLAUDE.md` (or your `AGENTS.md` / `GEMINI.md`) to get the same behaviour:

- No small per-function unit tests. Test-first only for number/data-heavy work, one test per feature.
- For a tool you've OK'd: no check-in questions mid-way, end-to-end checks only, then commit and push.
- UI changes: quick "does it start" check, then let me look at it.
- Keep agents few (1-4); say the expected cost before a big job.
- Record verified fastest setup/deploy routes in your copy book immediately and offer to share new general routes into [`Laumerz84/speedrun`](https://github.com/Laumerz84/speedrun) (`FASTEST_PATHS.md`).
