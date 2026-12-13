# AGENTS.md

Instructions for AI coding agents and contributors. Details: `README.md`, `CONTRIBUTING.md`, `SKILL.md`.

## Purpose

Bookend is a methodology and Claude Code skill plugin for structured agent memory (morning briefing,
checkpoints, evening wrap) based on `state/current.md`, `memory/` and `MEMORY.md`. The content is
mostly Markdown instructions, not program code.

## Layout

- `SKILL.md` — canonical skill definition
- `skills/`, `commands/` — plugin skill and commands
- `templates/`, `examples/`, `references/` — starter files, examples, patterns
- `.claude-plugin/plugin.json` — plugin manifest

## Checks

```bash
npx --yes markdownlint-cli2 "**/*.md" "#node_modules"
```

CI (`.github/workflows/ci.yml`) runs markdownlint on pull requests and pushes to `master`.
There are no unit tests; test instruction changes by running the skill in Claude Code.

## Rules

- Write unambiguous, imperative, specific instructions.
- Keep the SKILL.md body under 3,000 words; move details to `references/`.
- ATX headers, fenced code blocks with language, relative links.
- Follow `.markdownlint.yml`.

## Pull requests

- Work on a feature branch, open a pull request against `master`, fill in the PR template.
- CI must be green; one approval is required for merge.

## Never

- Commit secrets, API keys or personal data in examples.
