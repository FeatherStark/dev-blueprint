

# Dev Blueprint

An AI coding-agent skill that analyzes a reference GitHub or local project and generates a complete development document set for building a new project from scratch.

Dev Blueprint treats the source project as a reference specimen. It extracts product features, architecture, module boundaries, data models, engineering conventions, and deployment patterns, then turns them into actionable Markdown documents for a new project. The output is designed to be used directly by Codex, Claude Code, OpenCode-style agents, Cursor, and other AI development tools.

**[中文文档](README.zh.md)**

## Compatibility

- Codex / Codex skills
- Claude Code skills and plugin marketplace style installation
- OpenCode-style agents that read repository instructions
- Other coding agents that support the `SKILL.md` skills format

## Quick Install

### npx skills

```bash
npx skills add featherstark/dev-blueprint
```

### Plugin marketplace

```text
/plugin marketplace add featherstark/dev-blueprint
/plugin install dev-blueprint@dev-blueprint
```

### Manual install for Codex

```bash
mkdir -p ~/.codex/skills
cp -R skills/dev-blueprint ~/.codex/skills/dev-blueprint
```

### Manual install for Claude Code

```bash
mkdir -p ~/.claude/skills
cp -R skills/dev-blueprint ~/.claude/skills/dev-blueprint
```

## Install by Chatting With an Agent

You can also ask an AI coding agent to install the skill for you.

### Codex

Open a Codex session and say:

```text
Install the Codex skill from https://github.com/featherstark/dev-blueprint.
The installable skill is located at skills/dev-blueprint.
Install it into ~/.codex/skills/dev-blueprint and validate it after installation.
```

Or in Chinese:

```text
请帮我安装这个 Codex Skill：https://github.com/featherstark/dev-blueprint
可安装的 Skill 目录是 skills/dev-blueprint。
请安装到 ~/.codex/skills/dev-blueprint，并在安装后运行校验。
```

### Claude Code

Open Claude Code in any workspace and say:

```text
Install this skill from https://github.com/featherstark/dev-blueprint.
The skill lives in skills/dev-blueprint.
Copy it to ~/.claude/skills/dev-blueprint.
```

If your Claude Code environment supports plugin marketplace commands, you can also ask:

```text
Add the plugin marketplace repository featherstark/dev-blueprint and install dev-blueprint.
```

### OpenCode-style agents

Ask your agent:

```text
Install the skill from https://github.com/featherstark/dev-blueprint.
Use skills/dev-blueprint as the skill directory.
Install it into the local skills directory used by this agent.
```

Different agents use different local skill directories. If the agent is unsure, ask it to inspect its documentation or configuration and then install `skills/dev-blueprint` into the correct skills path.

## Features

- Analyze a GitHub repository, `owner/repo` shorthand, or local project path.
- Generate a new-project plan from a reference project.
- Support feature retention, feature removal, feature additions, and technology stack replacement.
- Support full-project planning or module-focused planning.
- Generate Chinese Markdown documents by default.
- Generate an `AGENTS.md` file for the generated project so AI coding agents know how to execute the plan.
- Store detailed generated documents under `docs/`.

## Usage

Ask your coding agent:

```text
参考这个项目生成开发计划：https://github.com/example/project
```

You can describe how the new project should differ:

```text
参考 https://github.com/example/project 生成一个新的开发计划。
要求：
- 后端从 Node.js 换成 Go + Gin
- 保留用户登录、项目管理、权限管理
- 去掉在线支付
- 新增团队协作功能
- 输出完整开发文档
```

You can also focus on a specific module:

```text
参考这个项目，只针对任务调度模块生成新项目开发计划：https://github.com/example/project
```

## Generated Output

The skill generates this structure for the new project:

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

`AGENTS.md` is placed at the generated project root. The numbered Markdown files are placed in `docs/`.

`06数据库设计文档.md` is generated only when the new project uses a database.

## Repository Structure

```text
dev-blueprint/
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── skills/
│   └── dev-blueprint/
│       ├── SKILL.md
│       ├── agents/
│       │   └── openai.yaml
│       └── references/
│           ├── analysis-guide.md
│           └── doc-templates.md
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── README.zh.md
├── package.json
└── LICENSE
```

## Development

The skill itself lives in `skills/dev-blueprint/`.

After editing the skill, validate it with:

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/dev-blueprint
```

## License

[MIT](LICENSE)
