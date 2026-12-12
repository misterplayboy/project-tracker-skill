# project-tracker

A portable Agent Skill for tracking project progress in a single `PROJECT_STATUS.md` file.

[中文说明](#中文说明)

## What it does

- Maintains one authoritative `PROJECT_STATUS.md` per project: current plan, phases, next task, open issues, ideas and changelog.
- Enforces the phase flow `[⏳] -> [🔄] -> [✅]` and keeps one active phase at a time.
- Keeps `[📌] 下一步任务` aligned with the active phase.
- Records every issue and idea with a timestamp, and appends a changelog entry after each update.
- Supports manual commands: `/project-tracker init|plan|update|status|add-issue|add-idea`.
- Works when a project has no `PROJECT_STATUS.md` yet: the skill offers a guided initialization.

## Install

### skills CLI (recommended)

```bash
npx skills add misterplayboy/project-tracker-skill --skill project-tracker -g -y
```

### Claude Code plugin marketplace

```text
/plugin marketplace add misterplayboy/project-tracker-skill
/plugin install project-tracker@project-tracker-skill
```

### Manual

Copy `skills/project-tracker/` into `~/.claude/skills/`:

```text
~/.claude/skills/project-tracker/
├── SKILL.md
└── references/
    └── project-status-template.md
```

## Usage

Just describe what happened:

- "记录当前方案：给登录页加短信验证码"
- "当前进度怎么样？"
- "阶段 2 完成了，标记一下"
- "记录一个问题：CI 上偶发超时"
- "我有个想法：把状态文件同步到看板"
- "下一步做什么？"

Or call the skill directly:

```text
/project-tracker status
/project-tracker plan
/project-tracker add-issue <description>
/project-tracker add-idea <description>
```

## PROJECT_STATUS.md

The skill owns a single status file at the project root. A minimal file looks like this:

```markdown
# 项目状态

> 最后更新: 2026-12-12 10:00

## 📋 当前方案: 登录页改造

- [🔄] 阶段1：需求确认
- [📌] 下一步任务: 确认短信服务商
- [⏳] 阶段2：接口联调-未开始

## 🐛 待解决问题

（暂无）

## 💡 想法池

（暂无）

## 📝 更新日志

- 2026-12-12 10:00: 初始化项目状态
```

The full template is in [`skills/project-tracker/references/project-status-template.md`](skills/project-tracker/references/project-status-template.md).

## Compatibility

- Claude Code
- Agent Skills-compatible agents in the skills.sh ecosystem
- `SKILL.md` frontmatter follows the Agent Skills specification: `name`, `description`, `license`, `metadata`

## Repository layout

```text
.
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   └── project-tracker/
│       ├── SKILL.md
│       └── references/
│           └── project-status-template.md
├── CHANGELOG.md
├── LICENSE
└── README.md
```

## Contributing

Issues and pull requests are welcome. Keep the skill focused on one job: maintaining `PROJECT_STATUS.md`. If you change behavior, bump `metadata.version` in `SKILL.md`, update `CHANGELOG.md`, and add or adjust trigger examples.

## License

MIT. See [LICENSE](LICENSE).

---

## 中文说明

这是一个用于项目进度跟踪的 Agent Skill，核心是维护项目根目录下的 `PROJECT_STATUS.md`。

### 安装

```bash
npx skills add misterplayboy/project-tracker-skill --skill project-tracker -g -y
```

Claude Code 插件方式：

```text
/plugin marketplace add misterplayboy/project-tracker-skill
/plugin install project-tracker@project-tracker-skill
```

### 触发方式

直接用自然语言描述即可，例如：

- “记录当前方案：……”
- “当前进度怎么样？”
- “阶段 2 完成了”
- “记录一个问题：……”
- “下一步做什么？”

也支持手动指令：`/project-tracker init|plan|update|status|add-issue|add-idea`。

### 文件结构

- `skills/project-tracker/SKILL.md`：技能定义和完整规则
- `skills/project-tracker/references/project-status-template.md`：状态文件模板

### 维护

修改技能行为后，请同步更新 `SKILL.md` 里的 `metadata.version`、`CHANGELOG.md` 和触发示例。
