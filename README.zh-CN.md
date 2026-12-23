# continuous-stage-work-skill

[English](README.md) | 简体中文

一个 AI 智能体技能（skill），让多阶段任务连续执行，不再每做一小步就停下来汇报。

阶段是汇报的边界，而不是每个小动作的检查点。智能体会做完一个阶段内的全部工作，在 `progress.md` 中记录进度，只在确实需要用户时才停下。

## 功能

- 把分阶段任务整理成清单，为每个阶段写明完成标准，统一记录在 `progress.md`。
- 用户没有划分阶段时，自行拆成 2 到 5 个合理阶段。
- 进度写进 `progress.md` 而不是聊天消息，低风险的假设边做边记录。
- 遇到失败至少尝试两种不同方法，才视为阻塞。
- 只在缺少关键信息、即将执行不可逆或高风险操作、或确实被阻塞时才停下询问。
- 阶段之间按用户指示行事：一口气做完、每个阶段后暂停，或默认自行判断。
- 最后给出简短总结：已完成、未完成、假设与决定、后续步骤。

## 安装

### Claude Code

```bash
git clone https://github.com/ysnsk111/continuous-stage-work-skill.git
mkdir -p ~/.claude/skills
cp -r continuous-stage-work-skill/skills/continuous-stage-work ~/.claude/skills/
```

如只想在单个项目中使用，请改为复制到该项目的 `.claude/skills/` 目录。

### 其他智能体

将 `skills/continuous-stage-work/SKILL.md` 作为智能体的技能说明使用，或将其内容改写为对应的项目规则格式（例如 `AGENTS.md` 或 `.cursor/rules`）。

## 仓库结构

```text
continuous-stage-work-skill/
├── skills/
│   └── continuous-stage-work/
│       └── SKILL.md
├── CHANGELOG.md
├── LICENSE
├── README.md
└── README.zh-CN.md
```

## 许可证

MIT，详见 [LICENSE](LICENSE)。
