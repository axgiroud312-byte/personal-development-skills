# 中文开发技能

这 11 个技能帮你把想法聊清楚、写成能执行的规格，再按需要管理工单、开发和交付。每个技能都能单独使用。已经知道要改什么时，可以直接从对应的任务开始。

在 Codex 中，**9 个技能需要手动点名**，输入 `$` 加技能名即可使用。`engineering-principles` 和 `design-quality` 可以按任务自动选用，也可以手动调用。

## 四个主入口

假设你想给相册里的照片加一句备注。根据当前进度，选一个入口就能开始。

| 你可以这样说 | 对应技能 | 你会得到什么 |
| --- | --- | --- |
| `$grill-me` 我想记住拍照时发生的事，又不想每次都写日记。 | [grill-me](skills/grill-me/SKILL.md) | 从最近一次想记下的经历聊起，弄清需要记录什么、什么时候写最顺手。 |
| `$to-spec` 就按刚才定的方案，把照片备注功能写成开发规格。 | [to-spec](skills/to-spec/SKILL.md) | 定稿前完成必要的调查与规划，写清已定方案、具体工作、依赖和能复测的验收标准。 |
| `$issue` 保存备注后重开照片，文字就没了。帮我记一张工单。 | [issue](skills/issue/SKILL.md) | 开头讲清问题、为什么要改、用户会看到什么变化，接着列出执行内容和验收标准。 |
| `$pr` 修复这张工单，提交并创建 PR，等我审查。 | [pr](skills/pr/SKILL.md) | 实际修改、验证、提交并创建合并请求，附上改动说明、证据和风险。按你的要求停在待审查状态。 |

### 工单与 PR

**一项完整需求默认一张工单。** 修复照片备注丢失时，界面、存储和回归测试可以写在同一张工单里。大范围更新或重构需要拆分时，每张工单都要说清自己的作用、交付结果和前置条件。

**交付到哪一步由你决定。** 可以让 `$pr` 接手已有分支、跟进审查意见，也可以明确授权它在验收通过后合并。合并后还要核对目标分支的实际结果。

## 工程、设计与项目辅助

| 技能 | 什么时候用 | 调用方式 |
| --- | --- | --- |
| [engineering-principles](skills/engineering-principles/SKILL.md) | 多个地方在改同一份数据，想理清谁负责保存、新旧实现如何交接、旧数据如何兼容。 | 按任务选用 |
| [design-quality](skills/design-quality/SKILL.md) | 设计或检查界面，避免主次不清、层层套框、重复说明和窄屏下无法操作。 | 按任务选用 |
| [correct](skills/correct/SKILL.md) | 同类问题反复出现，找出共同根因，用原来的操作对照修复前后的结果。 | `$correct` |
| [setup-project-skills](skills/setup-project-skills/SKILL.md) | 核实项目怎么运行、怎么验证，把资料位置和协作约定写进项目的 `AGENTS.md`。 | `$setup-project-skills` |

## 表达与写作

| 技能 | 你可以这样说 |
| --- | --- |
| [in-your-own-words](skills/in-your-own-words/SKILL.md) | `$in-your-own-words` 用你自己的话说说我想做什么，哪些细节是你推测的？ |
| [reframe](skills/reframe/SKILL.md) | `$reframe` 我说的“这几张图看着像一套”，设计师通常会怎么表达？ |
| [sharpen](skills/sharpen/SKILL.md) | `$sharpen` 保留我的目标和语气，把这段话改成可以直接用的提示词。 |

## 安装与更新

准备好 Node.js、npm 和 Git。在终端使用 [Skills CLI](https://github.com/vercel-labs/skills) 为 Codex 全局安装全部技能。

```sh
npx skills@latest add axgiroud312-byte/personal-development-skills --skill '*' --agent codex -g
```

只需要部分技能时，列出要安装的名称。下面的命令只安装工单和 PR 两个入口。

```sh
npx skills@latest add axgiroud312-byte/personal-development-skills --skill issue pr --agent codex -g
```

去掉 `-g` 可以安装到当前项目。重新运行同一条命令可更新所选技能。更新前先核对本地自定义内容。旧版用户可用 `npx skills@latest list -g` 查看已安装项，按需[移除已停用的入口](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-remove)。

## 资料放在哪里

- **规格** 沿用项目现有的规格目录或任务系统。没有约定时可以使用 `docs/specs/<feature>.md`。
- **工单** 优先使用项目已有的任务系统。使用本地文件时可以按 `docs/issues/<feature>/<NN>-<slug>.md` 保存，一张工单一个文件。正文维护一份，关联位置引用它。
- **协作偏好** 可以选用[全局指令模板](templates/global-instructions.md)。项目各自的启动方式、验证入口和特殊约定写在项目的 `AGENTS.md`。

## 维护与来源

技能正文位于 `skills/<名称>/SKILL.md`。中文显示名、默认提示词和 Codex 调用策略位于同目录的 `agents/openai.yaml`。手动技能设置 `policy.allow_implicit_invocation: false`。`issue` 和 `pr` 还在正文文件头保留了 `disable-model-invocation: true`。

维护时遵循[仓库约定](AGENTS.md)。运行 `python3 -X utf8 -B scripts/verify_skill_links.py` 检查技能清单、调用配置和本地链接。实际任务效果需要另行验证。

部分技能参考或改编自 Matt Pocock 的 Skills 与 Lauren Tan 的 pstack。具体来源和许可见[第三方说明](THIRD_PARTY_NOTICES.md)。
