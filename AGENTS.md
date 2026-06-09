# AGENTS.md — ai_tools_intros

A repo of speaker demo material for **agent/coding tool intro series**.

Each subfolder under `agent_clis/` is one series (e.g. `general_clis/` covers Claude Code vs OpenCode; future series for other tools land in their own subfolders).

## Conventions

- **Bilingual**: English in CLI examples / code blocks, Chinese in prose and deliverables.
- Most material created using OpenCode Free models.
- Content is designed for **speakers** to use alongside live demos.
- No build, test, lint, or typecheck — pure markdown.
- Source docs live in `agent_clis/`. Plan files in `.plans/`.

## Directory Layout

```
agent_clis/         # intro series root
  agent-cli-intro.html            # final deliverable (manually edited)
  workspace/          # source docs, reports, supplementary material
  misc/               # supplementary scripts
.plans/             # implementation plans used during content creation
```

## Creating New Content

See `harness/workflow.md` for the full Plan → Draft → Review → Deck → Deploy pipeline.

1. Write plan in `.plans/<name>.md`.
2. Execute via OpenCode to produce doc in `agent_clis/workspace/`.
3. Move the final deliverable to `agent_clis/` root.
4. Keep docs factual and citation-based (source URLs + fetch timestamps).
5. Archive completed plans via `archive-plan` skill → `.plans/archived/`.

## Workflow Guides

Content creation workflows and reference docs live in `harness/`:

| Doc | Description |
|-----|-------------|
| `harness/workflow.md` | End-to-end Draft → Deck → Deploy pipeline |
| `harness/README.md` | Overview and index |
