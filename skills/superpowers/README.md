# superpowers (single-skill package)

A repack of [obra/superpowers](https://github.com/obra/superpowers) as **one** agent skill.
The original repository ships 31 skills that most harnesses would register as 31 separate entries; this package keeps the whole library behind a single discoverable skill named `superpowers`, with every child skill preserved under `skills/`.

## Why one skill

Most harnesses only scan one level under a skills directory (`<skills-root>/<name>/SKILL.md`) and ignore nested `SKILL.md` files. Packing the library as `superpowers/SKILL.md` + `superpowers/skills/<category>/<skill>/SKILL.md` means:

- The skill list stays clean: one entry instead of 31.
- DSH, Codex CLI, Gemini CLI, GitHub Copilot CLI and Claude Code all discover it through the same single-level convention.
- Child skills remain complete, with their categories and supporting scripts intact.

## Install

Follow the [Skills Marketplace installation instructions](../../README.md#安装). For Pi, the package installs this skill with `self-improving-agent`. For another agent, copy or link this entire `skills/superpowers/` directory into that agent's skills root as `superpowers`.

## Usage

1. Load the `superpowers` skill.
2. Pick 1–2 child skills from the index in `SKILL.md`.
3. Read that child's `SKILL.md` in full, then follow it.

Child paths are relative to the package root, e.g. `skills/testing/test-driven-development/SKILL.md`.

## Layout

```text
superpowers/
├─ SKILL.md
├─ README.md
├─ LICENSE
└─ skills/
   ├─ architecture/      1 skill
   ├─ collaboration/    10 skills
   ├─ debugging/         4 skills
   ├─ meta/              5 skills
   ├─ problem-solving/   6 skills
   ├─ research/          1 skill
   ├─ testing/           3 skills
   └─ using-skills/      overview + helper scripts
```

## Credits

Derived from [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent, MIT licensed. This repository only changes the packaging (single-skill layout, English entry point, path rewrites); the skill content belongs to the upstream project. See [LICENSE](LICENSE).
