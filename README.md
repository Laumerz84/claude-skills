# Claude Code skills and plugins we use

What's installed on Andrew's PC (October 2026), with how to add each one to yours.
Run the `claude ...` commands in a terminal; the `/plugin` one inside a Claude Code chat.

## Plugins

| Plugin | What it does | Install |
| --- | --- | --- |
| **superpowers** ([obra/superpowers](https://github.com/obra/superpowers)) | A library of working habits for Claude: brainstorming before building, writing plans, systematic debugging, test-driven development, code review, git worktrees. Claude picks the right one for the task. | `/plugin install superpowers@claude-plugins-official` |

Heads-up: superpowers is eager. It asks questions before building and pushes test-first coding.
If that's too much, tell Claude in your `CLAUDE.md` when to skip it (see "Our house rules" below).

## Skills

| Skill | What it does | Install |
| --- | --- | --- |
| **no-ai-slop** ([petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop)) | Edits writing so it sounds less like AI while keeping your voice (cuts "it's not X, it's Y", "here's the thing", fake-deep endings...). `/no-ai-slop <text>` edits; `/no-ai-slop is this slop? <text>` only flags. | `npx skills add petergyang/no-ai-slop --skill no-ai-slop --global --yes` (or copy its `skills/no-ai-slop` folder into `%USERPROFILE%\.claude\skills\`) |
| **speedrun** (ours, in this repo) | Runs any setup or admin job that needs some of your clicks — accounts, connectors, bots, webhooks, cloud setup — as fast as possible. Claude does every part it can and hands you one short step at a time: the link, the exact clicks, copy-ready text, and how to tell it worked. Keeps progress, so a long setup can be resumed. | Copy this repo's `skills/speedrun` folder into `%USERPROFILE%\.claude\skills\` |

The speedrun skill lives in this repo rather than being installed from elsewhere, so edits belong here.
It is written for Andrew's PC: the description names him, and the "Known shortcuts and traps" section is
about tools on that machine (UI Report Tool's clipboard, Claude in Chrome's tab group). Everything else is
general. Change those lines to match your own setup after copying it in.

Built in, nothing to install: the Claude desktop app already has skills for Word, PowerPoint, Excel and PDF files,
deep research, scheduling, and browser / computer use.

## MCP servers (extra tools for Claude)

| Server | What it does | Install | Worth it? |
| --- | --- | --- | --- |
| **ollama-handoff** | Hands small jobs (summaries, extraction, commit messages) to a local Ollama model to save Claude usage. Needs [Ollama](https://ollama.com) running. | `uv tool install ollama-handoff` then `claude mcp add -s user ollama-handoff -- ollama-handoff` | Yes, if you run Ollama |
| **desktop-commander** | Files and terminal commands. | `claude mcp add -s user desktop-commander -- npx -y @wonderwhy-er/desktop-commander@latest` | Optional: Claude Code already has its own file and terminal tools |
| **windows-mcp** | Clicks, types and takes screenshots in Windows apps. | `claude mcp add -s user windows-mcp -- uvx windows-mcp serve` | Optional: often fails to connect; the desktop app's built-in computer use does the same |

Needs: [Node.js](https://nodejs.org) for `npx`, [uv](https://docs.astral.sh/uv/) for `uv` / `uvx`.

## Our own tools (Laumerz84)

| Repo | What |
| --- | --- |
| [ui-report-tool](https://github.com/Laumerz84/ui-report-tool) | Hotkey screenshots with arrows and notes, sent straight to Claude as a report |
| [app-launcher](https://github.com/Laumerz84/app-launcher) | One small window to start and stop your tools |
| [utilitybelt](https://github.com/Laumerz84/utilitybelt) | Terminal dashboard: PC health, disk space, running Claude chats |
| [codebase-dashboard](https://github.com/Laumerz84/codebase-dashboard) | Code stats and git activity for any folder, in the browser |

## Our house rules (optional)

Put lines like these in `%USERPROFILE%\.claude\CLAUDE.md` to get the same behaviour:

- No small per-function unit tests. Test-first only for number/data-heavy work, one test per feature.
- For a tool you've OK'd: no check-in questions mid-way, end-to-end checks only, then commit and push.
- UI changes: quick "does it start" check, then let me look at it.
- Keep agents few (1-4); say the expected cost before a big job.
