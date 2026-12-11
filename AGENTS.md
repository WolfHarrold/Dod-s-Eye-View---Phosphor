# AGENTS.md: God's Eye View (Phosphor)

This file tells AI coding agents (Claude Code, Codex, Cursor, Copilot, Gemini CLI and others) how to work on this repo. People read README.md. Format: https://agents.md

## Project Overview

Davi's copy (fork) of God's Eye View by Bilawal Sidhu (github.com/bilawalsidhu/gods-eye-view), with Davi's Phosphor look. It is a 3D globe with live public data: aircraft, ships, satellites, earthquakes, traffic and public cameras. Davi runs it on his computer through Pinokio as "gev-dev".

Read `README.md`, `CONTRIBUTING.md`, `TESTING.md`, `DATA_SOURCES.md` and `SECURITY.md` first.

## Build And Test

These are the same checks that CI runs (`.github/workflows/ci.yml`):

1. `npm ci`
2. `npm run doctor`
3. `npm run format:check` (to fix the format, run `npm run format`)
4. `npm run check:boundaries`
5. `npm run layer-token:check -- --base-ref origin/main`
6. `npm test`
7. `npm run build`

- `npm run dev` starts the development server.
- For visual checks, use `TESTING.md` and the `scripts/qa-*.mjs` scripts.

## Repo Rules

- Follow the upstream rules in `CONTRIBUTING.md`. If a change alters runtime behaviour, update `docs/CURRENT-STATE.md` and add a `changelog.d/<pr-number>-<slug>.md` entry. Do not edit `CHANGELOG.md` directly.
- Keep fixes that Davi can send upstream separate from Phosphor look changes.
- API keys go in `.env` only. Copy `.env.example` to make it. Never commit `.env`.
- Do not rename the repo. The name has a typo ("Dod's"). Davi has a saved plan to rename it when the build is finished.
- Upstream keeps agent skills in `.agents/skills/`. Claude Code does not read that folder.

## Rules For Every Agent

- **Owner:** Davi (Wolf Harrold). He is a beginner coder. After each change, explain what you did in short, plain steps.
- **Writing:** Write replies and page text in short, plain ASD-STE100 style (ASD-100). Use Australian spelling and English only. Use Title Case for titles.
- **Access:** Meet WCAG 2.1 AA (HCD-100). Make each page work on a phone first. Keep text contrast at 4.5:1 or more and touch targets at 44 px or more. Keep a visible keyboard focus. Stop animation when the device asks for reduced motion.
- **Facts:** Do not invent facts. If a fact is missing, ask Davi. On a public page, link each fact to its source.
- **Secrets:** Never write an API key, password or token in a file or a commit.
- **Privacy:** Keep home and work separate. Put no Employment Plus data and no personal details in this repo. In screenshots, hide names, emails, IDs and exact times.
- **Scope:** Change only what the task needs. Ask Davi before you delete a file, add a dependency or rename the repo.
- **Commands:** You can run the commands in "Build And Test". Do not run deploy commands.

## Commits And Pull Requests

- Work on a new branch. Open a pull request. Davi reviews and merges it.
- Write a short commit message that says what changed and why.
- Do the checks in "Build And Test" before you commit.

## About This File

- This file is the master set of agent rules for this repo. If a CLAUDE.md file exists, it only imports this file.
- When a rule changes, update this file in the same pull request.
- If a sub-folder needs different rules, add an AGENTS.md file in that folder. The nearest file wins.
