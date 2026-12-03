# 我的 Codex 技能

本仓库同步我装在 `~/.agents/skills` 和 `~/.codex/skills` 下的用户技能。各目录包含 `SKILL.md` 和技能所需的参考资料、脚本及示例。

## 用户技能

| 技能 | 用途 | 来源 |
| --- | --- | --- |
| [`babeldoc-trans`](babeldoc-trans/SKILL.md) | 保留版式的 PDF 论文中译 | [Thoryn-Y/skills-warehouse](https://github.com/Thoryn-Y/skills-warehouse/tree/main/babeldoc-trans) |
| [`find-skills`](find-skills/SKILL.md) | 查找和安装技能 | [vercel-labs/skills](https://github.com/vercel-labs/skills/tree/281623211e5a315d8c60dc08bf5cd911c1d8fd46/skills/find-skills) |
| [`horizon`](horizon/SKILL.md) | 配置和运行 Horizon 新闻简报 | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) |
| [`nsh`](nsh/SKILL.md) | 开发和测试 Native Shell 应用 | [longbridge/nsh](https://github.com/longbridge/nsh/tree/bc02b4ec1569d81bc5aec66f2730d65ad2d31190/skills/nsh) |
| [`nsh-design-guides`](nsh-design-guides/SKILL.md) | Native Shell 界面与交互设计 | [longbridge/nsh](https://github.com/longbridge/nsh/tree/bc02b4ec1569d81bc5aec66f2730d65ad2d31190/skills/nsh-design-guides) |
| [`rex`](rex/SKILL.md) | 通过 Rex CLI 管理会话和终端 | `rex skill setup` |

### Supervisor Skills

科研方法和工作流来自 [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)。沿用[上游许可](Supervisor-Skills/LICENSE)及 [Draw.io 重建技能的许可](Supervisor-Skills/drawio-reconstruction/LICENSE)。

- [`benchmark-paper-template`](Supervisor-Skills/benchmark-paper-template/SKILL.md)
- [`deep-research`](Supervisor-Skills/deep-research/SKILL.md)
- [`drawio-reconstruction`](Supervisor-Skills/drawio-reconstruction/SKILL.md)
- [`figure-designer`](Supervisor-Skills/figure-designer/SKILL.md)
- [`idea-evaluator`](Supervisor-Skills/idea-evaluator/SKILL.md)
- [`intro-drafter`](Supervisor-Skills/intro-drafter/SKILL.md)
- [`paper-polish`](Supervisor-Skills/paper-polish/SKILL.md)
- [`paper-writer`](Supervisor-Skills/paper-writer/SKILL.md)
- [`pre-submission-reviewer`](Supervisor-Skills/pre-submission-reviewer/SKILL.md)
- [`rebuttal-guidance`](Supervisor-Skills/rebuttal-guidance/SKILL.md)
- [`tech-paper-template`](Supervisor-Skills/tech-paper-template/SKILL.md)
- [`vibe-research-workflow`](Supervisor-Skills/vibe-research-workflow/SKILL.md)

## pstack

pstack 是单独安装的 Codex 工作流插件。`poteto-mode` 根据任务调用相应的工作流，例如用 `architect` 拟定实现方案，用 `interrogate` 审查改动。

通过 `pstack-claude` 插件市场安装。 [上游安装说明](https://github.com/michael-denyer/pstack-claude#one-harness-at-a-time)
