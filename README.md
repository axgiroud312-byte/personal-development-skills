# 中文开发技能

这 7 个技能帮你把想法聊清楚、写成能执行的规格，再按需要整理和管理工单。每个技能都能单独使用。已经知道要改什么时，可以直接从对应的任务开始。

在 Codex 中，**6 个技能需要手动点名**，输入 `$` 加技能名即可使用。`design-quality` 可以按任务自动选用，也可以手动调用。

## 三个主入口

假设你想给相册里的照片加一句备注。根据当前进度，选一个入口就能开始。

| 你可以这样说 | 对应技能 | 你会得到什么 |
| --- | --- | --- |
| `$grill-me` 我想记住拍照时发生的事，又不想每次都写日记。 | [grill-me](skills/grill-me/SKILL.md) | 从最近一次想记下的经历聊起，一次问一个关键问题，弄清需要记录什么、什么时候写最顺手。 |
| `$to-spec` 就按刚才定的方案，把照片备注功能写成开发规格。 | [to-spec](skills/to-spec/SKILL.md) | 把已定方案、具体工作、依赖和验收场景写清楚，让没参与讨论的人也能接手。 |
| `$issue` 保存备注后重开照片，文字就没了。帮我记一张工单。 | [issue](skills/issue/SKILL.md) | 开头讲清问题、为什么要改、用户会看到什么变化，接着列出执行内容和验收标准。 |

### 工单划分

**一项完整需求默认一张工单。** 修复照片备注丢失时，界面、存储和回归测试可以写在同一张工单里。大范围更新或重构需要拆分时，每张工单都要说清自己的作用、交付结果和前置条件。

## 界面设计与项目偏好

| 技能 | 什么时候用 | 调用方式 |
| --- | --- | --- |
| [design-quality](skills/design-quality/SKILL.md) | 设计、实现或评审前端界面时，结合产品定位和使用场景打磨视觉与体验，改动界面后实际操作关键流程。 | 按任务选用 |
| [setup-project-skills](skills/setup-project-skills/SKILL.md) | 更新 `AGENTS.md` 中的长期偏好、约束和验收标准，清理过时规则。项目有前端时，在 `design/design.md` 简述当前布局、风格和交互。 | `$setup-project-skills` |

## 表达与写作

| 技能 | 你可以这样说 |
| --- | --- |
| [reframe](skills/reframe/SKILL.md) | `$reframe` 我想让界面有层次，又不喜欢大框套小框。设计师会怎么说？有哪些常见布局？你推荐哪种，为什么？ |
| [sharpen](skills/sharpen/SKILL.md) | `$sharpen` 保留我的目标和语气，补上关键细节，直接给我能复制的提示词。 |

## 安装与更新

准备好 Node.js、npm 和 Git。在终端使用 [Skills CLI](https://github.com/vercel-labs/skills) 为 Codex 全局安装全部技能。

```sh
npx skills@latest add axgiroud312-byte/personal-development-skills --skill '*' --agent codex -g
```

只需要部分技能时，列出要安装的名称。下面的命令只安装规格和工单两个入口。

```sh
npx skills@latest add axgiroud312-byte/personal-development-skills --skill to-spec issue --agent codex -g
```

去掉 `-g` 可以安装到当前项目。重新运行同一条命令可更新所选技能。更新前先核对本地自定义内容。旧版用户可用 `npx skills@latest list -g` 查看已安装项，按需[移除已停用的入口](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-remove)。

## 资料放在哪里

- **规格** 沿用项目现有的规格目录或任务系统。没有约定时可以使用 `docs/specs/<feature>.md`。
- **工单** 优先使用项目已有的任务系统。使用本地文件时可以按 `docs/issues/<feature>/<NN>-<slug>.md` 保存，一张工单一个文件。正文维护一份，关联位置引用它。
- **协作偏好** 可以选用[个人工作指令](templates/personal-AGENTS.md)或[讨论与表达偏好](templates/global-instructions.md)。项目里的 `AGENTS.md` 记录你希望 AI 怎样配合开发。涉及界面改动时，先参照 `design/design.md` 了解现有界面。
- **项目指令示例** [Herdr 本地指引](templates/herdr-AGENTS.local.md)演示怎样按任务查阅长文档。[资源库指引](templates/resource-library-AGENTS.md)演示怎样约定自主操作范围与交付标准。

## 维护与来源

技能正文位于 `skills/<名称>/SKILL.md`。中文显示名、默认提示词和 Codex 调用策略位于同目录的 `agents/openai.yaml`。手动技能设置 `policy.allow_implicit_invocation: false`。`issue` 还在正文文件头保留了 `disable-model-invocation: true`。

维护时遵循[仓库约定](AGENTS.md)。运行 `python3 -X utf8 -B scripts/verify_skill_links.py` 检查技能清单、调用配置和本地链接。实际任务效果需要另行验证。

部分技能参考或改编自 Matt Pocock 的 Skills 与 Lauren Tan 的 pstack。具体来源和许可见[第三方说明](THIRD_PARTY_NOTICES.md)。
