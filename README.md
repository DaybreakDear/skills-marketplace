# Skills Marketplace

面向多种 Agent 的 Skill **索引仓库**。这里只收录元数据与上游链接，不复制 Skill 源码；新增 Skill 时在 [`skills.json`](skills.json) 增加一条记录。Skill 的版本、许可证和安装方法以上游仓库为准。

> 这不是 Pi 可直接 `pi install` 的资源包：索引不会自动安装 Skill，请按对应条目的上游说明安装。安装第三方 Skill 前请检查其脚本及权限要求。

| Skill | 简介 | 适用 Agent | 来源 |
| --- | --- | --- | --- |
| [superpowers](https://github.com/DaybreakDear/superpowers) | 软件开发工作流与子技能集合 | Pi、DSH、Codex、Claude Code 等（部分子技能可能依赖特定环境） | [DaybreakDear/superpowers](https://github.com/DaybreakDear/superpowers) |
| [self-improving-agent](https://github.com/DaybreakDear/self-improving-agent) | 将已验证的经验记录到全局或项目级 `AGENTS.md` | Pi、DSH 及其他支持 Agent Skills / AGENTS.md 的工具（读取规则因工具而异） | [DaybreakDear/self-improving-agent](https://github.com/DaybreakDear/self-improving-agent) |
| [ponytail](https://github.com/DietrichGebert/ponytail) | 最小完整改动开发模式及审查、审计、债务追踪技能集 | Pi、Claude Code、Codex、OpenCode 等（可经插件包或独立 `SKILL.md` 安装） | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) | 分轮确认需求边界、关键行为和验收条件，不写项目文件 | Claude Code；Pi 需适配 | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) |

`grill-me` 的上游入口依赖 [`grilling`](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling)。在 Pi 中可将访谈正文放入独立的 `grill-me/SKILL.md`，保留 `name: grill-me` 和 `disable-model-invocation: true`，用 `/skill:grill-me` 手动调用；仅复制上游入口不会加载访谈正文。

## 收录规范

- `skills.json` 为机器可读目录；`id` 唯一，`source` 指向原始仓库，`agents` 列出已知可用的宿主，`visibility` 标明公开可安装或暂需授权。
- `agents` 不是兼容性保证；请检查上游 README。未验证的宿主不应填写。
- 不要提交本机 Skill 副本、配置、会话、密钥或运行产物；只在上游仓库维护代码和更新。
- 贡献新条目：补充上游链接、简短描述、适用 Agent 和许可证，并运行 `node scripts/validate.mjs`。

Pi 中安装 Skill 后，可用 `/skill:<name>` 显式调用；允许自动选择与否由该 Skill 的 `SKILL.md` frontmatter 控制。索引本身不修改 Pi 配置。

[插件索引：agent-plugins](https://github.com/DaybreakDear/agent-plugins)
