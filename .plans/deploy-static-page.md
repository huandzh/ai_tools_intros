# Plan: Deploy Static Page via GitHub Pages

## Objective

> github pages should under docs/ folder, plan layout accordingly >(close)

Create a GitHub Pages static site under `docs/` (standard Pages source folder) that hosts the existing `agent-cli-intro.html` deck as a browsable landing page. The landing page style will be chosen from 8 previews.

## Deliverables

> create preview for 8 styles for index.html using /frontend-slides skill, and let me choose >(close)

| File | Description |
|------|-------------|
| `docs/index.html` | Landing page with deck embed link, style chosen from preview |
| `docs/404.html` | Matching 404 page in same style |
| `docs/decks/agent-cli-intro.html` | Copy of current final deck |

Site root = `docs/` → GitHub Pages serves from the `/docs` folder at repository root.

## Style Reference

The existing deck (`agent_clis/agent-cli-intro.html`) uses a "vintage editorial" style:
- Fraunces (display) + Work Sans (body) via Google Fonts
- Cream background `#f5f3ee`, warm accent `#e8d4c0`
- Responsive clamp-based sizing
- Minimalist, muted text hierarchy

The landing page style is **TBD** — to be chosen from 8 previews generated in step 2. The "frontend-slides skill" produces single-file, custom-CSS pages with no framework dependencies; the landing pages will follow the same approach.

## Workflow (OpenCode agent/cli defaults)

1. Write plan → `.plans/deploy-static-page.md`
2. Generate 8 style previews for `index.html` using `/frontend-slides` skill → let human choose one
3. Apply chosen style to landing page (single-file approach)
4. Write `docs/index.html` — centered landing card with deck title, description, link
5. Write `docs/404.html` — same wrapper, friendly message + link back home
6. Copy `agent-cli-intro.html` → `docs/decks/`
7. Edit `index.html` to reference `decks/agent-cli-intro.html`
8. Review and finalize
