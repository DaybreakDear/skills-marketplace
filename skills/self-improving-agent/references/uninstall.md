# Uninstall

1. If installed with `pi install`, use `pi config` to disable only `self-improving-agent`, or run `pi remove git:github.com/DaybreakDear/skills-marketplace` to remove both bundled skills. For a manual installation, remove only this Skill directory or link.
2. `~/.agents/AGENTS.md` and any project's `.agents/AGENTS.md` are your data; keep them unless you explicitly choose to delete them.
3. If you created a Pi global-context symlink exclusively for this Skill, remove the symlink only after confirming no other workflow uses it.
