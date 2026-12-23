# continuous-stage-work-skill

English | [简体中文](README.zh-CN.md)

An agent skill for running multi-stage tasks continuously, without stopping to report after every small step.

Stages are reporting boundaries, not checkpoints for every small action. The agent finishes the work in a stage, tracks progress in `progress.md`, and only stops when it genuinely needs the user.

## What it does

- Turns a staged task into a checklist with a definition of done for each stage, kept in `progress.md`.
- Splits unstaged tasks into 2 to 5 logical stages on its own.
- Keeps progress updates in `progress.md` instead of chat, and records low-risk assumptions as it goes.
- Tries at least two approaches before treating a failure as a blocker.
- Stops only for missing essential information, irreversible or risky actions, or a real blocker.
- Follows the user's instruction between stages: run everything in one go, pause after each stage, or use judgment by default.
- Ends with a short final report: done, not done, assumptions, next.

## Install

### Claude Code

```bash
git clone https://github.com/ysnsk111/continuous-stage-work-skill.git
mkdir -p ~/.claude/skills
cp -r continuous-stage-work-skill/skills/continuous-stage-work ~/.claude/skills/
```

For project-only use, copy the skill into the project's `.claude/skills/` directory instead.

### Other agents

Use `skills/continuous-stage-work/SKILL.md` as the skill instructions for your agent, or adapt its contents to the agent's project-rules format (for example, `AGENTS.md` or `.cursor/rules`).

## Repository layout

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

## License

MIT. See [LICENSE](LICENSE).
