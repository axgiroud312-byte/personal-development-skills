# 中文开发技能

有个想法，哪怕只说得出“这里差了点感觉”，也能开始聊。这些技能可以帮你弄清自己在意什么，找到合适的说法，把想法讲给别人听。需要动手时，也可以把谈好的需求做出来，再一起看结果。

## 从你现在想说的那句话开始

假设你说“我想把生活记下来，可相册和日记都差点意思”。看你接下来想弄清什么，任选一个入口就好。

| 你可以这样说 | 它会怎样帮你 |
| --- | --- |
| `$grill-me` 我自己也没想好，陪我聊聊。 | 从“最近一次觉得差点意思，是什么时候？”聊起，找出你真正想留住的东西。 |
| `$in-your-own-words` 你听懂我的意思了吗？ | 假如你说起一次聚餐，它会试着复述“你想留住的，可能是让大家笑了半天的那句话”。你能直接指出哪里听偏了。 |
| `$reframe` 这种想法有没有更准确的说法？ | 帮你找合适的词，解释相近说法的差别，示范怎样讲给别人听。 |
| `$sharpen` 我想让 AI 帮我出主意，这段话怎么说更好？ | 结合你在意的细节写成能直接用的提示词，保留还想探索的空间。 |
| `$to-spec` 我想好了，就在照片旁记一句话。帮我写清楚。 | 写成能核对的例子，比如“下个月再翻到这张合照，我还能看到当时记下的那句玩笑”。 |

这些例子也可以换成一次学习经历、一张海报或一个开发计划。想让平时的对话也沿用这种习惯，可以选用[全局指令](templates/global-instructions.md)。

## 四个主入口

| 你想做什么 | 技能 | 得到什么 |
| --- | --- | --- |
| 把想法聊清楚 | [grill-me](skills/grill-me/SKILL.md) | 从经历或方案聊起，发现自己在意的事，比较选择，整理成自己的话 |
| 把想法写成需求 | [to-spec](skills/to-spec/SKILL.md) | 简短的需求说明和能看出做得对不对的例子 |
| 把需求拆成任务 | [to-tickets](skills/to-tickets/SKILL.md) | 说清每一步的成果、谁能接着做、怎样检查结果 |
| 按工单把事情做完 | [run-tickets](skills/run-tickets/SKILL.md) | 实现并验证每项需求，记录实测结果。下一张工单与返修默认开新会话 |

四个入口按需手动调用。需求和预期都清楚时，可以直接开发。已有工单时，可以直接用 `run-tickets`。

- “设置保存后重开就丢了，修一下。” 在当前目录复现、修复，再重开确认。
- “失败后点重放时，流程可能已经更新了。” 可以用 `grill-me` 讨论该用哪一版，确定后用 `to-spec` 把决定补到原需求里。
- “执行器这周交付，下周另一位同事接定时调度。” 用 `to-tickets` 写清调度方依赖的运行入口，工单引用已有验收场景。

## 工单与 PR

这两个技能都由你手动调用。可以单独使用，也可以把工单号交给 `$pr` 接着做。

| 你可以这样说 | 技能 | 得到什么 |
| --- | --- | --- |
| `$issue` 照片备注保存后重开就丢了，帮我记一张工单。 | [issue](skills/issue/SKILL.md) | 先用几句话说清遇到了什么问题、为什么要改和预期效果，再列执行步骤和验收标准。一个完整功能、需求或独立缺陷默认一张工单。 |
| `$pr` 修复这张工单，提交并创建 PR，等我审查。 | [pr](skills/pr/SKILL.md) | 实际开发、验证和提交，写清改动、证据和风险。明确授权合并时，继续跟进检查和审查意见，合并后核实目标分支。 |

## 工程、设计与项目辅助

| 你想做什么 | 技能 | 得到什么 |
| --- | --- | --- |
| 了解前端界面中必须避免的设计 | [design-quality](skills/design-quality/SKILL.md) | 避免分区模糊、卡片嵌套、圆角不统一、主次不分、文案重复、窄屏遮挡和交互失效等问题 |
| 想清楚代码怎么改 | [engineering-principles](skills/engineering-principles/SKILL.md) | 了解不同做法会怎样影响现有功能、旧数据和后续修改 |
| 处理反复出现的错误 | [correct](skills/correct/SKILL.md) | 查明共同根因，用能抓住旧错的检查验证修正 |
| 写清项目怎么上手 | [setup-project-skills](skills/setup-project-skills/SKILL.md) | 在项目 `AGENTS.md` 里记下怎么运行、怎么检查结果、资料在哪和哪些约定要遵守 |

`engineering-principles` 与 `design-quality` 可按任务自动选用。三条工程原则集中在一份技能正文，任务匹配时才读取。项目需要提示入口时，在 `AGENTS.md` 中写一行即可。

`$correct` 和 `$setup-project-skills` 由用户手动调用。它们与四个主入口、工单与 PR、四个表达与写作技能都设置了 `disable-model-invocation: true` 和 `policy.allow_implicit_invocation: false`，由支持相应配置的客户端控制调用。

按需使用 `setup-project-skills` 记录项目约定，其他技能可直接使用。

## 表达与写作

以下四项在 pstack 中文翻译基础上改编。在 Codex 中用对应的 `$技能名` 手动调用。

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

以下命令只安装工单与 PR 两个入口。

```sh
npx skills@latest add axgiroud312-byte/personal-development-skills --skill issue pr --agent codex -g
```

重新运行可更新同一范围；去掉 `-g` 则安装到当前项目。更新前整合安装副本里的自定义修改。其他客户端按实际支持的 Agent 名称调整参数，安装时保留技能自身的参考文件和显示配置。

从本仓库旧版更新时，入口对应为 `grilling` → `grill-me`；`implement`、`implement-spec`、`implement-pr`、`design-ui`、`component-variants`、`explain-work` 已移除。用 [Skills CLI 的移除命令](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-remove) 清理本仓库旧入口，再运行上面的安装命令。全局 Codex 安装对应：

```sh
npx skills@latest remove grilling implement implement-spec implement-pr design-ui component-variants explain-work --agent codex -g
```

项目级安装去掉 `-g`，并将项目 `AGENTS.md` 中的旧入口名称更新为上述新名称。

仓库维护按 [AGENTS.md](AGENTS.md) 执行，结构检查使用 `python -X utf8 -B scripts/verify_skill_links.py`；真实使用效果在实际任务中观察。

前三个主入口参考 [Matt Pocock 的 Skills](https://github.com/mattpocock/skills)。工程原则、重复错误修正和部分验收做法参考 Lauren Tan 的 pstack，来源与许可见 [第三方说明](THIRD_PARTY_NOTICES.md)。
