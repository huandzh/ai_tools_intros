# Workflow: Draft → Deck → Deploy

End-to-end content creation pipeline for this repo. Covers the full lifecycle from planning a talk to publishing on GitHub Pages.

```
  [Plan] ──→ [Draft MD] ──→ [Review] ──→ [Generate Deck] ──→ [Deploy to /docs]
```

---

## Phase 1 — Plan

Write an implementation plan in `.plans/<name>.md` covering objective, deliverables, audience, and key references.

- Use `local-plan` skill to scaffold
- Use `>` markers for human review comments, resolved via `discuss-plan` skill
- Track review iterations in `-comment-log.md`
- Archive completed plans to `.plans/archived/` via `archive-plan` skill

## Phase 2 — Draft (Markdown source)

Execute the plan via OpenCode to produce a Markdown document.

- Output to `intros/<series>/workspace/<name>.md`
- Source docs are factual, citation-based (URLs + fetch timestamps)
- Bilingual: English in CLI/code blocks, Chinese in prose

## Phase 3 — Review & Revise

Iterate on the MD draft until approved.

- Human marks comments with `>` in the plan file
- AI addresses each, appends `>(close)` when resolved
- Changes recorded in `*-comment-log.md`

## Phase 4 — Generate Deck (HTML slides)

Convert approved MD to a browser-ready HTML presentation.

- Use `frontend-slides` skill: single-file HTML, zero external deps
- Constraints: `100vh` slides, `scroll-snap-type: y mandatory`, clamp-based sizing
- Style: typically "vintage editorial" (cream bg, Fraunces + Work Sans)
- Final deck lands at `intros/<series>/<name>.html`

```
intros/<series>/
  <name>.html              # final deck (manually polished)
  workspace/<name>.md      # source doc
```

## Phase 5 — Deploy to GitHub Pages

Add the deck to the static site under `docs/`.

1. Generate style previews for `docs/index.html` via `frontend-slides` skill
2. Human picks a style
3. Write `docs/index.html` — landing page with deck list / links
4. Write `docs/404.html` — matching 404 page
5. Copy deck → `docs/decks/<name>.html`
6. Push → GitHub Pages serves from `docs/`

```
docs/
  index.html               # landing page
  404.html                 # matching 404
  decks/<name>.html        # deployed deck copy
```

---

## File Map

| Stage | Path | Description |
|-------|------|-------------|
| Plan | `.plans/<name>.md` | Implementation plan |
| Archived Plan | `.plans/archived/<name>.md` | Completed/outdated plans |
| Draft | `intros/<series>/workspace/<name>.md` | Source doc |
| Deck | `intros/<series>/<name>.html` | Final HTML slides |
| Deploy | `docs/index.html` | Landing page |
| Deploy | `docs/decks/<name>.html` | Deployed deck copy |

## References

- `AGENTS.md` — repo conventions
- `intros/<series>/workspace/` — source doc examples (e.g. `intros/agent_clis/workspace/`)
- `intros/<series>/<name>.html` — final deck examples (e.g. `intros/agent_clis/agent-cli-intro.html`)
- `docs/` — deployed site example
- `.opencode/skills/frontend-slides/` — slide generation skill
- `harness/` — workflow guides (this folder)
