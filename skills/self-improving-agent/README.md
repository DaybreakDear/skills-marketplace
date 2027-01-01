# self-improving-agent

A portable Agent Skill for recording verified, reusable learnings and engineering lessons as short rules in two `AGENTS.md` files. The source is derived from [pskoett/self-improving-agent](https://github.com/pskoett/self-improving-agent) under MIT-0; this edition uses an `AGENTS.md`-based memory workflow.

## Record locations

| Scope | Path | Purpose |
| --- | --- | --- |
| Global | `~/.agents/AGENTS.md` | Cross-project guidance |
| Project | `<project-root>/.agents/AGENTS.md` | Project-specific guidance |

No other memory files or logging hooks are installed. `SKILL.md` describes when and how to record and revalidate rules.

## Install

Follow the [Skills Marketplace installation instructions](../../README.md#安装). For Pi, the package installs this skill with `superpowers`. For another agent, copy or link this entire `skills/self-improving-agent/` directory into that agent's skills root.

Pi advertises the Skill at startup and reads `SKILL.md` when needed. To make the global records available as Pi context, create `~/.agents/AGENTS.md` if necessary and link it from Pi's global context directory:

```bash
mkdir -p ~/.agents ~/.pi/agent
[ -f ~/.agents/AGENTS.md ] || printf '# Global guidance\n' > ~/.agents/AGENTS.md
[ -e ~/.pi/agent/AGENTS.md ] || ln -s ~/.agents/AGENTS.md ~/.pi/agent/AGENTS.md
```

Pi does **not** automatically read `<project-root>/.agents/AGENTS.md`; explicitly read it when needed, or put a pointer in a trusted root `AGENTS.md`. Other agents may use different global context paths; see their own documentation.

## License

MIT-0. See [LICENSE](LICENSE). This repository is maintained separately from the upstream project.
