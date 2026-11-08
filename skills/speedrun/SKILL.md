---
name: speedrun
description: Run any setup or admin job that needs some of the user's clicks (accounts, profiles, connectors, integrations, bots, webhooks, cloud setup, publishing listings) as fast as possible - Claude does every part it can and hands the user one short step at a time with the link, the exact clicks, copy-ready text, and how to tell it's done; keeps progress so it can resume. Andrew wants this used ALWAYS for such jobs, not only when he says "speedrun", "walk me through setup", "feed me the steps one by one", or names a checklist file.
---

# Speedrun

The user only does what needs their hands or their identity; you do everything else, fast.

## Speed by expected value

Pick the path with the best expected time to done, counting the chance it fails and the cost of
falling back. Lean about 10-15% toward the faster path even when it is a little less likely to go
smoothly (e.g. drive the site yourself rather than writing instructions; call an API instead of a UI).
If one path keeps failing (twice, or it burns more than a couple of minutes), try the next-best path
instead of hammering the same one. That is switching routes, never giving up: the job isn't done
until the thing works, so keep going - retry, re-open, re-explain, try another route - as many rounds
as it takes (the Gmail connector took four tries on 2026-11-02 and that was right). Check early what
could block you (is my browser tab signed in? does the clipboard survive?) before building on it.

One-time installs that speed this up AND will likely be useful again (a CLI, an SDK, a browser
extension, a Python package): install them automatically, without asking - off C: per CLAUDE.md,
from the official source, free only - and note them in machine-setup.md. Anything paid, or anything
that needs the user's account, is still their call.

Fast never means skipping the essentials: every step that makes the thing actually work is done
(secrets saved properly, permissions limited to what's needed, an end-to-end check that it really
works, notes/CLAUDE.md updated, commits pushed where the project does that). Speed comes from doing
them in parallel and not asking, not from dropping them.

Known shortcuts and traps on this PC:
- Secrets: the UI Report Tool reuses the clipboard, so a copied token can be overwritten before you
  read it. Prefer opening an empty file in Notepad for the user to paste into (Ctrl+V, Ctrl+S).
- Claude in Chrome not connected: before any step that needs a website, call its tab-context tool.
  If the extension isn't reachable, make connecting it the next user step (open
  https://chromewebstore.google.com/detail/fcoeoabgfenejglbffodgkkbkcdhcgfn in Chrome: Add to
  Chrome, pin, open the side panel, sign in) instead of quietly switching to the built-in browser.
  Fall back to the built-in browser or hand-written clicks only if it still won't connect after a
  few rounds (~5 min). (Router fix, 2026-11-07.)
- Claude in Chrome's tab group can be a separate session from the user's own tabs (not signed in to
  Discord, etc.). Check the sign-in state first; if it's out, hand that one site's clicks to the user
  in their own tab rather than fighting it.
- Google OAuth consent screens start with every permission box unticked; tell the user which to tick.
- Many settings have an API that's faster than the UI (e.g. Discord app flags via the bot token).

## 0. You do it, they don't

Invoking this skill is the user's standing OK to do whatever makes the run faster without asking:
run commands, write and edit project files, read the clipboard (e.g. a link they just copied) and
save it where the step says, install what a step needs (off C:), open pages in the built-in browser
to check links, take screenshots of the user's screen (computer-use) to see where they are, and run
every Check yourself. Split each checklist step into "your part" and "their part"; do your part
before sending theirs, and never hand them a command to type, a file to save or a thing to check
that you could do.

Signed-in websites: drive them yourself with Claude in Chrome (the user's real Chrome and its
sign-ins): fill profile text, tick skills, upload files, save settings. Invoking this skill is their
OK for those form fills and saves.

Their part is only: apps you can't drive (Discord desktop, their phone), creating accounts, signing in, passwords, phone/ID/payment verification, accepting terms, and
sending anything to other people. The safety rules still apply in full: never type a password,
token, card or ID number into a site, never create an account or accept terms for them.

When a step needs something copied (a link, a code), ask them only to copy it and reply "copied";
then read the clipboard yourself and save it without printing it. Warn them not to copy anything
else in between (including text from the chat).

Open every step's link for them as you send the step, in Chrome (the user's browser, where their
sign-ins live): `Start-Process chrome <url>` on Windows, `open -a "Google Chrome" <url>` on macOS.
Not the system default (it may be Edge), and not the built-in browser, which is only for pages
you check yourself. Still print the link in the message as a fallback.

Watch instead of asking: when they say done, check it yourself (file, command, a screenshot of the
app) before moving on. If their "done" doesn't check out, say exactly what's missing.

Work out the whole step before sending it (order of copy/paste, what overwrites what); never
correct yourself mid-message.

## 1. Find the checklist

1. A path given as an argument.
2. Else `setup/speedrun.md` in the project folder (the folder the user is talking about, not
   necessarily the cwd).
3. Else build one: read the project's CLAUDE.md / README (look for "waiting on", "TODO", "status"),
   write `setup/speedrun.md` in the format below, show the step titles in one short list, then start.

Progress lives in `speedrun.progress.json` next to the checklist (`{"done": [1, 2], "skipped": [5],
"notes": {"5": "free plan: 6 bids/month"}}`). Make sure it is gitignored. Resume from the first step
that is neither done nor skipped; say "Resuming at step N/T" in one line.

## 2. Checklist format

```markdown
## 3. Create the Freelancer.com account
- Who: you            (or: Claude, for steps Claude does itself)
- Time: 5 min
- Link: https://...
- Steps:
  1. Click ...
  2. ...
- Paste: profile/profiles.md#Headline   (a file + heading whose text you show copy-ready)
- Done when: you see ...                 (something the user can see, or something Claude can check)
- Check: python scanner/scan.py --post state/test.md   (optional: how Claude verifies)
- Optional: yes                          (may be skipped without asking)
```

## 3. Each step message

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

## 4. Handling replies

- **done**: run the step's Check if it has one (file exists, test command, a page loads). If it
  fails, say what's wrong in one line and how to fix it; don't advance. If it passes, save progress
  and send the next step in the same message. No recap of earlier steps.
- **stuck**: the site may have changed. Look at their screenshot or description, give the new
  clicks, and fix the checklist file so the next run is right.
- **skip**: record it, move on. List skipped steps at the end.
- A field has a character limit / the site asks something the checklist didn't cover: write the
  answer for them right away (from the project's own files), copy-ready.
- **Claude steps**: do them immediately, report in one line, then send the next user step in the
  same message.

## 5. Rules

- The user creates accounts, signs in, enters passwords, phone numbers, ID, bank or card details,
  and accepts terms. Never do those for them, and never ask them to paste a password, token or
  webhook URL into the chat: secrets go straight into the file the step names, saved by them.
- Links: prefer the site's own stable pages (signup, settings). If unsure a link still works, check
  it quickly with a fetch before sending the step.
- Never invent facts about the user (experience, reviews, credentials) in text they'll paste.
- At the end: one short summary (done / skipped / what's still waiting), update the project's
  CLAUDE.md status lines, and note anything learned in the checklist for next time.
