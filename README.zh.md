# Dev Blueprint Skill

`dev-blueprint` 是一个用于生成已有项目的开发文档生成 Skill。它会分析一个 GitHub 项目或本地代码库，把参考项目的产品功能、技术架构、目录组织、数据模型和部署方式提炼出来，再生成一套用于从零开发新项目的 Markdown 文档。

这个 Skill 的目标不是修改原项目，而是把原项目当作参考标本，反推出一套可执行的开发计划。生成的文档可以直接交给 Codex、Claude Code、Cursor 等 AI 开发工具继续实现。

## 能力

- 分析 GitHub 仓库或本地项目。
- 支持从参考项目生成新项目开发方案。
- 支持功能保留、功能裁剪、功能新增和技术栈替换。
- 支持只针对部分模块生成开发计划。
- 输出中文 Markdown 文档。
- 生成 `AGENTS.md`，用于指导 AI 开发工具按文档实施开发。
- 将详细开发文档放入 `docs/` 目录，便于作为新项目的工程文档直接使用。

## 适用场景

- 想参考一个开源项目，从零开发一个类似的新项目。
- 想把一个 GitHub 项目拆解成产品手册、架构文档和开发计划。
- 想让 AI 开发工具根据完整文档继续编码实现。
- 想保留参考项目的部分功能，同时替换技术栈或新增能力。
- 想针对某个大型项目的特定模块生成开发方案。

## 安装

推荐使用 skills 安装器：

```bash
npx skills add featherstark/dev-blueprint
```

也可以手动安装到 Codex：

```bash
mkdir -p ~/.codex/skills
cp -R skills/dev-blueprint ~/.codex/skills/dev-blueprint
```

手动安装到 Claude Code：

```bash
mkdir -p ~/.claude/skills
cp -R skills/dev-blueprint ~/.claude/skills/dev-blueprint
```

安装后重启对应工具，或开启一个新的会话，让 Skill 被重新发现。

## 智能体工具支持

本仓库按多智能体工具使用习惯整理：

- **Codex**：通过 `skills/dev-blueprint/SKILL.md` 识别和触发 Skill；通过 `AGENTS.md` 获取仓库级维护指引。
- **OpenCode**：可读取 `AGENTS.md` 作为仓库级开发指引。
- **Claude Code**：可读取 `CLAUDE.md`；该文件会指向 `AGENTS.md`，确保规则一致。
- **Cursor / 其他 AI IDE**：可直接阅读 `README.md`、`AGENTS.md` 和 `skills/dev-blueprint/SKILL.md` 理解仓库用途。

## 使用方式

在 Codex 中输入类似请求：

```text
参考这个项目生成开发计划：https://github.com/example/project
```

也可以说明你想要的新项目差异：

```text
参考 https://github.com/example/project 生成一个新的开发计划。
要求：
- 后端从 Node.js 换成 Go + Gin
- 保留用户登录、项目管理、权限管理
- 去掉在线支付
- 新增团队协作功能
- 输出完整开发文档
```

如果你只想分析部分模块，也可以这样说：

```text
参考这个项目，只针对任务调度模块生成新项目开发计划：https://github.com/example/project
```

## 工作流程

Skill 会按以下步骤工作：

1. 获取参考项目：支持 GitHub URL、`org/repo` 或本地路径。
2. 确认新项目范围：明确保留、删除、新增的功能，以及是否替换技术栈。
3. 分析参考项目：识别功能模块、架构模式、数据流、数据模型、部署方式和工程约定。
4. 映射为新项目方案：把参考项目的实现思路转化为新项目的产品定义、架构设计和开发计划。
5. 生成文档：输出 `AGENTS.md` 和 `docs/` 下的一组 Markdown 文档。

## 输出结构

默认输出结构如下：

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

其中：

- `AGENTS.md` 位于新项目根目录，用于指导 AI 开发工具读取和执行文档。
- `docs/01产品手册.md` 定义新项目的产品形态、用户工作流和功能边界。
- `docs/02开发文档.md` 定义新项目的技术栈、核心模块和开发环境。
- `docs/03项目架构文档.md` 定义系统架构、分层设计和关键技术决策。
- `docs/04目录结构文档.md` 定义目录树、文件命名和文件放置规则。
- `docs/05设计规范文档.md` 定义编码规范、API 规范、前端规范和数据库规范。
- `docs/06数据库设计文档.md` 在新项目使用数据库时生成，定义表结构、索引、关系和初始化数据。
- `docs/07开发步骤计划文档.md` 拆解功能点、开发阶段、依赖关系和里程碑。
- `docs/08实施步骤文档.md` 提供文件级操作步骤，供 AI 开发工具逐步执行。
- `docs/09部署文档.md` 定义本地部署、Docker 部署、CI/CD 和运维检查方式。

## Skill 结构

```text
dev-blueprint/
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── README.zh.md
├── package.json
├── LICENSE
└── skills/
    └── dev-blueprint/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── analysis-guide.md
            └── doc-templates.md
```

- `.claude-plugin/`：Claude 风格插件元数据。
- `AGENTS.md`：Codex、OpenCode 等智能体工具的仓库级维护指引。
- `CLAUDE.md`：Claude Code 入口，指向 `AGENTS.md` 的统一规则。
- `README.md` / `README.zh.md`：面向 GitHub 用户的英文/中文项目说明。
- `package.json`：skills 安装器使用的包清单。
- `skills/dev-blueprint/SKILL.md`：Skill 入口，定义触发条件、工作流程和输出规则。
- `skills/dev-blueprint/agents/openai.yaml`：Codex UI 元数据。
- `skills/dev-blueprint/references/analysis-guide.md`：参考项目分析指南。
- `skills/dev-blueprint/references/doc-templates.md`：输出文档模板。

## 设计原则

- 参考项目只作为分析来源，最终文档描述的是新项目。
- 优先基于源码、README、配置文件和部署文件做判断。
- 明确区分保留功能、新增功能、调整功能和排除功能。
- 文档需要足够具体，能指导 AI 开发工具继续实现代码。
- 默认中文输出，技术术语保留英文。

## 注意事项

- 分析远程 GitHub 仓库时，Codex 可能需要网络访问权限。
- 如果参考项目很大，Skill 会优先分析核心模块和用户指定模块。
- 如果用户未说明新项目与参考项目的差异，Skill 会先询问功能范围和技术栈偏好。
- `06数据库设计文档.md` 只在新项目需要数据库时生成。

## License

[MIT](LICENSE)
