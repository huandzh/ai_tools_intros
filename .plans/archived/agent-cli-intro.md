# Plan: Agent CLI Intro for Analysts

## Objective

Create a 10-min talk (excl. demo time) introducing agent CLI tools to an **analyst audience unfamiliar with CLI tools**. Deliverable: MD report first, then deck on approval.

## Audience Profile

- Analysts who primarily use GUIs / spreadsheets / BI tools
- No or minimal terminal experience
- Need to understand *why* CLI tools matter for AI-assisted workflows

## Proposed Parts

| # | Part | Est. Time | Notes |
|---|------|-----------|-------|
| 1 | Why you need CLI (demo time) | ~3 min | Live demo showing a GUI-only vs CLI+AI workflow contrast |
| 2 | Familiar with terminal, pick a proper terminal software like Warp | ~2 min | Explain terminal basics, recommend Warp as modern/friendly alternative |
| 3 | Install CLI tools (Claude Code and OpenCode) | ~2 min | Show install steps for both tools, compare briefly |
| 4 | Familiar with CLI tools (demo time continued) | ~3 min | Live demo of Claude Code / OpenCode in action for analyst tasks |

**Total talk: ~10 min** (demo time adds ~5-10 min depending on depth)

## Deliverables

1. **MD report** → `agent_clis/general_clis/agent-cli-intro-for-analysts.md`
   - Full script, speaker notes, demo outlines
2. **HTML deck** (on approval) → `agent_clis/general_clis/agent-cli-intro-for-analysts.html`
   - Using frontend-slides skill

## Content Principles

- **Bilingual**: English in code/CLI examples, Chinese in prose and speaker notes
- Assume zero CLI knowledge — define every term on first use
- Focus on *why* (value proposition) before *how*
- Comparison table: Claude Code vs OpenCode (feature matrix)
- Warp recommendations: split panes, AI cmd search, natural language-to-shell

## Key References

- Claude Code: https://docs.anthropic.com/en/docs/claude-code/overview
- OpenCode: https://opencode.ai
- Warp: https://www.warp.dev

## Workflow (OpenCode agent/cli defaults)

1. Write plan (this file) → `.plans/agent-cli-intro.md`
2. Research & draft MD report → write to `agent_clis/general_clis/`
3. Present MD for review → if OK, proceed
4. Generate HTML deck via OpenCode + frontend-slides skill
