# 中文开发技能

想法还模糊时，可以从一个例子聊起。需求已经清楚时，直接动手。这里有 12 个可以独立使用的技能，其中 10 个由你手动调用，界面设计和工程取舍两项也可以按任务自动选用。

[全局指令](templates/global-instructions.md) · [安装与更新](#安装与更新) · [三份提示词指南对照与回归场景](docs/prompting.md)

## 从你现在想说的那句话开始

假设你说“我想把生活记下来，可相册和日记都差点意思”。看你接下来想弄清什么，任选一个入口就好。

| 你可以这样说 | 它会怎样帮你 |
| --- | --- |
| `$grill-me` 我自己也没想好，陪我聊聊。 | 从“最近一次觉得差点意思，是什么时候？”聊起，找出你真正想留住的东西。 |
| `$in-your-own-words` 你听懂我的意思了吗？ | 假如你说起一次聚餐，它会试着复述“你想留住的，可能是让大家笑了半天的那句话”。你能直接指出哪里听偏了。 |
| `$reframe` 这种想法有没有更准确的说法？ | 帮你找合适的词，解释相近说法的差别，示范怎样讲给别人听。 |
| `$sharpen` 我想让 AI 帮我出主意，这段话怎么说更好？ | 结合你在意的细节写成能直接用的提示词，保留还想探索的空间。 |
| `$to-spec` 我想好了，就在照片旁记一句话。帮我写清楚。 | 写成能核对的例子，比如“下个月再翻到这张合照，我还能看到当时记下的那句玩笑”。 |

在 Codex 里用 `$技能名`，在 Claude Code 里用 `/技能名`。选最贴近当前目标的一项即可。只要讨论、草稿或评审时，说明这一点，后面的开发和发布由你决定。

## 四个主入口

| 想完成什么 | 技能 | 交付结果 |
| --- | --- | --- |
| 想法还没成形，或需要推敲方案 | [grill-me](skills/grill-me/SKILL.md) | 从具体经历找出关键选择，说明得失和建议，整理成能说给别人听的话 |
| 要把决定留给接手的人 | [to-spec](skills/to-spec/SKILL.md) | 写清关键行为和一个能区分方案的验收场景，复用已有需求 |
| 有依赖、分工或阶段性交付 | [to-tickets](skills/to-tickets/SKILL.md) | 说明每张工单交付什么、谁能接着做、怎么验收 |
| 已有工单，要逐项实现 | [run-tickets](skills/run-tickets/SKILL.md) | 按依赖实现，实测后回写。下一票和返修默认用新会话接续 |

“设置保存后重开就丢了，修一下。” 可以直接复现、修复、再重开确认。即使涉及三个模块，一个人能连贯做完时也无需按模块拆票。

“失败后点重放时，流程可能已经更新了。” 可以先商量按哪一版重放，确定后再写入原需求。若执行器和定时调度由两队接力，先交付指定版本的执行入口，再从调度入口验证整条流程。等待执行器时，可以继续其他独立工作。

## 工程、设计与项目辅助

| 想完成什么 | 技能 | 交付结果 |
| --- | --- | --- |
| 说清一个页面为什么好用或别扭 | [design-quality](skills/design-quality/SKILL.md) | 结合真实画面解释层级、观感、排版和反馈。按需查 [32 项常见设计问题](skills/design-quality/references/design-quality.md) |
| 选择状态归属或迁移办法 | [engineering-principles](skills/engineering-principles/SKILL.md) | 用眼前的功能解释不同改法对现有调用、旧数据和维护的影响 |
| 避免同类问题反复出现 | [correct](skills/correct/SKILL.md) | 查明哪些故障同源，用同一操作对照修复前后 |
| 让新同事知道项目怎么上手 | [setup-project-skills](skills/setup-project-skills/SKILL.md) | 在项目 `AGENTS.md` 记录真实命令、预期结果、资料位置和项目特有约定 |

## 表达与写作

| 想完成什么 | 技能 | 交付结果 |
| --- | --- | --- |
| 确认对方有没有听懂 | [in-your-own-words](skills/in-your-own-words/SKILL.md) | 复述目标和具体变化，已定要求与猜想分开 |
| 让任务提示词更好执行 | [sharpen](skills/sharpen/SKILL.md) | 保留范围和格式，补上原始材料、判断方法和验收依据 |
| 给现象找到准确名称 | [reframe](skills/reframe/SKILL.md) | 核实专业术语的出处，用白话解释差异并重述原意 |
| 删掉套话和 AI 腔 | [unslop](skills/unslop/SKILL.md) | 交付保留事实、口吻和承诺分寸的正文。需要时按[原编号](skills/unslop/references/style-rules.md)复查 |

## 全局指令与项目资料

[全局指令模板](templates/global-instructions.md)约定怎样理解问题、独立判断、处理阻碍和交付结果。按需合并到已有个人配置，安装技能不会自动替换全局指令。仓库根的 [AGENTS.md](AGENTS.md) 只用于维护这套技能。

| 资料 | 维护位置 |
| --- | --- |
| 个人偏好 | [Codex](https://developers.openai.com/codex/guides/agents-md/) 默认用 `~/.codex/AGENTS.md`，设置 `CODEX_HOME` 或使用 `AGENTS.override.md` 时以实际生效文件为准。[Claude Code](https://code.claude.com/docs/en/memory) 用 `~/.claude/CLAUDE.md` |
| 项目约定 | 项目自己的 `AGENTS.md`，写运行方式、验收入口、资料和不可破坏的限制 |
| 需求与决定 | 已有规格原位更新。需要新建时优先使用项目任务系统，可建规格工单。没有约定入口时用 `docs/specs/<slug>.md` |
| 开发工单与进度 | 沿用已有任务系统、标签和依赖关系。无远程入口时用 `docs/issues/<feature>/<NN>-<slug>.md`，一票一文件 |

每份正文在一处维护，其他地方引用。远端暂不可用时，先在对话里保留待发布内容，说明哪些还没有写入。

## 安装与更新

本仓库 `main` 分支的 `skills/` 是这些技能的唯一维护基线。技能改动合入后，本地安装从这里同步。

准备好 Node.js、npm 和 Git，确认能访问 npm 与 GitHub。下面的 [Skills CLI](https://github.com/vercel-labs/skills) 命令为 Codex 全局安装全部技能。

```sh
npx skills@latest add axgiroud312-byte/personal-development-skills --skill '*' --agent codex -g
```

若只需要记录需求，可以单独安装 `to-spec`。

```sh
npx skills@latest add axgiroud312-byte/personal-development-skills --skill to-spec --agent codex -g
```

重新运行可更新同一范围。去掉 `-g` 则安装到当前项目。更新前先整合安装副本里的自定义修改。其他客户端按实际支持的名称调整 `--agent` 参数，保留技能内的参考文件和显示配置。

旧版 `grilling` 已更名为 `grill-me`。如仍装有本仓库的旧入口，先核对来源和本地修改，只在下面的[移除命令](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-remove)中保留需要清理的名称。清理后再执行安装命令。

```sh
npx skills@latest remove grilling implement implement-spec implement-pr design-ui component-variants explain-work --agent codex -g
```

项目级安装去掉 `-g`，并更新项目 `AGENTS.md` 中指向旧入口的引用。

## 维护与来源

按[仓库约定](AGENTS.md)修改。用 `python3 -X utf8 -B scripts/verify_skill_links.py` 核对入口、调用策略和本地引用，再按[回归场景](docs/prompting.md#回归场景)检查具体任务的结果。

前三个主入口参考 [Matt Pocock 的 Skills](https://github.com/mattpocock/skills)。部分工程与验收做法、四个表达与写作技能参考 Lauren Tan 的 pstack。来源与许可见[第三方说明](THIRD_PARTY_NOTICES.md)。
