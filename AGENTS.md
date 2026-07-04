# Agent Instructions

This repository contains the `dev-blueprint` coding-agent skill.

Use this repository as a skill package project, not as an application project. The installable skill lives in `skills/dev-blueprint/`.

## Repository Layout

- `skills/dev-blueprint/SKILL.md` - Main skill entry, trigger description, workflow, and output rules.
- `skills/dev-blueprint/references/analysis-guide.md` - How to analyze the reference project.
- `skills/dev-blueprint/references/doc-templates.md` - Templates for generated Markdown documents.
- `skills/dev-blueprint/agents/openai.yaml` - Codex UI metadata.
- `.claude-plugin/plugin.json` - Claude-style plugin metadata.
- `.claude-plugin/marketplace.json` - Marketplace metadata.
- `package.json` - Package manifest for skills installers.
- `README.md` and `README.zh.md` - Human-facing documentation.
- `CLAUDE.md` - Claude Code entrypoint; keep it aligned with this file.

## Editing Rules

- Keep the installable skill under `skills/dev-blueprint/`.
- Keep `SKILL.md` concise and procedural.
- Put detailed analysis dimensions and output templates under `skills/dev-blueprint/references/`.
- Keep generated output rules aligned across `SKILL.md`, `references/doc-templates.md`, and both README files.
- Do not commit generated analysis output from test runs.

## Validation

After changing the skill, validate it with:

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/dev-blueprint
```

If the validator path differs on your machine, run the equivalent `quick_validate.py` from the Codex skill-creator system skill.

## Expected Output Contract

When the skill is used, it should create a new project document set with this structure:

```text
{new-project}/
├── AGENTS.md
└── docs/
    ├── 01产品手册.md
    ├── 02开发文档.md
    ├── 03项目架构文档.md
    ├── 04目录结构文档.md
    ├── 05设计规范文档.md
    ├── 06数据库设计文档.md
    ├── 07开发步骤计划文档.md
    ├── 08实施步骤文档.md
    └── 09部署文档.md
```

`AGENTS.md` belongs in the generated project root. The numbered Markdown documents belong in `docs/`.

## Compatibility Notes

- Codex discovers the installable skill through `skills/dev-blueprint/SKILL.md`.
- Codex and OpenCode-style agents can use this `AGENTS.md` as repository guidance.
- Claude Code can use `CLAUDE.md`, which points back to this file.
