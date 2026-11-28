# Fastest Known Paths (`speedrun` Catalog)

Upstream repo: [`Laumerz84/speedrun`](https://github.com/Laumerz84/speedrun)

A shared, agent-executable index of the **fastest verified paths** to set up tools, authenticate services, deploy apps, and automate admin workflows in **Claude Code** and **Gemini on Antigravity**.

## How Agents Use This File

1. **Read before planning**: Check this file alongside your persistent copy book (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, and `machine-setup.md` / `machine-setup`) before writing or running a `setup/speedrun.md` checklist.
2. **Switch up when a faster route exists**: If a checklist or habit uses manual browser clicks where a CLI, REST API, OAuth PKCE flow, or bridge route exists here, switch to the faster path and update the checklist + copy book.
3. **Choose the right entry format when adding or contributing a new path to `Laumerz84/speedrun`**:
   - **Format A — Full Inline Recipe** (self-contained, roughly 40 lines or fewer): Put complete specs, dependencies, requirements, exact commands/steps, and verification right in this file so any agent can run it cold.
   - **Format B — Pointer Recipe** (long/multi-file setups): Put complete specs, dependencies, requirements, a brief summary, and the **Canonical Location** (repo URL, relative file path or skill, and exact entry command) so any agent can jump straight to the source and execute it.
4. **Sanitize before committing or PRing**: Never commit tokens, passwords, private IPs, API keys, personal emails, or single-user paths. Use `$HOME`, `%USERPROFILE%`, `<PROJECT_DIR>`, and `<PLACEHOLDER>` variables.

---

## Quick Index

| Task | Fastest Known Path | Format |
| --- | --- | --- |
| 1. GitHub repos, org access, Actions secrets & PRs | `gh` CLI non-interactive commands | Inline (A) |
| 2. Secret & token capture without chat leaks | Pre-created gitignored file in editor (`Ctrl+V`, `Ctrl+S`) | Inline (A) |
| 3. Persistent Windows background servers from agent turns | PowerShell WMI `Win32_Process Create` with real binary | Inline (A) |
| 4. Opening user-click links in their signed-in browser | Explicit browser binary from copy book (not bare URL open) | Inline (A) |
| 5. Discord bot flags, slash commands & invite URL | Discord REST API + bot token after 1-time app create | Inline (A) |
| 6. Google Cloud & OAuth client setup | `gcloud services enable` + PKCE + pre-ticked scope notes | Inline (A) |
| 7. AWS local CLI/SDK credentials without static IAM keys | `aws login --profile <name>` browser SSO + UTF-8 fix | Inline (A) |
| 8. Cross-machine zip deploy & remote daemon restart | HTTP/SSH zip receiver + remote WMI restart + `/state` check | Pointer (B) |
| 9. Cross-agent delegation (Claude Code <-> Antigravity) | Headless `claude -p` or local session bridge (`agy-bridge`) | Pointer (B) |

---

## 1. GitHub Repos, Org Access, Actions Secrets & PRs (`gh` CLI) [Format A]

- **Use For**: Creating repos, adding collaborators, setting repo/org Actions secrets, inviting org members, creating PRs, checking repo visibility/CI.
- **Harnesses / OS**: Claude Code & Antigravity / Windows, macOS, Linux.
- **Specs, Dependencies & Requirements**:
  - `gh` CLI (`>= 2.40`) installed and on `PATH` (Windows default: `C:\Program Files\GitHub CLI\gh.exe`).
  - Authenticated once by user via `gh auth login` (scopes: `repo`, plus `admin:org` only if managing org teams/invites).
  - Target folder initialized with `git`.
- **Full Process**:
  1. Verify auth once: `gh auth status`.
  2. Create and push a repo in one shot:
     ```bash
     gh repo create <ORG_OR_USER>/<REPO> --private --source=. --remote=origin --push
     ```
     (Use `--public` only when explicitly requested.)
  3. Set an Actions secret from a local file without echoing it to stdout or chat:
     ```bash
     gh secret set <SECRET_NAME> --repo <ORG_OR_USER>/<REPO> < <SECRET_FILE>
     ```
  4. Create a PR without opening a browser:
     ```bash
     gh pr create --title "<TITLE>" --body "<BODY>"
     ```
  5. Invite an org member or grant repo access: `gh api -X PUT /orgs/<ORG>/invitations -f email=<EMAIL>` or `gh repo add-collaborator` / `gh api`.
- **Verification Check**: `gh repo view <ORG_OR_USER>/<REPO> --json name,visibility,url` returns exit code `0` and expected visibility; `gh pr view` confirms PR URL.
- **Traps**:
  - Windows Store / restricted shells sometimes miss `C:\Program Files\GitHub CLI\gh.exe` in `PATH` — invoke full path if needed.
  - Org-wide default permissions may be `READ`; grant per-repo write explicitly if collaborators need push access.

---

## 2. Zero-Chat Secret & Token Capture (Gitignored File in Editor) [Format A]

- **Use For**: API keys, bot tokens, OAuth client JSONs, webhook URLs, `.env` values that the user copies from a browser dashboard.
- **Harnesses / OS**: Claude Code & Antigravity / Windows, macOS, Linux.
- **Specs, Dependencies & Requirements**:
  - Project `.gitignore` configured to ignore `.env`, `secrets/`, `*.secret`, or the specific token file before creating it.
  - A plain text editor (`notepad.exe` on Windows, `open -t` / TextEdit on macOS, `$EDITOR` on Linux).
- **Full Process**:
  1. Ensure the target path is listed in `.gitignore` (check with `git check-ignore -v <TARGET_FILE>`).
  2. Create the empty target file yourself first (e.g. `.env` with the key prefix or an empty `.secrets/<name>.txt`).
  3. Open that exact file in the user's editor for them:
     - Windows: `Start-Process notepad.exe "<PROJECT_DIR>\<TARGET_FILE>"`
     - macOS/Linux: open file in `$EDITOR` / GUI editor.
  4. Ask the user ONLY to copy the secret from their browser and paste + save (`Ctrl+V`, `Ctrl+S` on Windows/Linux; `Cmd+V`, `Cmd+S` on macOS), then reply `done`.
  5. Never ask them to paste secrets in chat, and never print the file contents back to chat.
- **Verification Check**: Check file exists and has non-zero expected format/length without printing the secret value (e.g. Python checking `len(val) > 20` or running the service's health check).
- **Traps**:
  - Screenshot/annotation tools and clipboard managers often overwrite the clipboard before an agent can read it; writing straight to a pre-opened file avoids clipboard loss completely.

---

## 3. Persistent Background Daemons on Windows (`Win32_Process Create`) [Format A]

- **Use For**: Local web servers (`vite`, `uvicorn`, `http.server`), tray apps, watchers, or workers started by an agent session that must stay alive after the agent's turn/shell ends.
- **Harnesses / OS**: Claude Code & Antigravity / Windows 10/11.
- **Specs, Dependencies & Requirements**:
  - PowerShell 5.1+ (`powershell.exe`) with CIM/WMI (`Invoke-CimMethod` on `Win32_Process`).
  - Full path to the real executable (e.g. `C:\Users\<USER>\AppData\Local\Python\pythoncore-3.14-64\pythonw.exe` or `<PROJECT_DIR>\.venv\Scripts\pythonw.exe`), **never** the `%LOCALAPPDATA%\Microsoft\WindowsApps\python.exe` execution alias.
- **Full Process**:
  1. Spawn detached via WMI `Win32_Process Create`:
     ```powershell
     Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{
       CommandLine      = '"C:\path\to\pythonw.exe" server.py --port 8765'
       CurrentDirectory = 'G:\my-project'
     }
     ```
  2. For Node/npm tools not on system PATH, prepend the node folder inside `cmd.exe /c`:
     ```powershell
     Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{
       CommandLine      = 'cmd.exe /c "set PATH=G:\Tools\nodejs;%PATH% && npm run dev"'
       CurrentDirectory = 'G:\my-project'
     }
     ```
  3. Wait ~1-2 seconds, then verify the spawned `ProcessId` or listening port.
- **Verification Check**: `Get-NetTCPConnection -LocalPort <PORT> -State Listen` or HTTP GET to `http://127.0.0.1:<PORT>/health` returns HTTP `200`.
- **Traps**:
  - Processes started with bare `&`, `Start-Process`, or Python `subprocess.Popen` inside an Antigravity or Claude Code shell turn are tied to the job object / process tree and are frequently killed as soon as the turn finishes.
  - Calling `WindowsApps\python.exe` from WMI fails with permissions/stub errors; always resolve the real interpreter binary first.

---

## 4. Opening User-Step Links in Their Real Signed-In Browser [Format A]

- **Use For**: Any step requiring the user's existing cookies/sign-ins, OAuth consent, billing, or human clicks on Windows/macOS.
- **Harnesses / OS**: Claude Code & Antigravity / Windows, macOS, Linux.
- **Specs, Dependencies & Requirements**:
  - Check the user's global copy book (`CLAUDE.md`, `AGENTS.md`, `machine-setup.md`) for their preferred signed-in browser executable path (e.g. Brave, Chrome, Arc).
  - If driving websites via browser automation:
    - **Claude Code**: check `Claude in Chrome` tab-context first; if disconnected, make connecting the extension the next single user step before falling back.
    - **Antigravity**: delegate interactive live web apps directly to the `browser` subagent, or check Chrome DevTools MCP if configured.
- **Full Process**:
  1. On Windows with Brave as preferred browser:
     ```powershell
     Start-Process "C:\Program Files\BraveSoftware\Brave-Browser\Application\brave.exe" "<URL>"
     ```
     With Chrome instead:
     ```powershell
     Start-Process "chrome" "<URL>"
     ```
  2. On macOS: `open -a "Google Chrome" "<URL>"` or `open -a "Brave Browser" "<URL>"`.
  3. Always print `<URL>` on its own line in the step message as fallback.
- **Verification Check**: Process launches cleanly with exit code `0`; ask user to confirm the signed-in page loaded or verify state via API/CLI check.
- **Traps**:
  - Never run bare `Start-Process <URL>`, `start <URL>`, or `explorer <URL>` on Windows when the user signs in on Brave or Chrome — Windows defaults `http(s)` links to Edge, landing the user in an unsigned-out browser.
  - Built-in / headless browser automation tabs often run in a separate profile without the user's active logins; verify sign-in state first instead of fighting login walls.

---

## 5. Discord Bot & Application Provisioning (REST API over Portal UI) [Format A]

- **Use For**: Configuring bot flags/intents, registering slash commands, updating bot profile/description, and creating invite URLs without clicking through every Discord Developer Portal page.
- **Harnesses / OS**: Claude Code & Antigravity / Windows, macOS, Linux.
- **Specs, Dependencies & Requirements**:
  - Human clicks once: create the app in `https://discord.com/developers/applications`, open **Bot**, click **Reset Token**, and save into a gitignored secret file (Recipe #2).
  - `curl` or Python `urllib`/`requests`.
- **Full Process**:
  1. Read `APPLICATION_ID` (`GET https://discord.com/api/v10/oauth2/applications/@me` with `Authorization: Bot <TOKEN>`).
  2. Patch application flags/settings via `PATCH https://discord.com/api/v10/applications/@me` instead of clicking UI toggles (e.g. `flags` bitmask for Message Content / Presence / Guild Members intents).
  3. Bulk-register all slash commands via `PUT https://discord.com/api/v10/applications/<APP_ID>/commands`.
  4. Construct the exact OAuth2 install URL (`https://discord.com/oauth2/authorize?client_id=<APP_ID>&permissions=<BITMASK>&scope=bot%20applications.commands`) and open it in the user's signed-in browser (Recipe #4) so they just pick the server and click **Authorize**.
- **Verification Check**: `GET https://discord.com/api/v10/applications/@me/commands` returns HTTP `200` with registered command names; Gateway WebSocket/bot script connects cleanly.
- **Traps**:
  - Privileged intents beyond 100 guilds require manual verification; for `< 100` guilds, API/portal toggle takes effect immediately.

---

## 6. Google Cloud & OAuth Client Setup (`gcloud` + PKCE Loopback) [Format A]

- **Use For**: Creating GCP projects, enabling APIs (Gmail, Calendar, Drive, Sheets, Vertex), and setting up local OAuth tokens without clicking through dozens of GCP Console menus.
- **Harnesses / OS**: Claude Code & Antigravity / Windows, macOS, Linux.
- **Specs, Dependencies & Requirements**:
  - Google Cloud SDK (`gcloud`) authenticated once via `gcloud auth login`.
  - Free-tier / billing-linked GCP account if creating paid API projects.
- **Full Process**:
  1. Create/select project & enable all needed APIs in a single command:
     ```bash
     gcloud projects create <PROJECT_ID>
     gcloud config set project <PROJECT_ID>
     gcloud services enable gmail.googleapis.com calendar-json.googleapis.com drive.googleapis.com
     ```
  2. Only send the user to **Google Auth Platform -> Audience / Branding / Clients** (`https://console.cloud.google.com/auth/overview?project=<PROJECT_ID>`) if creating the first OAuth Consent Screen + Desktop App client JSON (or use `gcloud iap oauth-clients` where supported).
  3. Add the user's email under **Test users** (while app status is **Testing**) so consent succeeds without Google app verification.
  4. Download `credentials.json` into a gitignored `.secrets/` path and run your local PKCE loopback script (`InstalledAppFlow.run_local_server(port=0)`).
  5. In the browser consent popup, warn the user explicitly which permission checkboxes to tick.
- **Verification Check**: `gcloud services list --enabled` shows required APIs; token refresh/API smoke test (`users.getProfile` etc.) returns HTTP `200`.
- **Traps**:
  - **All permission checkboxes on Google's OAuth consent screen start UNTICKED** — always tell the user which boxes to tick so the token actually has the scopes your app expects.
  - Testing-mode refresh tokens expire after **7 days** unless published to Production (still fine for personal tools if documented).

---

## 7. AWS Local Dev Sign-In Without Static IAM Keys (`aws login`) [Format A]

- **Use For**: Authenticating AWS CLI v2 and AWS SDKs (`boto3`, `@aws-sdk/*`) on a dev machine without creating long-lived IAM access keys.
- **Harnesses / OS**: Claude Code & Antigravity / Windows, macOS, Linux.
- **Specs, Dependencies & Requirements**:
  - AWS CLI v2 (`>= 2.30`, e.g. `2.39.2`). On Windows, to install off `C:`, unpack the signed MSI cleanly:
    `msiexec /a AWSCLIV2.msi /qn TARGETDIR=G:\Tools\AWSCLIV2-root` and add `G:\Tools\AWSCLIV2-root\Amazon\AWSCLIV2` to user `PATH`.
- **Full Process**:
  1. Run `aws login --profile <PROFILE> --region us-east-1` (opens browser SSO / root / IAM Identity Center sign-in).
  2. User completes browser sign-in and clicks **Allow**.
  3. Set `PYTHONIOENCODING=utf-8` on Windows if running Python AWS tooling (`aws agent-toolkit`, etc.) to prevent `charmap` console crashes.
- **Verification Check**: `aws sts get-caller-identity --profile <PROFILE>` returns Account, UserId, and Arn with exit code `0`.
- **Traps**:
  - Standard `aws configure` asks for static keys (avoid unless required for CI); `aws login` issues auto-refreshing short-lived session credentials.
  - Official `install.ps1` on Windows ignores custom drives and forces `%LOCALAPPDATA%` / `Program Files`; `msiexec /a` administrative unpack works cleanly on `G:`.

---

## 8. Cross-Machine Zero-Touch Zip Push & Service Restart [Format B — Pointer]

- **Use For**: Deploying code updates to a second machine on the same LAN (e.g. PC <-> Laptop) without asking the user to copy files or type commands in a remote terminal.
- **Harnesses / OS**: Claude Code & Antigravity / LAN peers running Python.
- **Specs, Dependencies & Requirements**:
  - HTTP upload/control endpoint OR SSH/session bridge on the target machine, plus a local packager script building a deterministic `.zip` excluding `.venv/`, `.git/`, and logs.
  - Real Python path on the remote host (may differ from local host, e.g. `<PROJECT_DIR>\.venv\Scripts\python.exe` vs system Python).
- **Summary**: Build deployment zip locally -> transfer to target machine -> expand cleanly -> stop old listener PID -> spawn replacement via detached WMI (`Win32_Process Create`, Recipe #3) -> verify live HTTP `/state` + POST round-trip.
- **Canonical Location**:
  - Project pattern example: look for `deploy/` scripts or `hub.py` / `receiver.py` patterns in your active project (e.g. `G:\Relay\docs\superpowers\plans\2026-11-27-jarvis-v4-sonos-homebase.md` or project `CLAUDE.md`), OR run via Recipe #9 bridge to invoke the remote agent directly:
    ```bash
    python <PROJECT_DIR>/tools/deploy.py --target <REMOTE_HOST> --verify
    ```
- **Verification Check**: Remote `GET http://<REMOTE_HOST>:<PORT>/state` returns `200 OK` with expected version/fields, and an end-to-end control endpoint (`POST`) returns `200 OK`.
- **Traps**:
  - Never overwrite a running Windows `.venv` or locked `.pyd`/`.dll` without stopping the owning PID first.
  - Remote Python interpreter paths often differ between machines (`python` on `PATH` vs full `pythoncore-3.x` path).

---

## 9. Cross-Agent Delegation & Go-Between (`Claude Code` <-> `Antigravity / Gemini`) [Format B — Pointer]

- **Use For**: Making Claude Code and Gemini on Antigravity (or sessions across `PC <-> Laptop`) talk directly and run second opinions, code reviews, or multi-step go-between tasks without the user manually copy-pasting prompts.
- **Harnesses / OS**: Claude Code & Antigravity / Local + LAN.
- **Specs, Dependencies & Requirements**:
  - For headless Claude from Antigravity or scripts: `claude` CLI installed (`claude --version`) and signed in.
  - For reading/messaging live Antigravity sessions (`local`, `pc`, `laptop`): local bridge daemon listening on HMAC-authenticated port (e.g. `agy-bridge`) or Antigravity `conversations` HTTP+JSON API.
- **Summary**: Instead of handing prompts to the user to paste between windows, invoke the sibling agent programmatically, pass dense `FROM / RE / CHANGE / IMPACT / ACTION` messages, wait for completion, and report verified results back to the user.
- **Canonical Location**:
  - **Claude from Antigravity**: `G:\Tools\ask-claude\ask_claude.py` (skill: `~/.gemini/config/skills/ask-claude/SKILL.md`), or headless CLI `claude -p "<PROMPT>"`.
  - **Antigravity sessions & swarms (`local` / `pc` / `laptop`)**: `G:\Tools\agy-bridge\agy_bridge.py` (skill: `~/.gemini/config/plugins/migrated-settings/skills/agy-bridge/SKILL.md`, command: `python agy_bridge.py sessions|read|swarms|send|new <target> ...`).
  - **Local Antigravity conversations API**: builtin `conversations` skill (`~/.gemini/antigravity/builtin/skills/conversations/SKILL.md`).
- **Verification Check**: Target agent acknowledges or returns output JSON / transcript reply with zero manual user copy-paste.
- **Traps**:
  - On Windows when spawning bridge/Python from restricted shells or UNC paths, invoke the real Python executable directly and set working directory to a concrete local folder.

---

## Template for New Entries (Copy & Fill Before Pushing or PRing to `Laumerz84/speedrun`)

### Format A — Inline Recipe

```markdown
## N. <Short Descriptive Title> [Format A]

- **Use For**: <1-line summary of tasks/setups this speeds up>
- **Harnesses / OS**: Claude Code & Antigravity / <Windows | macOS | Linux>
- **Specs, Dependencies & Requirements**:
  - <Exact CLI / SDK / version / auth scope / port / env vars>
  - <Minimal human action, if any>
- **Full Process**:
  1. <Exact command or API call>
  2. <Next step>
- **Verification Check**: <Exact command / HTTP status / file check that proves it works>
- **Traps**:
  - <Non-obvious pitfall discovered during real runs>
```

### Format B — Pointer Recipe (For Long Workflows)

```markdown
## N. <Short Descriptive Title> [Format B — Pointer]

- **Use For**: <1-line summary>
- **Harnesses / OS**: Claude Code & Antigravity / <OS>
- **Specs, Dependencies & Requirements**:
  - <Exact CLIs / runtimes / accounts / env vars needed BEFORE opening the pointer>
- **Summary**: <2-3 line overview of why this is the fastest route>
- **Canonical Location**:
  - **Repo / URL**: <https://github.com/... or relative path>
  - **Entry File / Skill**: <path/to/SKILL.md or script>
  - **Entry Command**: `<exact command to start or read it>`
- **Verification Check**: <Exact E2E check proving success>
- **Traps**:
  - <Known gotchas>
```
