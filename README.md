# Skills Marketplace

面向多种 Agent 的 Skill 索引与源码仓库。`superpowers` 和 `self-improving-agent` 的源码、许可证及说明维护在 [`skills/`](skills/)；第三方条目只收录在 [`skills.json`](skills.json)，不随本仓库安装。

| Skill | 简介 | 适用 Agent | 来源 |
| --- | --- | --- | --- |
| [superpowers](skills/superpowers/) | 软件开发工作流与子技能集合 | Pi、DSH、Codex、Claude Code 等（部分子技能可能依赖特定环境） | 本仓库（MIT） |
| [self-improving-agent](skills/self-improving-agent/) | 将已验证的经验记录到全局或项目级 `AGENTS.md` | Pi、DSH 及其他支持 Agent Skills / AGENTS.md 的工具（读取规则因工具而异） | 本仓库（MIT-0） |
| [ponytail](https://github.com/DietrichGebert/ponytail) | 最小完整改动开发模式及审查、审计、债务追踪技能集 | Pi、Claude Code、Codex、OpenCode 等（可经插件包或独立 `SKILL.md` 安装） | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) | 分轮确认需求边界、关键行为和验收条件，不写项目文件 | Claude Code；Pi 需适配 | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) |

`grill-me` 的上游入口依赖 [`grilling`](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling)。在 Pi 中可将访谈正文放入独立的 `grill-me/SKILL.md`，保留 `name: grill-me` 和 `disable-model-invocation: true`，用 `/skill:grill-me` 手动调用；仅复制上游入口不会加载访谈正文。

## 安装

### Pi

```bash
pi install git:github.com/DaybreakDear/skills-marketplace
```

此包只安装 `superpowers` 和 `self-improving-agent`。在已打开的 Pi 中运行 `/reload`，再用 `/skill:superpowers` 或 `/skill:self-improving-agent` 调用。如果此前通过旧仓库手工安装，请先备份并将旧副本移出 Pi 的 Skill 搜索路径，避免同名冲突。`ponytail` 和 `grill-me` 请参照上游说明。

### 其他 Agent

将本仓库克隆到 Skill 搜索路径之外。把所需的 `skills/<id>/` 整个目录复制或链接到宿主的 Skill 目录下，保留原目录名和所有子目录。用链接安装时，更新只需在仓库中执行 `git pull`；用复制安装时，拉取后再同步所需目录。

## 收录规范

- `skills.json` 为机器可读目录；`id` 唯一，`source` 指向源码目录或上游链接，`agents` 列出已知可用的宿主，`visibility` 标明公开可安装或暂需授权。
- `agents` 不是兼容性保证；请检查对应 README。未验证的宿主不应填写。
- 新增条目时补充来源、简短描述、适用 Agent 和许可证，并运行 `node scripts/validate.mjs`。不要提交本机配置、会话、密钥或运行产物。

[插件索引：agent-plugins](https://github.com/DaybreakDear/agent-plugins)
