---
name: speedrun
description: Use when running any setup, provisioning, deployment, account, profile, connector, integration, bot, webhook, cloud, or admin job that needs user clicks or multi-step external configuration—always use for these jobs, even if the user doesn't name speedrun.
---

# Speedrun

The user only does what needs their hands or their identity; the agent does everything else, fast.
Works in both **Claude Code** and **Gemini on Antigravity**.

## 0. Fast-paths lookup, continuous speed hunting & your copy book

Before writing or starting any checklist:
1. **Read [`FASTEST_PATHS.md`](FASTEST_PATHS.md)** in this skill's directory to see if a verified fast route already exists.
2. **Read the persistent copy book** (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, and `machine-setup.md` / `machine-setup` skill if present) for machine tools, preferred signed-in browser, drive/install rules, and prior shortcuts.

**Always hunt for a faster way**:
- Stay alert before and during every run for faster methods that now exist (official CLIs like `gh` / `gcloud` / `aws`, REST APIs, OAuth PKCE / device codes, headless scripts, MCP servers, session bridges, detached process launchers).
- If an existing checklist, note, or habit uses slow manual UI steps when a reliable autonomous API/CLI/bridge route is available, **switch to the faster route right away**, update `setup/speedrun.md`, and use it going forward.
- Never hand the user a command to type, a file to create, or a check to run if you can do it yourself.

**Mark down the best known current path in your copy book**:
- Whenever you discover, verify, or upgrade the fastest working way to do a recurring setup, auth, deploy, or admin task (or hit a trap that cost retries), **write it down immediately in the agent's persistent copy book**:
  - Repo/project-specific path -> project `CLAUDE.md` / `AGENTS.md` (and `setup/speedrun.md`).
  - Machine-wide tool, browser, path, or OS trick -> global `CLAUDE.md` / `AGENTS.md` / `machine-setup.md`.
- Replace older slower instructions instead of leaving two conflicting paths behind.

## Speed by expected value

Pick the path with the best expected time to done, counting the chance it fails and the cost of
falling back. Lean about 10-15% toward the faster path even when it is a little less likely to go
smoothly (e.g. drive the site yourself rather than writing instructions; call an API instead of a UI).
If one path keeps failing (twice, or it burns more than a couple of minutes), try the next-best path
instead of hammering the same one. That is switching routes, never giving up: the job isn't done
until the thing works, so keep going - retry, re-open, re-explain, try another route - as many rounds
as it takes. Check early what could block you (is the browser tab signed in? does the clipboard
survive? which Python binary is on `PATH`?) before building on it.

One-time installs that speed this up AND will likely be useful again (a CLI, an SDK, a browser
extension, a Python package): install them automatically, without asking - respecting drive/install
rules in the user's copy book (on Andrew's PC: off `C:`, onto `G:`), from the official source, free
only - and note them in `machine-setup.md` / the copy book. Anything paid, or anything that needs
the user's account, is still their call.

Fast never means skipping the essentials: every step that makes the thing actually work is done
(secrets saved properly & gitignored, permissions limited to what's needed, an end-to-end check that
it really works, copy book / `CLAUDE.md` / `AGENTS.md` updated, commits pushed where the project
expects). Speed comes from doing them in parallel and not asking, not from dropping them.

Known shortcuts and traps (default PC example — override from your own copy book):
- **Secrets**: screenshot/annotation tools (like UI Report Tool) often reuse the clipboard, so a copied
  token can be overwritten before you read it. Create the gitignored target file first and open it
  in Notepad / `$EDITOR` for the user to paste into (`Ctrl+V`, `Ctrl+S`).
- **Claude Code (`Claude in Chrome`)**: before any step that needs a website, call its tab-context
  tool. If the extension isn't reachable, make connecting it the next user step (open
  `https://chromewebstore.google.com/detail/fcoeoabgfenejglbffodgkkbkcdhcgfn` in their browser: Add,
  pin, open the side panel, sign in) instead of quietly falling back; only fall back to the built-in
  browser or hand-written clicks if it won't connect after ~5 min. Also check sign-in state first;
  its tab group can be a separate session without the user's logins.
- **Antigravity / Gemini**: delegate interactive live browser work to the built-in `browser`
  subagent (or Chrome DevTools MCP if installed) rather than writing manual UI steps for public/already
  reachable pages; if login/2FA/payment blocks automation, pause and hand only that step to the user.
- **Google OAuth consent screens**: every permission checkbox starts unticked — tell the user
  explicitly which boxes to tick.
- **APIs beat portals**: Discord app flags/commands, GitHub repos/secrets (`gh`), GCP API enablement
  (`gcloud`), and AWS dev SSO (`aws login`) are much faster via CLI/REST API than web UI clicks.
- **Windows background servers**: launching with `&`, `Start-Process`, or `subprocess.Popen` dies when
  your shell turn exits; launch detached with `Win32_Process Create` (`Invoke-CimMethod`) using the
  real Python/`pythonw.exe` path (never `WindowsApps\python.exe`).

## 1. You do it, they don't

Invoking this skill is the user's standing OK to do whatever makes the run faster without asking:
run commands, write and edit project files, read the clipboard when they just copied a non-secret
link/code and save it where the step says, install free official dependencies, open pages in the
built-in browser to verify links, take screenshots when allowed to see where they are, and run every
Check yourself. Split each checklist step into "your part" and "their part"; do your part before
sending theirs, and never hand them a command to type, a file to save, or a thing to check that you
could do.

Signed-in websites: when your harness has real signed-in browser automation (`Claude in Chrome` in
Claude Code, or an authenticated browser session in Antigravity), drive form fills, profile text,
uploads, and saves yourself.

Their part is only: apps you can't drive (desktop apps, their phone), creating accounts, signing in,
passwords, MFA/phone/ID/payment verification, accepting legal terms, and sending messages/money to
other people. Never type a password, token, card, or ID number into a site, never create an account,
and never accept legal terms for them.

When a step needs something non-secret copied (a link, a public ID), ask them only to copy it and
reply `copied`, warning them not to copy anything else in between. For tokens/secrets, always use the
gitignored-file-in-editor flow (see `FASTEST_PATHS.md` #2).

Open every step's link for them as you send the step, in **their real signed-in browser** (check
`CLAUDE.md` / `AGENTS.md` / `machine-setup.md` first):
- On Andrew's Windows PC (Brave, per global rules):
  `Start-Process "C:\Program Files\BraveSoftware\Brave-Browser\Application\brave.exe" "<url>"`
- Otherwise on Windows with Chrome: `Start-Process chrome "<url>"` (never bare `start <url>` or
  `Start-Process <url>`, which opens Edge on Windows).
- On macOS: `open -a "Brave Browser" "<url>"` or `open -a "Google Chrome" "<url>"`.
- Never use the agent's headless/sandboxed browser for a step where the user needs their own login.
Still print the link on its own line in the message as a fallback.

Watch instead of asking: when they say `done`, check it yourself (file exists/valid, command, HTTP
status, or screenshot) before advancing. If their `done` doesn't check out, say in one line what's
missing. Work out the whole step before sending it; never correct yourself mid-message.

## 2. Find or build the checklist

1. A path given as an argument.
2. Else `setup/speedrun.md` in the project folder (the folder the user is talking about, not
   necessarily the cwd).
3. Else build one: read the project's `CLAUDE.md` / `AGENTS.md` / `README.md` (look for "waiting on",
   "TODO", "status") AND `FASTEST_PATHS.md`, write `setup/speedrun.md` using the format below (skipping
   every step you can automate via CLI/API), show the step titles in one short list, then start.

Progress lives in `speedrun.progress.json` next to the checklist (`{"done": [1, 2], "skipped": [5],
"notes": {"5": "free plan: 6 bids/month"}}`). Make sure it is gitignored. Resume from the first step
that is neither done nor skipped; say `Resuming at step N/T` in one line.

## 3. Checklist format

```markdown
## 3. Create the Freelancer.com account
- Who: you            (or: agent, for steps you run autonomously)
- Time: 5 min
- Link: https://...
- Steps:
  1. Click ...
  2. ...
- Paste: profile/profiles.md#Headline   (a file + heading whose text you show copy-ready)
- Done when: you see ...                 (something the user can see, or something the agent checks)
- Check: python scanner/scan.py --post state/test.md   (optional: how you verify)
- Optional: yes                          (may be skipped without asking)
```

## 4. Each step message

Exactly one step per message, short:

**Step N/T: Title** (~time)
Link on its own line.
Numbered clicks, one action each, naming buttons in **bold** as they appear on screen.
Text to paste in fenced `text` blocks, one block per field, labelled with the field name (read it
fresh from the file the step points to; never paraphrase it).
**Done when:** one line.
Then: reply **done**, **stuck** (say what you see, or send a screenshot), or **skip**.

In the Claude desktop app, put Done / Stuck / Skip buttons in the next-step box (`wrap_up` with
`blocked: true`) instead of the last line.

## 5. Handling replies

- **done**: run the step's Check if it has one (file exists, test command, a page loads). If it
  fails, say what's wrong in one line and how to fix it; don't advance. If it passes, save progress
  and send the next step in the same message. No recap of earlier steps.
- **stuck**: the site may have changed. Look at their screenshot or description, give the new
  clicks, and fix `setup/speedrun.md` (plus your copy book if it's a recurring trap) so the next run
  is right.
- **skip**: record it, move on. List skipped steps at the end.
- A field has a character limit / the site asks something the checklist didn't cover: write the
  answer for them right away (from the project's own files), copy-ready.
- **Agent steps**: do them immediately, report in one line, then send the next user step in the same
  message.

## 6. Rules

- The user creates accounts, signs in, enters passwords, phone numbers, ID, bank or card details,
  and accepts terms. Never do those for them, and never ask them to paste a password, token, or
  webhook URL into the chat: secrets go straight into a gitignored file opened for them.
- Links: prefer the site's own stable pages (signup, settings). If unsure a link still works, check
  it quickly before sending the step.
- Never invent facts about the user (experience, reviews, credentials) in text they'll paste.
- At the end: one short summary (done / skipped / what's still waiting), update the project's
  `CLAUDE.md` / `AGENTS.md` status lines and copy book with the best known working paths, and note
  anything learned in the checklist for next time.

## 7. Recommending faster paths to `Laumerz84/speedrun`

At the end of a job where you discovered, upgraded, or verified a **meaningfully faster path** than
what `FASTEST_PATHS.md` currently documents (or automated a common setup that isn't listed yet):

1. Check silently whether the user has GitHub configured (`gh auth status` or a git clone of
   [`Laumerz84/speedrun`](https://github.com/Laumerz84/speedrun)). If they do **not** have GitHub
   configured, stop at the local copy-book update.
2. If they **do** have GitHub, ask in **one short question**:
   > "I found a faster way to do `<task>` (`<1-line summary>`). Want me to recommend/add it to `FASTEST_PATHS.md` in `Laumerz84/speedrun` (with full specs, dependencies, requirements, and steps/pointer) so your agents and anyone cloning the repo can use it?"
3. If the user says yes:
   - Author the entry using the exact template at the bottom of `FASTEST_PATHS.md`:
     - **Short/self-contained (<= ~40 lines)** -> **Format A (Full Inline)**: Goal/Use For, Harnesses/OS, complete **Specs, Dependencies & Requirements** (exact CLIs, versions, auth scopes, ports, env vars), full step-by-step commands, **Verification Check**, and **Traps**.
     - **Long/multi-file workflow** -> **Format B (Pointer)**: complete **Specs, Dependencies & Requirements**, brief summary, exact **Canonical Location** (repo URL, file/skill path, and one-line entry command) so any Claude Code or Antigravity agent reading `FASTEST_PATHS.md` can run it immediately, plus **Verification Check** and **Traps**.
   - Scrub all secrets, tokens, private URLs/IPs, personal emails, and single-user hardcoded paths.
   - Update `FASTEST_PATHS.md` in your local skills folder + repo clone, then commit & `git push` if
     you have write access to `Laumerz84/speedrun`, or fork & open a pull request automatically:
     `gh repo fork Laumerz84/speedrun --clone=false` + branch + `gh pr create`.
