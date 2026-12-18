# crisp-stack-skills

简体中文 | [English](README.en.md)

**四个给 AI 助手用的技能包，专治"AI 干活很快，但干完才发现方向错了"。**

现在很多 AI 工具（Claude Code、Cursor、Codex CLI、WorkBuddy 等）支持一种叫 Skill 的东西。它就是一个 Markdown 文件，AI 在合适的时候自己打开读，然后照着做。这个仓库里有四个这样的文件，每个堵一种最常见的翻车场景。它们不是程序，没有脚本和依赖，也不会改你的电脑设置。

## 目录

- [四个技能包各管什么](#四个技能包各管什么)
- [我该用哪个](#我该用哪个)
- [怎么装](#怎么装)
- [怎么用](#怎么用)
- [一个完整的例子](#一个完整的例子)
- [常见问题](#常见问题)
- [许可证](#许可证)

## 四个技能包各管什么

| 技能包 | 它治什么毛病 | 用大白话说 |
|---|---|---|
| `crisp-anti-drift` | AI 理解错了任务，还埋头做完了 | 开工前，让 AI 用自己的话复述它要做的事、它猜了什么、它不做什么，然后停下等你说"开工"。问的这一轮它不碰任何文件。 |
| `crisp-deepen` | 你知道想要什么，但说不出来 | 你只有一句话，AI 按这行的专家视角补上 5 到 9 个你没想到的决定，给你 5 到 9 个能把这些决定说清楚的词，再把你的原话改写成一份专业需求。 |
| `crisp-reverse-interview` | 你说不清标准，但看到结果就知道对不对 | AI 一次只问你一个问题，通常 4 到 5 个（最多 7 个），问的都是你靠回忆就能答的（比如"上一次让你觉得不对的那版长什么样"）。问完给你一张 3 到 7 行的验收清单，你点头才开工。 |
| `crisp-moonshot-goal` | 第一版还行，但你想让它好十倍，而且不想只听一句"改好了" | 先定尺子再改。改之前锁死指标和基线，改完报实测数字（拿到 3 倍就说 3 倍），附三条按翻车概率排序的反例，第一条专门打自己的脸。 |

## 我该用哪个

先问自己一个问题：现在卡住你的是什么？

| 卡住你的东西 | 用这个 | 你可以这样说 |
|---|---|---|
| 不确定 AI 听懂没有 | `crisp-anti-drift` | "先别着急执行，说说你打算怎么做" |
| 缺词，不知道怎么描述 | `crisp-deepen` | "我不知道怎么说，你帮我把需求说专业" |
| 缺标准，说得出好坏但说不出规则 | `crisp-reverse-interview` | "你先问我，一次问一个" |
| 已经有第一版，要大幅提升还要证据 | `crisp-moonshot-goal` | "别光说改好了，给我证据" |

前三个在开工前用，按"缺的东西在哪"三选一：缺的是"我对需求的理解"用 `crisp-anti-drift`，缺的是"这一行的词"用 `crisp-deepen`，缺的是"你脑子里那套标准"用 `crisp-reverse-interview`。第四个在有了第一版之后用。

## 怎么装

### 方法一：装进 AI 工具的 skills 目录（推荐）

第一步，下载这个仓库：

```bash
git clone https://github.com/justcrisp/crisp-stack-skills.git
```

第二步，把 `skills/` 里的四个文件夹复制到你的 AI 工具读取 skills 的目录：

```bash
# Claude Code（个人级，所有项目都能用）
mkdir -p ~/.claude/skills && cp -r crisp-stack-skills/skills/* ~/.claude/skills/

# Claude Code（只在这个项目里用）
mkdir -p .claude/skills && cp -r crisp-stack-skills/skills/* .claude/skills/

# Cursor
mkdir -p ~/.cursor/skills && cp -r crisp-stack-skills/skills/* ~/.cursor/skills/

# Codex CLI
mkdir -p ~/.codex/skills && cp -r crisp-stack-skills/skills/* ~/.codex/skills/

# WorkBuddy
mkdir -p ~/.workbuddy-ai/skills && cp -r crisp-stack-skills/skills/* ~/.workbuddy-ai/skills/
```

不知道你的工具读哪个目录？在它的设置里搜 "skills"，或者直接问它："我的 skills 目录在哪？" Cursor 的部分版本也读取 `.agents/skills/`，如果 `~/.cursor/skills/` 没生效，把文件夹放到那里。

第三步，验证装好了。在对话里说一句"先别着急执行，说说你打算怎么做"。AI 如果开始复述目标并停下来等你确认，就说明装上了。

### 方法二：不装，直接让它读

把 `skills/crisp-anti-drift/SKILL.md` 整个文件贴进对话框，或者放进项目的规则文件（`CLAUDE.md`、`AGENTS.md`、`.cursorrules` 等），然后说"按这个规则来"。适合临时用一次。

## 怎么用

装好以后有两种触发方式。

**说出触发词。** 每个技能包开头的 `description` 里都写了中英文触发词，AI 会自己判断该不该用。常用说法：

| 技能包 | 中文触发词 | 英文触发词 |
|---|---|---|
| `crisp-anti-drift` | 先别着急执行、复述目标、确认后再动手、你理解我的意思吗 | restate the goal before starting, anti-drift |
| `crisp-deepen` | 我词穷、我不知道怎么说、专家会怎么做、有什么我没想到的 | I lack the vocabulary, deepen my request |
| `crisp-reverse-interview` | 我脑子有点乱、你先问我、每次只问一个问题、什么算不合格 | interview me, ask me one question at a time |
| `crisp-moonshot-goal` | 不要小修小补、给我证据、列三个反例、怎么证明有效 | prove it works, show me the failure modes |

**直接点名。** 如果你的工具支持 `/技能名`，直接打 `/crisp-anti-drift`。不支持就直说："用 crisp-deepen 这个技能帮我处理下面这句话：……"

## 一个完整的例子

你说：

> 帮我把这个脚本改成能批量跑，明天要用。

没装技能的 AI 通常会直接开始改代码。装了 `crisp-anti-drift` 的 AI 会先回你一段话，然后停下：

> 目标：明天你能自己把手上那批文件跑完，不用守着终端一个个敲。
> 问题：现在一次只能喂一个路径，你有几十个要过，手动跑不完。
> 步骤：① 先只读，把脚本真正吃什么样的输入写清楚（不改代码）；② 加一个目录参数和循环，单文件用法不变；③ 拿两个真实文件跑一遍，把输出贴给你看，你点头再往下。
> 假设：大约几十个文件、格式一致；"明天要用"是要真跑完，不是演示。
> 不做：不动解析逻辑，不加并行。
> 确认，或者指出哪条假设不对，我重排。

这时你只要做两件事之一：回"开工"，或者改一行，比如"不是几十个，是三千个，而且格式不统一"。哪种都比等它改完才发现方向错了便宜。

## 常见问题

**中文能用吗？**
能。四个技能包里都自带中英文模板。你用中文说，AI 就用中文回。

**会不会拖慢我？**
`crisp-anti-drift` 会多一轮确认，这是故意的。改个错别字、调个文案这种小事别用它，技能里也写明了什么时候不该触发。

**它会改我的代码或电脑设置吗？**
不会。技能包只是 Markdown 说明书。四个里只有 `crisp-anti-drift` 被明确规定为只读，问的那一轮一个文件都不碰。

**四个都要装吗？**
不用。装你用得上的就行，互相之间不依赖。只装一个的话，建议先装 `crisp-anti-drift`，它最通用。

**只能在 Claude Code 里用吗？**
不是。任何能读 `SKILL.md` 的 AI 工具都能用，包括 Claude Code、Cursor、Codex CLI、WorkBuddy 等。不支持 skills 的工具用方法二。

**这些技能是谁写的？**
`justcrisp`。每个技能包都在 `SKILL.md` 头部标了版本号和 MIT 许可证。

## 许可证

MIT。随便用、随便改、商用也行，保留版权声明即可。见 [LICENSE](LICENSE)。
