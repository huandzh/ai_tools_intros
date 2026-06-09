# Plan: Install OpenCode — Supplement Deck & Publication

## Objective

Create a supplement deck (HTML slides) for **installing OpenCode on Windows**, plus publish it to the static site under `docs/`. Content sourced from `.temp\安装Opencode.md`.

## Deliverables

| File | Description |
|------|-------------|
| `agent_clis/workspace/install-opencode.md` | Source markdown (expanded from `.temp\安装Opencode.md`) |
| `agent_clis/install-opencode.html` | Final deck (HTML slides) |
| `docs/decks/install-opencode.html` | Deployed deck copy |
| `docs/index.html` | Updated landing page with new deck link |

## Content Structure (from source)

Source covers 3 steps:
1. Install prerequisites — winget, Node.js (admin PowerShell)
2. Install OpenCode — `npm i -g opencode-ai@latest`
3. Run OpenCode — `cd` to work dir, `opencode`

Expand for deck format: title, context, each step as 1-2 slides, tips, summary.

## Workflow

1. Write plan → `.plans/install-opencode-deck.md`
2. Draft MD → `agent_clis/workspace/install-opencode.md`
3. Generate deck via `frontend-slides` skill → `agent_clis/install-opencode.html`
4. Copy deck → `docs/decks/install-opencode.html`
5. Update `docs/index.html` — add new deck card
