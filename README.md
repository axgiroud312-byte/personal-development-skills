# 中文开发技能

这套技能帮助你推敲想法、记录决定、拆解和执行工单，也能用来做工程取舍、评审界面和防止错误复发。你决定目标和重要取舍，Agent 主动调查与实测事实，在确定的范围内自主处理工程细节。

## 四个主入口

| 你想做什么 | 技能 | 得到什么 |
| --- | --- | --- |
| 推敲想法和关键选择 | [grill-me](skills/grill-me/SKILL.md) | 先测可观测事实，再按决策依赖分轮追问产品取舍并给出建议 |
| 记录会改变结果的取舍 | [to-spec](skills/to-spec/SKILL.md) | 短规格，只补原需求缺的决定和能区分方案的例子 |
| 为实际依赖或交接拆工单 | [to-tickets](skills/to-tickets/SKILL.md) | 接手者知道由谁交付什么、改动边界与验收场景 |
| 按工单冷启动执行 | [run-tickets](skills/run-tickets/SKILL.md) | 按依赖逐票推进，下一票与返修默认开新会话，凭运行证据验收 |

四个入口按需手动调用。需求和预期都清楚时，直接开发；已有拆好的多张工单时，用 `run-tickets` 按序推进。一次调用内已授权的工作连续完成。

- “设置保存后重开就丢了，修一下。” 在当前目录复现、修复，再重开确认。
- “失败后点重放时，流程可能已经更新了。” 若用哪一版仍需选择，用 `grill-me` 讨论；确定后，`to-spec` 把决定补在原需求旁。
- “执行器这周交付，下周另一位同事接定时调度。” 用 `to-tickets` 写清调度方依赖的运行入口，工单引用已有验收场景。

## 工程、设计与项目辅助

| 你想做什么 | 技能 | 得到什么 |
| --- | --- | --- |
| 判断界面效果 | [design-quality](skills/design-quality/SKILL.md) | 用布局表达信息，结合实际页面判断 AI slop |
| 共享数据、调整设计或替换旧逻辑 | [engineering-principles](skills/engineering-principles/SKILL.md) | 按当前改动选用工程原则，确定数据归属、设计取舍或迁移顺序 |
| 处理反复出现的错误 | [correct](skills/correct/SKILL.md) | 查明共同根因，用能抓住旧错的检查验证修正 |
| 让项目找到工作依据 | [setup-project-skills](skills/setup-project-skills/SKILL.md) | 项目 `AGENTS.md` 里的启动与验证（含无运行证据不汇报）、资料位置、系统红线和项目例外 |

`engineering-principles` 与 `design-quality` 可按任务自动选用。三条工程原则集中在一份技能正文，任务匹配时才读取。项目需要提示入口时，在 `AGENTS.md` 中写一行即可。

`$correct` 和 `$setup-project-skills` 由用户手动调用。它们与四个主入口、四个表达与写作技能都设置了 `disable-model-invocation: true` 和 `policy.allow_implicit_invocation: false`，由支持相应配置的客户端控制调用。

按需使用 `setup-project-skills` 记录项目约定，其他技能可直接使用。

设计让布局、分组、对齐与视觉层级清楚表达信息和操作，把文字留给必要内容：

Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining.

[AI slop 清单](skills/design-quality/references/design-quality.md) 保留连续编号的负面设计参考，结合真实渲染页面判断层级、排版破损、状态反馈与 AI slop 问题。

## 表达与写作

以下四项分别译自 pstack 原版，在 Codex 中可用对应的 `$技能名` 手动调用。

| 你想做什么 | 技能 | 得到什么 |
| --- | --- | --- |
| 确认对方怎样理解需求 | [in-your-own-words](skills/in-your-own-words/SKILL.md) | 用自己的话复述用户的目标和要解决的问题 |
| 把任务做得更深入 | [sharpen](skills/sharpen/SKILL.md) | 结合专业做法、一手材料、具体方法和验证依据改写的提示词 |
| 找到专业术语 | [reframe](skills/reframe/SKILL.md) | 有真实来源的术语、相邻领域的用法，以及重新表述的需求 |
| 去掉文字里的 AI 腔 | [unslop](skills/unslop/SKILL.md) | 按原版写作规则改过的文字，保留原意和预期语气 |

## 资料放在哪里

优先沿用项目已有的权威资料与任务入口，每份正文在一个位置维护，其他位置引用。

| 资料 | 位置与用途 |
| --- | --- |
| 项目入口 | `AGENTS.md`：工作原则、技能职责与实际资料位置 |
| Spec | 已有关联 Spec 原位更新。新 Spec 优先使用项目已配置的任务系统，可建立独立的 Spec Issue；未配置远程入口时用 `docs/specs/<slug>.md`。已有 `docs/specs/` 权威来源时继续沿用 |
| 开发 Issue | 远程任务系统；未配置远程入口时用 `docs/issues/<feature>/<NN>-<slug>.md`，一票一文件。记录本票交付的成果、依赖和进展 |

Spec Issue 用于记录方案与决定，开发 Issue 用于执行任务；标签沿用项目已有配置。任务系统已配置但暂时无法访问时，在聊天保留待发布内容并说明实际阻碍。讨论在聊天中交付。

## 工作原则

第一性原理大于一切，遇到问题先查根源。用户的表达、给出的材料和实际代码共同构成判断依据，调查深度随当前问题决定。

常规工程选择在确定的任务范围内自主处理。新事实使原方案无法成立或用户改变目标时，说明影响并修订相关决定与任务，其他明确工作继续。遇到文档与代码不一致时，沿用现有实现的惯例，完成后列出具体差异。

先做能直接验证本次改动的最小检查。检查失败或改动影响其他功能时，再扩大范围。交付或验证确实需要时才构建。

## 安装与更新

本仓库 `main` 分支的 `skills/` 是这些技能的唯一维护基线。技能改动合入后，本地安装从这里同步。

准备好 Node.js/npm、Git 及 npm、GitHub 访问能力，用 [Skills CLI](https://github.com/vercel-labs/skills) 为 Codex 全局安装：

```sh
npx skills@latest add axgiroud312-byte/personal-development-skills --skill '*' --agent codex -g
```

也可以单独安装需要的技能，例如：

```sh
npx skills@latest add axgiroud312-byte/personal-development-skills --skill to-spec --agent codex -g
```

重新运行可更新同一范围；去掉 `-g` 则安装到当前项目。更新前整合安装副本里的自定义修改。其他客户端按实际支持的 Agent 名称调整参数，安装时保留技能自身的参考文件和显示配置。

从本仓库旧版更新时，入口对应为 `grilling` → `grill-me`；`implement`、`implement-spec`、`implement-pr`、`design-ui`、`component-variants`、`explain-work` 已移除。用 [Skills CLI 的移除命令](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-remove) 清理本仓库旧入口，再运行上面的安装命令。全局 Codex 安装对应：

```sh
npx skills@latest remove grilling implement implement-spec implement-pr design-ui component-variants explain-work --agent codex -g
```

项目级安装去掉 `-g`，并将项目 `AGENTS.md` 中的旧入口名称更新为上述新名称。

仓库维护按 [AGENTS.md](AGENTS.md) 执行，结构检查使用 `python -X utf8 -B scripts/verify_skill_links.py`；真实使用效果在实际任务中观察。

前三个主入口参考 [Matt Pocock 的 Skills](https://github.com/mattpocock/skills)。工程原则、重复错误修正和部分验收做法参考 Lauren Tan 的 pstack，来源与许可见 [第三方说明](THIRD_PARTY_NOTICES.md)。
