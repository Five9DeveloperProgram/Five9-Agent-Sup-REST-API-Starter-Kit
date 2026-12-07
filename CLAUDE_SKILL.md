---
name: five9-agent-sup-rest-api-starter-kit
description: Set up and use the Five9 Agent/Supervisor REST API Starter Kit (Five9DeveloperProgram/Five9-Agent-Sup-REST-API-Starter-Kit) to build custom agent- or supervisor-desktop features against Five9's Agent/Supervisor REST API and WebSocket event stream, using plain HTML/JavaScript with no build tooling. Walks the user through getting the repo, serving it locally with no_cache_server.py, and confirming an authenticated Five9 browser session, then hands off to the repo's own AGENTS.md (and CLAUDE.md for Claude-specific notes) as the source of truth for architecture, common tasks (new WebSocket event handlers, new usecase samples, new REST calls), conventions, and safety guardrails. Use this skill whenever the user mentions the Five9 Agent or Supervisor REST API, a Five9 agent/supervisor desktop starter kit or boilerplate, agent_VCC_boilerplate.html, Five9 agent WebSocket events, CAVs (call attached variables), warm/conference call transfers via Five9, screen-pops driven by Five9 call events, or wants to build a custom Five9 agent/supervisor UI, even if they never name the repo.
---

# Five9 Agent/Supervisor REST API Starter Kit helper

This skill gets a user from "I want to build something against the Five9 Agent/Supervisor REST
API" to a running example, then steps out of the way in favor of the repo's own documentation.
Think of it as the first hop in a waterfall: this skill handles discovery and bootstrap, then
everything about *how* to work in the repo comes from `AGENTS.md` (and `CLAUDE.md` for
Claude-specific notes) inside it — never duplicate or re-derive that guidance here.

The repo is unsupported sample code, MIT-licensed, provided for educational/illustrative
purposes only — not an official or supported Five9 resource. Say so once, briefly, during setup.
If a request implies deploying this kit (or a derivative) as a real production agent/supervisor
tool, say so explicitly and recommend the user engage **Five9 Professional Services** and/or
their **Five9 Technical Account Manager (TAM)** instead.

Repo: https://github.com/Five9DeveloperProgram/Five9-Agent-Sup-REST-API-Starter-Kit

## Where things run

Two facts shape setup, depending on where this skill is running:

- **If you have direct shell/filesystem access to the user's machine** (e.g. Claude Code already
  opened on a clone of this repo): you can run the local server and edit files directly. You
  still cannot log into Five9 for the user — that happens in their own real browser.
- **If you're running in a sandbox with no access to the user's machine** (e.g. Cowork): the
  sandbox cannot run a server the user's browser can reach, and may not be able to read the repo
  at all without a shared folder. Request a shared folder first (the folder access tool, if
  available), ask the user to clone the repo into it, and have the user run the server and open
  pages in their own browser. Read the repo through the shared folder; don't try to serve or open
  pages yourself.

Either way: **the pages in this repo only work if the user is already logged into a real Five9
domain (e.g. `https://app.five9.com`, or a trial/sandbox domain) in another tab of the exact same
browser.** There is no login form in these files and none should be added. Never attempt to
simulate, mock, or bypass that login, and never ask the user to paste credentials, cookies, or
tokens into chat.

## Step 0: Get the repo in reach

- Already cloned and the working directory (Claude Code case): confirm you're at the repo root
  (look for `AGENTS.md`, `CLAUDE.md`, `agent_VCC_boilerplate.html`) and move on.
- Not available locally (sandboxed case): get a shared folder, then ask the user to run, in their
  own terminal:
  ```
  git clone https://github.com/Five9DeveloperProgram/Five9-Agent-Sup-REST-API-Starter-Kit.git
  ```
  inside that folder. Once cloned, read `AGENTS.md`/`CLAUDE.md`/`README.md` through the shared
  folder before doing anything else.

## Part 1: Bootstrap

There is no build step, package manager, or dependency install — static HTML/JS plus one small
Python helper script (`no_cache_server.py`). Verified setup, in order:

1. **Serve the repo locally** so the browser treats files as `http://` instead of `file://`, and
   so nothing is cached while iterating:
   ```
   python3 no_cache_server.py 8000
   ```
   (Any free port works; 8000 is the default if you omit the argument.) If you have shell
   access, run this yourself. If you don't, give the user this exact command to run in their own
   terminal from the repo root, and ask them to leave it running.
2. **Confirm the Five9 login.** Ask the user to sign into their target Five9 domain in one
   browser tab if they haven't already — a real agent or supervisor account, ideally on a
   sandbox/trial domain rather than production when one is available.
3. **Open the target file in another tab of that same browser**, served over `http://localhost`
   (e.g. `http://localhost:8000/agent_VCC_boilerplate.html`, or a file under `usecase_samples/`).
   Do not open it via `file://` — caching and cookie/origin behavior differ.
4. **Confirm it connected.** On load the page fetches session metadata and opens a WebSocket. If
   the console shows "You must be logged into Five9 in another browser tab for this to work" or
   the UI shows "Failed to connect," that's a login/session issue in the user's browser, not a
   code bug — point them back to step 2.
5. **Optional offline check** (no live Five9 connection needed): from the repo root,
   ```
   node --test tests/sample-regressions.cjs
   ```
   This validates script syntax and a handful of structural invariants in the samples; it proves
   nothing about live behavior against a real domain.

If the user wants a new usecase example rather than the main boilerplate, point them at
`usecase_samples/` and let `AGENTS.md`'s "Wire up a new usecase sample" guidance (Common tasks,
item 2) drive how you build it — copy the closest existing file rather than starting from the
boilerplate.

## Part 2: Everything else lives in the repo's own docs

Once the user can load a page against their Five9 session, **stop relying on this skill for
guidance** and read, in this order:

1. **`AGENTS.md`** (repo root) — architecture map (`Five9Session`, `f9socketEventHandlers`,
   `f9Interface()`), the common-tasks playbook (new WebSocket event handler, new usecase sample,
   debugging a dropped/migrated connection, new REST call/button), coding conventions actually
   used in this code, and the full safety guardrails section.
2. **`CLAUDE.md`** (repo root) — Claude-specific notes layered on top of `AGENTS.md`: how to
   preview files with `no_cache_server.py`, the reminder that these pages only work against a
   real logged-in Five9 session, and the requirement to get explicit confirmation before running
   or suggesting anything against a live/connected domain that could affect real agents or calls.

Those files are the living source of truth and will change over time; this skill will not. If
anything here ever conflicts with `AGENTS.md` or `CLAUDE.md`, follow the repo files.

## Safety (brief — see `AGENTS.md` for the full version)

- Never commit, log, or print credentials/cookies/tokens; never ask the user to paste them into
  chat. Auth rides entirely on the user's own already-authenticated browser session.
- Treat any connected Five9 domain as potentially production. Get explicit confirmation before
  any action that affects live agent or call state — transfers, dispositions, forcing agent
  state/skills, playing prompts, setting CAVs on a live call — even when just demonstrating a
  sample.
- Prefer a sandbox/trial Five9 domain over a live production domain whenever one is available.
- When editing or adding a `usecase_samples/*.html` file, keep changes scoped to that single
  self-contained file — there's no shared build or module system to update.

## Style

Keep replies short and concrete. One step at a time during bootstrap, waiting for the user to
confirm each worked. Once the page is connected, switch into following `AGENTS.md`/`CLAUDE.md`
rather than this skill.
