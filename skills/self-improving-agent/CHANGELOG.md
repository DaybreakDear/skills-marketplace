# Changelog

## 4.2.2

- Project record locations use `<project-root>/.agents/AGENTS.md` (plural `.agents/`) in all scripts and docs; create `.agents/` on first use. Global record location `~/.agents/AGENTS.md` is unchanged.

## 4.2.1

- Keep the portable `AGENTS.md` workflow with a global file and a project file.
- Remove inactive legacy hook, templates, outdated platform-specific paths, and publishing metadata.
- Document Pi installation and global-context loading without assuming other agents use the same discovery rules.

## 4.2.0

- Introduced global `~/.agents/AGENTS.md` and project `<project-root>/.agent/AGENTS.md` as the two record locations.
