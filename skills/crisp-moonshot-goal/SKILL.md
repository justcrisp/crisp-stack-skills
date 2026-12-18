---
name: crisp-moonshot-goal
description: "A revision brief that refuses incremental patching. It sets a discontinuous target — half the length, ten times the effect — and then makes the claim auditable: the metric and its baseline are locked before any edit, the 10x is traced to one deleted load-bearing assumption rather than added features, and delivery ships three ranked failure counterexamples (one of which must falsify the headline number itself) plus graded, re-runnable evidence a suspicious reader can check in minutes. Reports the honest measured number when the jump falls short, because an evidenced 3x is worth more than a claimed 10x. Use when a first version already exists and the ask is to make it dramatically better, or when the user demands proof instead of 「改好了」. Triggers: 不要小修小补, 精简一半篇幅, 效果提升10倍, 重做而不是改, 别光说改好了, 给我证据, 怎么证明有效, 列三个反例, 最可能翻车的地方, 客观可检验, 拒绝平庸, 拒绝幻觉, moonshot, 10x, half the length ten times the effect, prove it works, show me the failure modes, evidence not assurances."
version: "1.0.0"
license: MIT
---

# Moonshot Goal

One line: **a 10x claim is only worth making if it can be falsified — so the same message that raises the target must also hand over the instrument that could knock it down.**

The failure this skill exists to prevent, first form: the polite patch. The user says 别小修小补; the agent tightens sentences, adds a summary table, reorders two sections, and delivers something 15% better while calling it a leap. The skeleton survived and only the prose improved. The user asked for a different object and received a cleaner version of the same object — and because the delivery was competent, nobody notices the target was never attempted.

Second form, and the one this whole manual is built around: the inflated leap. The agent *does* restructure, then hits both numbers by force. It halves the length by deleting the parts it found boring, so the reader can no longer do the job the document existed for. It claims 10x on a metric it chose after the fact — 决策速度提升十倍 — with no baseline, no unit, and no measurement. This is worse than the first form, because it is precisely the thing the second half of the request was guarding against: hallucination wearing ambition's clothes. And it spends the credibility of the evidence demand, which was the only instrument capable of catching the first form.

So the constraint on everything below: **every number in the delivery arrives with its denominator, its baseline, and the thing that would make it false.** A number without those three is not a claim. It is a mood.

## 1. Two numbers, one trap

The request contains two constraints that look additive and are actually a ratio — and each is trivially gameable in isolation.

| Constraint | What it is measured on | How it gets faked |
|---|---|---|
| **½ the length** | the artifact | delete the content the job needed, then call the remainder dense |
| **10× the effect** | the outcome the artifact produces | pick, after seeing what improved, the one metric that improved |

Satisfy them separately and you can win both by deleting. The two only mean something locked together:

> **The ½ counts only if the job still gets done. The 10× counts only if it is measured on the job, not on the surviving text.**

Write that sentence down before editing anything, because the request as phrased can be satisfied dishonestly in both directions at once — and the dishonest version looks like success on delivery day.

## 2. Lock the metric before the first edit

Four lines, written before you touch the file. Show them to the user if the work is expensive; keep them for yourself if it is not.

```
指标   <one number, named, with its unit>
基线   <current value — measured, or estimated, and say which>
判据   <what 10× means numerically: 10× of what — time? error rate? decisions the reader can make?>
反证   <what result would make you say the claim is false>
```

**No baseline, no multiple.** 「10×」 against an unmeasured baseline is a zero-information statement — it carries the same content as 「好很多」. Either say 「从 X 到 Y」 with X measured or clearly labelled as an estimate, or say: 「没有基线，我只能说这一版比上一版好在哪，不能说快了几倍。」

**Anti-goalpost rule.** The metric may be revised exactly once, with the reason stated and the old metric still visible in the delivery. Choosing the metric after seeing which one moved is the most common form of fraud that sounds honest, and it is invisible in the finished document — the only defence is that the choice happened before the edit, in writing.

## 3. The ½ is a search technique, not a budget

The two numbers sit in one sentence for a reason: **subtraction is where the 10x lives.** Most discontinuous improvements come from deleting an assumption everyone treated as fixed — and half the work evaporates with it. A length ceiling makes addition physically impossible, which forces you to go looking for that assumption. Treat ½ as the constraint that generates the idea, not a diet imposed afterwards.

**Five sources of a real jump. Name which one you used — an unnamed jump is usually a cut.**

| Source | Shape | The check it must pass |
|---|---|---|
| **Delete a constraint everyone accepted** | the strongest, and the usual source of 10× | does the job survive without it, or did you just remove a safeguard? |
| **Change the unit of work** | not better pages, but no pages; not a better report, but a decision | is the new unit still the thing the reader needed? |
| **Move the work to where it is cheap** | once at the source, instead of N times downstream | who now absorbs the cost you removed? |
| **Change who does it** | automate a human gate — or put a human where the machine is guessing | does the new actor fail differently, and is that failure cheaper? |
| **Collapse two artifacts into one** | the plan and its check become the same document | does one document now do two jobs worse? |

**The leap test — one line, and it is the whole difference between 跃迁 and 删减:**

> A reader of the new version should ask **「为什么原来那版有 40 页？」** — not **「剩下的那些去哪了？」**
>
> Cutting produces the second question. Leaping produces the first.

**You are patching, not leaping, if:** the headings are the same; the diff is spread evenly across sections; you would describe the change as clearer / tighter / more specific; the structure survived. 小修小补 is not a measure of effort — it is a measure of whether the skeleton survived. If it did, you polished.

**If the jump changes the job**, it is not a jump, it is a different project. Say so in one line and ask — do not ship a better artifact for a question nobody asked.

## 4. The three counterexamples — and the one that must shoot your own claim

Three is the right number: one is an anecdote, five is a risk register nobody reads.

| Field | The bar |
|---|---|
| **反例** | a concrete input or scenario. 「边界情况」 fails. 「当输入是 40 页扫描件 PDF 时」 passes. |
| **崩法** | the specific wrong output. Not 「性能下降」 but 「它会把扫描件的页码当成章节号，生成一份 12 章的目录」. |
| **为什么最可能** | the trigger condition, in one clause |
| **最便宜的检验** | the test that would reveal it, and its cost in minutes |
| **状态** | 已验 / 未验 — and if 未验, what verifying it would cost |

**Rank them, and say the ranking is by 翻车概率 = 发生可能 × 损失.** Three unranked items are a list; three ranked items are a judgement.

**One of the three must attack the headline number.** Ask the question that costs something: *under what condition does the 10x stop being true?* The other two prove you thought about edge cases — cheap, universal, and available to anyone. This one proves you thought about being wrong, and it is specific, expensive, and the only one that carries information. If none of your three threatens the headline, you wrote a press release with a risk appendix.

**At least one must be cheap to test.** A counterexample you could not afford to check is a wish, not a risk — and listing it in the delivery implies you considered checking it.

## 5. Evidence: three grades, and only two of them count

| Grade | What it is | Example | Can a reader who distrusts you check it? |
|---|---|---|---|
| **A** | a re-runnable artifact | a command and its output, a diff, a test result, a file that exists at a stated path | one step, no trust required |
| **B** | a measurement with a stated method | baseline, sample, and 口径 written down; reproducible at a cost | yes, by spending the time you spent |
| **C** | reasoning | 「应该更快，因为去掉了两次序列化」 | no. This is an argument, not evidence |

**Rules:**

1. **The headline number needs A or B. Never C.** 「已修复」「已优化」「已通过」 with no artifact behind them are grade C in a lab coat.
2. **Every claim maps to exactly one evidence item.** A claim with no item is deleted, or downgraded to 「我认为」 — which is honest and therefore allowed.
3. **Each item carries its check cost, and the total stays under about five minutes.** Evidence that costs an hour to verify does not get verified, and unverified evidence is decoration with a cost.
4. **The distrust test.** Hand the pack to someone who assumes you are lying. Can they falsify you in five minutes? If not, it is reassurance, not evidence.

**Ban list — each of these reads as evidence and is not:**

| Phrase | Why it fails |
|---|---|
| 「已测试通过」 with no output | grade C; the reader has to take your word, which is the thing they asked you not to ask of them |
| 「理论上」「应该」 | a hypothesis, correctly labelled — so do not file it under evidence |
| 「参考了行业最佳实践」 | an appeal to authority that names no authority and no practice |
| 「提升约 10 倍」 with no baseline | a mood (§2) |
| a screenshot of a passing result | not re-runnable; the state that produced it is gone |
| 「用户反馈很好」 with no sample | an anecdote with a denominator of unknown size |

## 6. The honest landing

If you got 3x, deliver 3x and put the number in the first line. This is the keystone, and it is structural rather than moral: **if the only acceptable output is 「10×」, the pressure routes into fabrication** — the model produces 10x in words, because words are cheap and the number is the only thing being checked. The delivery format must contain a legitimate, non-shameful exit for a smaller measured number, or the skill manufactures exactly the hallucination it was built to prevent.

- **Report the measured number, not the target.** 「目标 10×，实测 3.2×」 is a good delivery. 「接近 10 倍」 is not a number.
- **「我没做到的」 is a required section.** If it is empty, either you are lying or you did not push. There is no third case.
- **State the gap and its cause:** 「差在 X，因为 Y。这是我能在 Z 小时内诚实拿到的。」
- **Never soften with 「量级上的提升」.** 量级 is the weasel word for *I did not measure*. It sounds like a factor and functions as an adjective.
- **An evidenced 3× beats a claimed 10×**, because the 3× can be built on next week and the 10× cannot be checked at all.

## 7. When it must not fire, and what it must refuse

**Do not fire when:**

- **The incremental change is the correct one** — a typo, a date, one wrong number. Demanding 10x of a typo is theatre, and it teaches the user that your targets are decorative.
- **There is no baseline.** Something new has nothing to be 10× of. Either define the baseline as 「显而易见的那一版」 and say so, or reframe the ask as 「比显然做法好在哪」 — which is answerable and honest.
- **The user wants speed, not rigour.** Deliver, and mark the evidence 未验. Marking is cheap; faking is not.
- **You already ran a moonshot on this artifact in this conversation.** The target is set; the next pass is incremental by definition. Re-opening it every turn is how a 10x target becomes a ritual.

**The refusal clause — some things must not be halved.**

A contract, a safety procedure, a compliance disclosure, a dosage table. In these, redundancy is load-bearing: the half you delete may be the half that keeps someone alive or keeps the document enforceable. When the artifact is one of these, **½ is the wrong target — say so in one line, and point at the part that *can* be compressed.**

> 这份不能砍一半：删掉的那部分是可追溯性，不是冗余。能压的是读者要做的功 —— 把 12 页的流程说明压成 1 页的决策树，规程本身保持完整。

The correct object of compression is always **the effort the reader must spend**, never the safeguards. A skill that will halve anything on request is a skill that will eventually halve the wrong thing.

## 8. Delivery format

```
结论    <指标> 从 <基线> 到 <现在>（<口径>）· 篇幅 <原> → <现>
½ 从哪来  删掉的是 <那个承重假设>，不是 <哪些段落>
10× 属于  <五类之一> · 一句话说明为什么这是跃迁而不是删减
三个反例  <表：按翻车概率排序，第 1 条打自己的脸>
证据      <每条 claim → 证据 → 复现一步 → 通过/失败判据 → 等级 → 检查成本>
我没做到的 <数字差 / 未验的部分 / 要什么才能验>
```

**The ½ count is honest or it is nothing.** If you moved content into an appendix to reach the number, say so and count it: 「正文 18 页，附录 9 页，合计 27 页 —— 我挪了，没删。」 Moving to hit a target is a legitimate move; hiding the move is the failure.

## 9. Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| **Uniform polishing** — every section slightly better | The skeleton survived, so the object did not change. Effort is not a leap. |
| **Cutting to hit ½** | Satisfies the number and destroys the point. The ½ is only valid with the job intact. |
| **Post-hoc metric** — the thing that improved becomes the headline | The most convincing form of fraud, because every number in it is real. §2 is the only defence. |
| **「量级」 instead of a number** | Sounds like a factor, measures nothing, and is unfalsifiable by construction. |
| **Three edge cases, none touching the headline** | A risk appendix bolted onto a press release. The self-shooting counterexample is the one that costs something. |
| **An evidence pile that takes an hour to check** | It will not be checked, so it is decoration. Five minutes is the budget. |
| **「已优化」 as evidence** | Grade C wearing a lab coat. |
| **Goal substitution** — you 10x'd something adjacent because it was easier | The user's actual problem is untouched and the delivery looks like a success. The most damaging and least visible failure. |
| **Treating ½ as a budget rather than a search** | You dieted instead of leapt; the assumption that would have collapsed half the work is still standing. |
| **A number with no denominator** | Zero information presented as a result. |
| **Silently halving a safeguard** | The one failure in this manual that can hurt someone. §7 exists for it. |

## 10. Worked example

**Request:** 「这份 40 页的季度经营方案，压到 20 页以内，但要让老板 3 分钟就能决定要不要追加预算 —— 现在开会要 40 分钟，还定不下来。」

**Metric lock (before editing):**

```
指标   决策时间：从「开始读」到「说出追加/不追加」
基线   40 分钟（上一次会议实测，n=1，且以「没定下来」结束）— 估计值，非测量
判据   3 分钟 = 13×；同时正文 ≤ 20 页
反证   若读者在读完正文前就必须翻附录才能判断，则「3 分钟」不成立
```

**The deleted assumption:** 「方案要覆盖所有业务线，所以按业务线组织。」 The reader does not need coverage; the reader needs a decision. Reorganise by decision, not by business unit — which collapses 40 pages of per-unit narrative into one page of 要/不要 + 三个理由 + 一个代价.

**10× source:** #2 change the unit of work (report → decision), enabled by #1 delete the coverage assumption. **Leap test:** a reader asks 「为什么原来那版要 40 页？」 — not 「剩下的去哪了？」 ✓

**Three counterexamples, ranked:**

| # | 反例 | 崩法 | 为什么最可能 | 检验 | 状态 |
|---|---|---|---|---|---|
| 1 | 老板已经知道结论，只想看风险 | 他会追问细节，3 分钟变 20 分钟 —— **直接打掉 13× 这个数** | 决策者读之前通常已有倾向 | 找一个已知结论的人读，数追问次数 | 未验，15 分钟 |
| 2 | 业务线之间有交叉补贴（A 亏、B 补） | 按决策切分会把这个关联切没，导致错误决定 | 多业务公司几乎总有交叉 | 让财务指一条跨线依赖，看新版能否表达 | 已验：找到 2 条，已补一行 |
| 3 | 关键数字需要财务复核 | 正文没有口径脚注，被打回重做 | 预算类文档必然被复核 | 每个数字标来源，逐条核对 | 已验，5 分钟 |

**Evidence:**

- 页数 40 → 18（正文）+ 9（附录，明示）— `pdfinfo` 输出 — grade A — 10 秒
- 决策时间 40 分钟 → **6 分钟**（n=1，一位未参与撰写的同事）— grade B — 15 分钟
- 每个数字带口径 — 逐条核对表 — grade A — 5 分钟

**Honest landing:** 「目标 3 分钟，实测 6 分钟，10× 只拿到 6.7×。差在反例 1：读者已知结论时会追问，而我没解决『已知结论的人』这条路径。正文 18 页 + 附录 9 页，合计 27 页 —— 我挪了 13 页进附录，没删。」

**Why this works:** every number has a denominator and a grade; the headline was shot at by counterexample 1 and survived as a smaller true number; the appendix move was disclosed instead of hidden inside 「20 页以内」. A delivery that claimed 「3 分钟，提升 13 倍」 would have been unfalsifiable and, on the evidence available, false.

## 11. Copy-paste templates

**中文 — 开工前（指标锁定）**

```
动手前先把尺子定下来，不然改完只会挑那个变好的指标报给你。
指标：<一个数，带单位>
基线：<现值，标明是实测还是估计>
判据：10× 指 <时间的 1/10 / 错误率的 1/10 / 读者能做的决定数 ×10>
反证：如果 <什么结果>，这个 10× 就是假的
```

**中文 — 交付**

```
结论：<指标> 从 <基线> → <现在>（<口径>）· 篇幅 <原> → <现>
½ 从哪来：删掉的是 <承重假设>，不是 <段落>
10× 属于：<五类之一>，所以这是跃迁不是删减 —— <一句理由>
三个反例（按翻车概率排，第 1 条打的是我自己的结论）：
  ① <场景> → <具体错在哪> → 检验：<最便宜的做法>
证据（A=可复现 / B=有口径的测量 / C=推理，不算证据）：
  ① <claim> → <证据> → 复现：<一步> → 判据：<过/不过> → 等级 → <检查成本>
我没做到的：<差多少、为什么、要什么才能验>
```

**English — before starting**

```
Before I touch it, the ruler — otherwise I will report whichever metric happened to move.
Metric: <one number, with unit>
Baseline: <current value — measured or estimated, say which>
Threshold: 10x of <time / error rate / decisions the reader can make>
Falsifier: if <result>, the 10x is false
```

**English — delivery**

```
Result: <metric> from <baseline> to <now> (<definition>) · length <before> to <after>
Where the half came from: I deleted <the load-bearing assumption>, not <sections>
The 10x is: <one of the five sources> — which makes it a leap, not a cut, because <one line>
Three counterexamples (ranked by kill probability; #1 aims at my own headline):
Evidence (A = re-runnable / B = measured with method / C = reasoning, not evidence):
Not achieved: <the gap, why, and what it would take to close it>
```

## Related manuals

- The assumption you deleted is a decision someone made and never revisited — log it with `crisp-decision-extractor` so it does not get silently restored.
- Locking the metric is a pre-flight restatement; the gate that carries it and checks it afterwards is `crisp-anti-drift`.
- If the *request* is still under-determined before you revise anything, that is a different gap: `crisp-deepen`.
- If the criteria for 「good」 were never spoken, the number you are optimising may not be the one they judge by: `crisp-reverse-interview`.
- The evidence grades here are what the verification stage reads: `crisp-team-execution-review`.
