---
name: crisp-deepen
description: "Borrow an expert's brain when the user lacks the vocabulary to describe what they want. Before doing any work, return three things: (1) the decisions a top practitioner in this field would treat as decisions, which the user did not know to ask about; (2) the 5–9 precise terms that make those decisions speakable, each with a plain-language gloss and the sentence it unlocks; (3) the request rewritten as an expert-grade instruction, diffable against the user's original words, with insertions marked and the expensive forks left explicitly open. Deepening must be load-bearing — every item changes what gets built or it gets cut. Use when someone says they don't know how to describe it, or their request is one sentence with a big noun in it. Triggers: 我词穷, 我不知道怎么说, 说不太清楚, 我不懂这个行业, 帮我把需求说专业, 专家会怎么做, 有什么我没想到的, 外行怎么提需求, 把这句话变成需求, 深化需求, deepen my request, I lack the vocabulary, what would an expert ask."
version: "1.0.0"
license: MIT
---

# Deepen

One line: **the user's request is not wrong — it is under-determined. Find which holes are load-bearing, name them, then commit.**

The failure this skill exists to prevent, first form: the request arrives as one sentence, it is buildable as written, and it gets built. Three weeks later the deliverable is competent and answers a question nobody was asking. The user did not mis-speak. They described the part of the job they had words for, and the words they lacked were the part that mattered.

Second form, more seductive: the agent *does* deepen, and produces expertise theater. Six jargon terms, a "consider your users" list, a rewrite twice as long that adds scope the user never wanted and quietly swaps their goal for a more prestigious one. The user feels helped. Nothing about the work changed. This is worse than the first failure, because it consumes the user's trust in the very move that would have helped them.

So there is one design constraint on everything below: **every line must be load-bearing.** If deleting an item would not change what gets built, it was decoration — cut it before the user has to.

## 1. The three moves, and why none of them works alone

| Move | What it does | Fails alone as |
|---|---|---|
| **Widen** (§3) | surfaces the decisions the user didn't know were decisions | a list of scary things; the user is paralyzed, not equipped |
| **Name** (§4) | supplies the vocabulary that makes those decisions sayable | a jargon dump; sounds expert, changes nothing |
| **Commit** (§5) | rewrites the request so each hole is filled or explicitly left open | the original sentence with synonyms — a receipt, not a spec |

Widen → Name → Commit, in that order. Naming before widening gives terms with nothing to attach to. Committing before either gives a confident rewrite of a request you never actually examined.

## 2. When it fires, and when it must not

**Fire when:**

- The user says it themselves: 「我缺乏专业词汇」「我不知道该怎么说」「我不懂这行」.
- The request is **one sentence with a large noun** — 「做个品牌」「搞个系统」「办个活动」「写个方案」. The noun is doing the work that twenty decisions should be doing.
- The user is **outside their own domain** but commissioning work inside it (a founder specifying a pricing page, an engineer specifying a contract).
- The request names a **deliverable but no decision** — you can picture the artifact and cannot picture a single fork in it.
- The cost of building the wrong thing is high: money, a launch date, a hire, anything public.

**Do not fire when:**

- The user knows the domain and already gave specifics. Deepening a precise request is condescension, and it reads as one.
- The user **has** the criteria and has simply never said them out loud. That is not a vocabulary gap, and asking is the correct move there — `crisp-reverse-interview` does it one question at a time. The tell: your question keeps coming back as 「反正就是要好」.
- It is a lookup, an explanation, or a question. Nothing is being built.
- The task is small and reversible. Three minutes of deepening for a ten-minute fix is a bad trade — the ceremony costs more than the error.
- You already deepened this request in this conversation. Do not re-open it; the forks were answered.
- The user said 「别问了，直接做」. Do it — and put the three most load-bearing assumptions as the first three lines of the deliverable (§6).

## 3. Step 0 — anchor the expert, pick the binding discipline

**Pick the sub-discipline where this work actually fails, not the umbrella.** 「做个落地页」 is not a question for 网页设计; it is a question for 转化文案 + 首屏信息层级. Umbrella disciplines answer generically by construction — a generalist's answer is the average of every case, which is no case.

**Declare the persona with an experience base**, once, in one line: 「以做过 40 个 B2B 定价页的增长负责人身份回答」. The specificity is not decoration — it forces the answers to be specific, because a vague answer becomes visibly wrong against a concrete persona.

**Test:** if the same answer would come from any persona in the field, the anchor is too loose. Re-anchor, don't pad.

**If the request could be two different domains**, name the runner-up and the one fact that would flip it:

> 我按「电商增长」回答；如果你其实是想做品牌资产而不是卖货，答案会完全不同 —— 决定性的问题是：你要的是复购率，还是溢价能力？

Do not answer for both. Two half-answers are worse than one anchored answer plus a named fork.

**One honesty clause, once, then never again:** this is a synthesis of the field's consensus, not a quotation from a person. Say it in a subordinate clause and move on. Over-hedging is its own kind of theater.

## 4. Step 1 — Widen: the decisions they didn't know were decisions

**Format: 5–9 items, one line each.**

```
① <决策名> — 为什么它是决策：<一句话> · 选错的代价：<一句话，最好带数字或一类具体损失>
```

**Three generators, so the list is not a horoscope:**

1. **Where practitioners disagree with each other.** Disagreement is the fingerprint of a real fork. Where everyone agrees, you have a checklist item, not an unknown unknown.
2. **What the field measures.** A discipline's metrics are a map of what it believes can go wrong. If the field tracks 破损率, then breakage is a decision, and the user probably never thought about it.
3. **What artifacts the field insists on before starting.** A shot list, a load test, a term sheet, a wireframe — each artifact exists because someone got burned without it. Name the artifact, and the decision behind it becomes visible.

**Cut test — an item survives only if all three pass:**

- It names a **concrete decision** (not "consider performance", but "set a latency budget; it decides whether you cache at all").
- It names **what getting it wrong costs** (a number, a rework, a class of users lost, a legal exposure).
- It is **plausibly new** to this user. If they obviously know it, it is filler that dilutes the six items that matter.

**Ban list — true of everything, therefore says nothing:** 明确目标 / 了解你的用户 / 注意质量 / 做好规划 / 保持简洁. If an item could be pasted into a request about a wedding, a compiler, and a lawsuit, it is not domain knowledge.

**If you cannot name the cost, you do not know the domain well enough.** Say so — 「这一条我拿不准，建议找做过 X 的人确认」 — and lower the stated confidence. Padding to reach five items is how this skill turns into the thing it is meant to replace.

## 5. Step 2 — Name: the words that make it sayable

**Format: 5–9 terms, four columns.**

| 术语 | 人话（一句话） | 替换掉的模糊说法 | 学会后你能说的那句话 |
|---|---|---|---|
| 首屏信息层级 | 打开页面第一眼，信息按重要性排几层 | 「做得清楚一点」 | 「首屏只留一句价值主张 + 一个动作，其余下沉到第二屏」 |

**The fourth column is the test.** A term that does not unlock a sentence the user could not previously say is decoration. Write the sentence, or delete the term.

**术语 vs 黑话.** A term compresses a decision; 黑话 signals membership. 赋能 / 抓手 / 闭环 / 颗粒度 / 组合拳 are 黑话 — swap them for their definitions and nothing about the work changes. Test: **replace the term with its plain-language gloss. If the instruction is unchanged, it was 黑话.**

**Prefer decision-bearing over impressive.** 「可供性 / affordance」 is usually decoration. 「转化事件 / conversion event」 is a decision — it determines what gets measured and what gets built.

**Every term in this table must appear in the rewrite (§6).** A term that appears only in the glossary teaches the user a word they will never use. If it does not survive into the instruction, cut it here.

## 6. Step 3 — Commit: the rewrite

**Rules, in order of how often they are broken:**

1. **Line 1 is the user's original sentence, verbatim, labelled 〔你的原话〕.** The rewrite must be diffable against it. Without this line, the user cannot tell deepening from replacement.
2. **Mark every insertion 〔增〕 with a three-word reason.** Unmarked text reads as something the user said, which is how they end up approving scope they never asked for.
3. **Every noun has a referent, every adjective has a threshold.** 「简洁现代的设计」 fails. 「3 级字号、8pt 网格、无圆角、主色一个」 passes. This is the whole job in one rule: adjectives are where the user's missing vocabulary went, so each one must be converted into a number, a list, or a named standard.
4. **Leave 2–3 forks explicitly open, with a default.** 「默认 A；若你更在意 X 则 B」. Fill the cheap holes silently, mark the expensive ones. Silently deciding the expensive ones is how a rewrite becomes a trap.
5. **No scope inflation.** Work implied by the deepening but not asked for goes into 「可选加深」, separate, clearly optional, with its own cost. The main instruction stays the size of the original job.
6. **Executable test:** an expert could start tomorrow without asking a question. If they would have to ask one, the hole is still open and unlabelled.
7. **Length check:** 5× the original means you are padding. The same length with fancier words means you did not deepen. Expect 2–3×, with every added line marked.

## 7. Step 4 — Hand over, don't take over

Close with a three-way menu, never an open question:

> 全收 / 划掉哪几行 / 换个方向 —— 你说一个词就行。

**Never ask 「还有什么要补充的吗」.** A user without vocabulary returns nothing to that question; that is the premise of the whole skill. Offer choices they can point at instead of a blank they must fill.

**If the goal itself looks wrong** — they asked for a landing page and the real problem is that nobody trusts them — you may name it once, in one short paragraph labelled 「另一种读法」, with the reason and what would have to be true. Then: if they decline, deepen the original as asked, fully and without sulking. A consultant who redefines your project and then bills you for it is the failure mode this rule exists to prevent.

**The output is a message, not a file** unless they ask for one. Offer to save it as the spec; do not pre-emptively write `SPEC.md`.

**Stop after the handover.** This skill produces the instruction. Executing it is the next turn's job, and the confirmed rewrite is what `crisp-anti-drift` gates.

## 8. Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| **Umbrella domain** — answering 「做个网店」 as "e-commerce" | The average of every case is no case. Anchor to the sub-discipline where this one fails. |
| **Jargon dump** — terms with no decision attached | The user learns words, the work is unchanged. Swap the term for its gloss; if nothing changes, it was 黑话. |
| **Horoscope items** — "understand your users", "plan properly" | True of every project, therefore informative about none. Cut on sight. |
| **Scope smuggling** — deepening that quietly triples the job | The user asked for a landing page and received a design system. They will not say no; that is the problem. |
| **Goal substitution** — the rewrite optimizes what *you* find interesting | The most damaging and least visible failure. 〔你的原话〕 on line 1 is the guard. |
| **Interrogation** — eight questions instead of eight answers | The user came here because they lack the words. Questions hand the work back to the person who cannot do it. |
| **Unmarked guesses** | Every inference must be visible as an inference, or the user reviews the whole document instead of the three lines that were actually guessed. |
| **The five-minute answer** | The user lacks vocabulary, not patience. If the three parts do not read in 90 seconds, the deepening fails at the last mile. |
| **Building instead of specifying** | 「在开始前」 means before. Producing the artifact while claiming to have deepened is the first failure wearing a costume. |

## 9. Worked example

**Request:** 「我想做一个产品介绍页，但我们产品挺复杂的，我不知道怎么说。」

**① Widen** (anchor: 做过 40 个 B2B SaaS 官网的增长负责人; confidence 高)

```
① 首屏要回答什么 —— 决策：首屏放「是什么/给谁/替代了什么」，还是放功能罗列
   · 代价：首屏答不上"这是什么"，70% 的人在 5 秒内走掉，后面写得再好也没人看
② 复杂度是分层还是删减 —— 决策：3 层信息（一句话 → 三个能力 → 一个证明），还是一次讲完
   · 代价：一次讲完 = 没人读完；读者不是被说服的，是被分层的
③ 证据的等级 —— 决策：用客户 logo，还是带数字的结果
   · 代价：logo 是"有人买过"，数字是"买了有用"；前者对决策者几乎无效
④ 谁在看 —— 决策：写给使用者（工程师）还是决策者（老板/采购）
   · 代价：两者的页面结构相反 —— 使用者要细节，决策者要风险与对标
⑤ 和谁比 —— 决策：有没有一页"我们 vs 现有做法"
   · 代价：不做对比，用户会拿你去比 Excel 和老办法，而你没参与那场比较
```

**② Name**

| 术语 | 人话 | 替换掉 | 学会后你能说 |
|---|---|---|---|
| 价值主张 | 一句话说清你替谁解决了什么，且别人不这么说 | 「突出我们的优势」 | 「首屏一句话必须同时含对象、问题、差异，缺一个就重写」 |
| 信息层级 | 读者在第几屏该知道什么，按顺序排 | 「做得清楚一点」 | 「第一屏结论，第二屏三个能力，第三屏一个带数字的证明」 |
| 社会证明 | 别人用过且有效的可核对痕迹 | 「放几个客户 logo」 | 「只要带数字的结果，不要 logo 墙」 |
| 决策链 | 谁提议、谁批准、谁反对 | 「给客户看」 | 「页面分两条路径：给工程师的细节页，给老板的风险页」 |
| 替代方案 | 用户不买你时会用什么（含"什么都不做"） | 「我们没有竞品」 | 「对比页的对手是 Excel 和现状，不是同行」 |

**③ Commit** (excerpt — the real output is 15–20 lines)

```
〔你的原话〕我想做一个产品介绍页，但我们产品挺复杂的，我不知道怎么说。

〔增·定结构〕页面按三层信息组织，不按功能模块组织：
  第 1 屏 —— 一句话价值主张（对象 + 问题 + 差异），加一个动作按钮；〔增·5秒测试〕
             不放功能列表，不放轮播，不放公司简介
  第 2 屏 —— 三个能力，每个一句话 + 一张界面截图；〔增·上限〕第三个之后一律下沉
  第 3 屏 —— 一个带数字的结果（例：「对账时间从 4 小时降到 20 分钟」）；〔增·证据等级〕
             没有数字就先空着，不要用 logo 墙代替
〔增·分流〕第 4 屏起分两条路径：工程师 → 细节与集成；决策者 → 风险、对标、迁移成本
〔增·对比〕单独一页「我们 vs 现在的做法」，对手写 Excel 和人工流程，不写同行

还开着的岔路：
① 默认按"决策者优先"排序；若你的流量主要来自工程师自搜，则反过来
② 默认不放价格；若客单价低于 5000 且决策链只有一环，价格页反而是转化率最高的一页
```

**Why this works:** every item in ① would change a line in ③. Nothing in ② is a word the user cannot immediately use. ③ is diffable against the original, and the two expensive forks are still the user's to close.

**Same shape, different domain — 8 lines, not 60:**

> 「我想办一场线下产品发布会，但不知道要准备什么。」
> ① 决策：这场会是给媒体看的还是给客户看的（决定场地、时间、是否有演示）· ② 座位数与转化目标决定你要不要直播 · ③ 彩排次数由"是否有现场演示"决定，不是由预算决定 · ④ 嘉宾名单在场地之前定，不是之后 · ⑤ 散场后 48 小时的动作比当天更重要
> 词：议程倒推 / 转化钩子 / 现场风险清单 / 二次触达
> 重写：〔你的原话〕… 〔增〕先定"给谁看 + 会后 48 小时要发生什么"，再倒推场地与议程。

## 10. Copy-paste templates

**中文**

```
先说结论：你的需求不是不对，是还缺几个决定。我按 <子领域> 的专家身份补上，置信度 <高/中/低>。

一、你可能没意识到要问的 N 件事（每条都带选错的代价）
① <决策> — 为什么是决策：<一句> · 代价：<一句>

二、这几个词能让你说清楚（学会后你能说的那句话，才是重点）
| 术语 | 人话 | 替换掉 | 学会后你能说 |

三、重写后的需求
〔你的原话〕<逐字>
〔增·<三字理由>〕<可执行的一行>
还开着的岔路：① 默认 <A>；若 <条件> 则 <B>

四、下一步：全收 / 划掉哪几行 / 换个方向 —— 说一个词就行。
```

**English**

```
Your request isn't wrong — it's under-determined. Here's what a <sub-discipline> practitioner would add. Confidence: <high/med/low>.

1. Decisions you didn't know were decisions (each with the cost of getting it wrong)
2. The words (term · plain gloss · what it replaces · the sentence it unlocks)
3. The request, rewritten
   [your words] <verbatim>
   [+ <reason>] <one executable line>
   Open forks: default <A>; <B> if <condition>
4. Next: take it all / strike some lines / change direction — one word is enough.
```

## Related manuals

- The confirmed rewrite is the spec — gate execution against it with `crisp-anti-drift`.
- The forks left open here are decisions; log them with `crisp-decision-extractor` so they don't get silently closed later.
- Borrowing a named role's judgement standard rather than a field's consensus: `crisp-role-bootstrap`.
- When the missing thing is not vocabulary but the user's own unspoken criteria — and asking is therefore the right move: `crisp-reverse-interview`.
- The rewrite is now an artifact someone will revise toward a hard target, and claim a multiple for: `crisp-moonshot-goal`.
