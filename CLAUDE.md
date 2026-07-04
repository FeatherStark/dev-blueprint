# Claude Code Instructions

This repository contains the `dev-blueprint` coding-agent skill.

Read `AGENTS.md` first. It is the canonical agent instruction file for this repository and applies to Claude Code as well.

Key points:

- This is a skill package repository, not an application project.
- The installable skill lives in `skills/dev-blueprint/`.
- Keep `skills/dev-blueprint/SKILL.md`, `skills/dev-blueprint/references/doc-templates.md`, `README.md`, and `README.zh.md` consistent.
- Generated project documents should place `AGENTS.md` at the generated project root and numbered Markdown files under `docs/`.
- Validate skill changes with `quick_validate.py` before publishing.
