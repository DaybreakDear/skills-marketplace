---
name: superpowers
description: "A complete software development methodology for coding agents, packed as one skill: 31 composable skills covering brainstorming, planning, test-driven development, systematic debugging, code review, and parallel agent dispatch. Use when starting a coding task, shaping a design, writing or executing a plan, fixing a bug, reviewing code, or when you are stuck."
whenToUse: at the start of any software development task—brainstorming, planning, implementing, debugging, reviewing, or when stuck
---

# Superpowers

Superpowers is a complete software development methodology for coding agents, built from a set of composable skills. This package exposes all **31 skills** through a single entry point, so a harness that only scans one level deep (DSH, Codex, Gemini CLI, Copilot CLI, Claude Code, …) discovers exactly one skill: `superpowers`.

## How this package works

- The package root is written as `{root}` below. In DSH/Codex it is `~/.agents/skills/superpowers` and `~/.codex/skills/superpowers`.
- Child skills live at `{root}/skills/<category>/<skill-name>/SKILL.md`. They are package files, **not** independently discoverable skills.
- To use a child skill: pick it from the index, read its **entire** SKILL.md with the Read tool, then follow it exactly.

## The workflow

1. **brainstorming** — before building anything: draw out what is actually wanted and why; agree on small changes in chat, or write a design document for larger work.
2. **using-git-worktrees** — after design approval: create an isolated workspace on a new branch and verify a clean test baseline.
3. **writing-plans** — turn the approved design into bite-sized tasks with exact file paths, code, and verification steps.
4. **subagent-driven-development** or **executing-plans** — execute the plan task by task, either with a fresh subagent per task and a review after each, or inline in the current session with one review at the end.
5. **test-driven-development** — during implementation: RED-GREEN-REFACTOR. Write a failing test, watch it fail, write the minimal code, watch it pass, commit.
6. **requesting-code-review** — between tasks: review against the plan and report issues by severity; critical issues block progress.
7. **finishing-a-development-branch** — when tasks complete: verify tests, choose merge/PR/keep/discard, clean up the worktree.

Check for relevant skills before any task. These workflows are mandatory, not suggestions.

## Skill index

| Skill | Category | Purpose |
| --- | --- | --- |
| `preserving-productive-tensions` | architecture | Recognize when disagreements reveal valuable context, preserve multiple valid approaches instead of forcing p… |
| `brainstorming` | collaboration | Interactive idea refinement using Socratic method to develop fully-formed designs |
| `dispatching-parallel-agents` | collaboration | Use multiple Claude agents to investigate and fix independent problems concurrently |
| `executing-plans` | collaboration | Execute detailed plans in batches with review checkpoints |
| `finishing-a-development-branch` | collaboration | Complete feature development with structured options for merge, PR, or cleanup |
| `receiving-code-review` | collaboration | Receive and act on code review feedback with technical rigor, not performative agreement or blind implementat… |
| `remembering-conversations` | collaboration | Search previous Claude Code conversations for facts, patterns, decisions, and context using semantic or text… |
| `requesting-code-review` | collaboration | Dispatch code-reviewer subagent to review implementation against plan or requirements before proceeding |
| `subagent-driven-development` | collaboration | Execute implementation plan by dispatching fresh subagent for each task, with code review between tasks |
| `using-git-worktrees` | collaboration | Create isolated git worktrees with smart directory selection and safety verification |
| `writing-plans` | collaboration | Create detailed implementation plans with bite-sized tasks for engineers with zero codebase context |
| `defense-in-depth` | debugging | Validate at every layer data passes through to make bugs impossible |
| `root-cause-tracing` | debugging | Systematically trace bugs backward through call stack to find original trigger |
| `systematic-debugging` | debugging | Four-phase debugging framework that ensures root cause investigation before attempting fixes. Never jump to s… |
| `verification-before-completion` | debugging | Run verification commands and confirm output before claiming success |
| `gardening-skills-wiki` | meta | Maintain skills wiki health - check links, naming, cross-references, and coverage |
| `pulling-updates-from-skills-repository` | meta | Sync local skills repository with upstream changes from obra/superpowers-skills |
| `sharing-skills` | meta | Contribute skills back to upstream via branch and PR |
| `testing-skills-with-subagents` | meta | RED-GREEN-REFACTOR for process documentation - baseline without skill, write addressing failures, iterate clo… |
| `writing-skills` | meta | TDD for process documentation - test with subagents before writing, iterate until bulletproof |
| `using-skills` | overview | Skills wiki intro - mandatory workflows, search tool, brainstorming triggers |
| `collision-zone-thinking` | problem-solving | Force unrelated concepts together to discover emergent properties - "What if we treated X like Y?" |
| `inversion-exercise` | problem-solving | Flip core assumptions to reveal hidden constraints and alternative approaches - "what if the opposite were tr… |
| `meta-pattern-recognition` | problem-solving | Spot patterns appearing in 3+ domains to find universal principles |
| `scale-game` | problem-solving | Test at extremes (1000x bigger/smaller, instant/year-long) to expose fundamental truths hidden at normal scal… |
| `simplification-cascades` | problem-solving | Find one insight that eliminates multiple components - "if this is true, we don't need X, Y, or Z" |
| `when-stuck` | problem-solving | Dispatch to the right problem-solving technique based on how you're stuck |
| `tracing-knowledge-lineages` | research | Understand how ideas evolved over time to find old solutions for new problems and avoid repeating past failur… |
| `condition-based-waiting` | testing | Replace arbitrary timeouts with condition polling for reliable async tests |
| `test-driven-development` | testing | Write the test first, watch it fail, write minimal code to pass |
| `testing-anti-patterns` | testing | Never test mock behavior. Never add test-only methods to production classes. Understand dependencies before m… |

## Where to start

- New feature or bug fix → `test-driven-development`, then `systematic-debugging` if needed
- Failure with unknown cause → `systematic-debugging` → `root-cause-tracing` → `when-stuck`
- Vague requirement → `brainstorming` → `writing-plans` → `executing-plans`
- No idea how to proceed → `when-stuck` dispatches to `collision-zone-thinking`, `inversion-exercise`, `scale-game`, …
- Before claiming done → `verification-before-completion` → `requesting-code-review`
- Several independent problems → `dispatching-parallel-agents` / `subagent-driven-development`

## Rules

- Read a child skill in full before acting on it; do not summarize from the index.
- Load one or two relevant skills at a time, not the whole library.
- If a child skill has a checklist, create a todo item for every entry.
- Child skill text uses `{root}` for the package root and `skills/...` for paths relative to it.
