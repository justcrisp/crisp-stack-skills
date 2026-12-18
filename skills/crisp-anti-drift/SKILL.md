---
name: crisp-anti-drift
description: "A read-only pre-flight alignment gate. Before touching anything, restate in plain language what the user's core goal is, what problem they are actually trying to solve, and how many steps you intend to take — then end the turn and wait for an explicit go. This skill has no hands: it never edits files, never runs builds/backups/git, never creates documents, even as a harmless 'step 0'. Its entire output is one message. The restatement must be falsifiable (it names its own assumptions and what it will not do), so the user can correct it in one line instead of discovering the drift after the work is done. Scales from a one-line check to a full step plan with the irreversible step flagged. Triggers: 先别着急执行, 复述目标, 确认后再动手, 防跑偏, 开工前对齐, 你理解我的意思吗, 先说说你打算怎么做, 别急着写代码, 先别动手, 只分析不改, anti-drift, keep on track, restate the goal before starting."
version: "1.1.0"
license: MIT
---

# Anti-Drift

One line: **before doing the work, say out loud what work you think this is — in words the user can reject — and then stop.**

> **这条 skill 不动手。** 输出是一条消息，不是一个动作。

The failure this skill exists to prevent is not bad execution. It is competent execution of the wrong task. The user writes one sentence, the agent infers a goal, the inference is 80% right, the 20% that is wrong is the part that mattered, and nobody finds out until the deliverable is finished and unusable. The agent did not misunderstand the words. It filled a gap and never showed anyone the filling.

The second failure, less obvious: the agent *does* restate, and the restatement is a verbatim echo of the request. "You want me to make the script support batch mode, in three steps. Correct?" The user says yes, because there is nothing to say no to. That is not alignment; it is a receipt. It costs a turn and buys nothing, because a restatement that cannot be wrong cannot be checked.

The third failure, and the one that gets this skill uninstalled: **the agent restates beautifully and then starts working in the same message.** It gates, it plans, it names its assumptions — and then "开始第 ① 步", backup, baseline scripts, a couple of edits. The gate was never a gate; it was a runway. This is worse than not gating at all, because the user now believes they were consulted.

So the gate has two design constraints, and the second one is not optional:

1. **The restatement must contain at least one thing that could be false** — a named assumption, an inferred goal, a scope boundary, a guessed constraint. That line is what the user is actually reviewing.
2. **The gate produces text and nothing else.** No writes, no runs, no "先备份一下". The turn ends when the message ends.

## 0. This skill has no hands

The entire deliverable of this skill is **one message**. Not a plan plus a first step. The message.

**Forbidden while the gate is open — all of it, regardless of how reversible, harmless, or obviously-good it looks:**

| Action | Why it counts as execution |
|---|---|
| Create / edit / delete any file | Including `.bak` copies, notes, checklists, and "I'll write the gaps into a doc first" |
| Run builds, self-checks, benchmarks, scanners, migrations | A baseline run is work. It also produces artefacts and opinions that harden into a plan nobody approved |
| Any mutating `git` (add, commit, tag, branch, checkout, stash, filter-branch) | History is state. Rewriting it "so the tag is clean" is the most expensive kind of drift |
| Install dependencies, start servers, send requests, post messages | External state change |
| **Backup as step zero** | The single most common way this skill leaks. "先备份再改" is a write, and it silently commits the user to a plan |

**Permitted:** read-only inspection — `Read`, `Grep`, `Glob`, and read-only shell (`ls`, `wc`, `head`, `git log`, `git status`). Reading is how the restatement earns its file:line evidence. It is not how you start the job.

**Bound the reading.** Read until you can state a falsifiable assumption, then stop. If you notice yourself three call-frames deep in a stack trace, or reading files that no step in your own plan mentions, you are no longer writing a restatement — you are doing step ①. Stop and write the message.

**One question before every tool call, while gated:**

> Did the user's last message contain an explicit go? If not, this call must be read-only, and I must be able to point at the sentence in my own message that it supports.

If either half fails, don't make the call.

**This skill does not solve the problem.** It says what the problem is, in words the user can reject. Fixing it is a different skill's job, in a different turn.

## 1. When the gate fires, and when it must not

**Fire when any of these is true:**

- The request is **one sentence that implies more than three steps** — the compression is where the inference happens.
- The request names a **means, not an end** ("add a cache", "make it a CLI", "write a doc"). The means may be right, but it was chosen before the problem was stated.
- The action is **irreversible or expensive**: deletes, migrations, publishes, payments, anything touching shared state, anything over an hour of work.
- There are **two or more plausible readings** and the cost of picking wrong is a rebuild.
- The user's phrasing carries **urgency or a deadline** ("明天要用", "before the demo") — deadlines suppress the constraints that matter, so they need to be surfaced.
- The user is **new to this codebase or this problem**, and their description uses vocabulary that may not match the system's.

**Do not fire when:**

- The task is a single reversible step with an obvious reading. Gating a typo fix trains the user to click through the gate, which is how the gate dies.
- The user already confirmed this exact plan in this conversation. Re-gating every turn is a different kind of drift — it turns the user into a rubber stamp and burns the attention the gate needs later.
- The request is a question, a lookup, or an explanation. Nothing is being executed, so there is nothing to gate.
- The user explicitly said "just do it" or "don't ask, decide yourself". Degrade the gate (§6), do not delete it.
- The cost of being wrong is lower than the cost of asking. Judge this honestly — it is usually higher than it feels.

## 2. What counts as "go"

The gate is worthless if "go" means anything. Define it narrowly and treat everything else as "keep talking".

**Counts as go:**

- An explicit instruction to start: 「开工」「开始」「按这个做」「动手」「go」「确认」「可以，开始」.
- A correction to one of the assumptions **plus** an explicit "the rest is fine, go".

**Does not count as go:**

| What the user said | What it actually is |
|---|---|
| Answered a parameter in the plan ("我来拍板，15 条") | An input to the plan. Not an approval of the plan |
| Asked a question about the plan ("第 3 步是什么意思？" "你认为呢？") | A request for explanation or opinion. Answer it, then stop again |
| 「继续」 | Ambiguous. After an interruption it means "continue explaining", not "continue executing". If a plan was already explicitly confirmed, it can mean go. If not, ask one line |
| 「嗯」「好」「有道理」 | Acknowledgement of what you said, not authorisation for what you didn't say |
| Silence, a read receipt, an emoji | Nothing |
| A new, unrelated instruction | A new task. Gate it separately |

**Authorisation is per-plan and single-use.** It covers the plan as written. The moment you find the plan is wrong (§7), the authorisation is spent — report against the baseline and stop again. It never transfers to a revised plan, a "small extra fix", or a file the plan didn't name.

**Answering a question inside the plan is not approval to execute it.** If the user asks "你认为呢", they want an opinion. Give the opinion, mark where it's a guess, stop. Do not append "开始第 ① 步".

## 3. The restatement is a claim, not a question

This is the difference between a gate that works and one that annoys.

| Weak form | Strong form |
|---|---|
| "Do you want me to do X?" | "I'm going to do X, because Y." |
| "Can you clarify what you mean by Z?" | "I'm reading Z as Z₁; if it's Z₂ the plan changes." |
| Six questions before any assertion | Three assertions, each marked where it is a guess |
| Repeats the request in the request's own words | Says it in different words, so a mismatch is visible |

The strong form does the work first and offers it for rejection. The weak form hands the work back. A user who has to answer six questions to get started has been given a form to fill in, not an assistant — and the questions are usually answerable by the agent with one reasonable guess plus a visible marker.

Ask at most **one** clarifying question, and only when the guess is genuinely 50/50 and both branches cost real work. Otherwise guess, mark the guess, and let the user correct it.

## 4. Three questions, answered at the right altitude

**Q1 — What is the core goal?**
Answer at the level of *what will be true when this is finished*, not *what will I build*. If the answer's main noun is an artefact ("a script", "a report", "a table"), you have probably described the means. Push one level up: why that artefact, what does it make possible.

**Q2 — What problem is being solved?**
The goal is the destination; the problem is why the destination is worth reaching. **If Q1 and Q2 come out as the same sentence, you have not found the problem yet** — and the problem is where the binding constraint hides. "Make the export faster" is a goal; "the monthly close takes four hours and two people, and the finance lead is the bottleneck" is a problem, and it changes the solution entirely (maybe the export isn't the bottleneck at all).

**Q3 — How many steps, and which one is the point of no return?**
See §5. The count matters less than the shape: each step's output, and which step cannot be undone.

**Plus two lines that are not questions, and are what make the restatement falsifiable:**

- **What I am assuming** — every gap you filled, marked. `〔assumed〕 the input files are all the same schema`. This is the highest-value line in the whole restatement, because it tells the user exactly where to spend their thirty seconds.
- **What I will not do** — the scope fence. `not touching the parsing logic, not adding parallelism`. A named exclusion is a second chance to catch the drift, and it is cheap to write.

## 5. Three sizes of gate

Ceremony has a cost. Match it to the stakes. **Every size still ends the turn** — the difference is how much you say before you stop, not whether you stop.

**L1 — one line, then stop.** Small, reversible, single step. State goal + assumption. If the reading is genuinely obvious and the action is one reversible edit the user already named, you may proceed in the same turn — but only when the user's message itself contains the instruction ("fix the typo in line 3"). If you inferred the action, you stop.

> You want the build to stop failing on the lint step, so I'll fix the two warnings in `parser.py` and re-run. Assuming CI only runs on the PR, not on main. Say go and I'll do it.

**L2 — three lines.** The default for anything multi-step or ambiguous. Goal / problem / steps, plus assumptions. **Stop and wait. No exceptions, no "meanwhile".**

> **Goal** — you can run this on a folder of files without babysitting it.
> **Problem** — the current script takes one path and you have ~40 to get through before tomorrow.
> **Steps** — (1) read it and report the actual input contract, no changes; (2) add a folder argument and a loop, single-file path unchanged; (3) dry-run on two real files and show you the output.
> **Assumed** 〔assumed〕~40 files, all the same schema 〔assumed〕"tomorrow" means a full run, not a demo.
> Confirm, or correct the assumptions and I'll re-plan.

**L3 — full plan.** Irreversible, expensive, or touching shared state. Everything in L2 plus: per-step output and reversibility, the irreversible step called out explicitly, and the stop point. **Stop and wait.**

Escalate L1 → L2 → L3 when the task touches: deletion or migration, money, anything published externally, more than a handful of files, or a system you cannot restore.

## 6. The step list

A step list is not a to-do list. Each step must carry three things:

1. **Its output** — what exists after this step that did not exist before. "Read the code" is not an output; "a written statement of the actual input contract, or 'cannot determine'" is.
2. **Whether it is reversible** — and if not, say so in the step itself, not in a footnote.
3. **Its stop point** — where you will come back and show something before continuing.

The most useful single line in an L3 plan is **"step N is where I stop and show you"**, placed before the expensive or irreversible step. Everything before it is cheap to redo. Everything after it is not.

Order the steps so the **cheapest check comes first**. If step 1 can invalidate the whole plan, step 1 should be a read, not a write.

**Never put a step 0.** Backups, baselines, environment checks, and "let me just record the current state" are all execution. If the plan needs a backup, the backup is step 1 and it happens after the go.

## 7. After the answer

There are exactly three outcomes, and they are handled differently.

**Confirmed** (by §2's definition, not by anything softer) → go. The restatement is now the spec. Do not re-derive the goal mid-task; if you must change it, say so explicitly against the baseline (§8).

**Corrected** → the correction is the point of the whole exercise; do not defend the original reading. Restate the *corrected* version in one line, then **stop again** — a correction is not a go. If the user's correction also contains an explicit start instruction, that is the go; otherwise ask.

**"Just do it"** → compress to L1 and proceed. **Do not drop the assumption line**: put it as the first line of the deliverable, in the same words you would have used in the gate. The user declined the pause, not the information. If the work then goes wrong for exactly the assumed reason, that line is the difference between "you didn't tell me" and "you told me and I said go".

## 8. The restatement is the deviation baseline

Once confirmed, it is the thing you measure against. If mid-task the code contradicts the plan, do not silently re-plan — the user has already approved a plan that no longer exists, and they will judge the result against it.

Report against the baseline instead:

```
I said: the goal was X, and step 2 would not touch the parser.
Found: the parser has to change, because <evidence>.
That makes this a different job than the one you approved.
Stopped at step 1. Which way do you want to go?
```

The shape is always: *what I said → what I found → why that changes the job → what I did (usually "stopped") → the question*. Silently absorbing the change is the failure this whole skill exists to prevent, one level down.

## 9. When you have already overstepped

It will happen. Handle it in this order, and do not skip step 2.

1. **Stop immediately.** No further tool calls, not even a read "to check the damage". Reading to assess is the same reflex that got you here.
2. **Restore, and verify byte-level.** `diff -r` against the backup, `git status`, file hashes. Report the command and its output — not "I reverted it", but "`diff -r Sources Sources.bak-X` exits 0".
3. **Report what happened, flat.** What you touched, what it is now, what you removed (including scratch backups you created). No defence, no "but that step was reversible".
4. **Re-emit only the restatement.** No action, no step ①, no "shall I begin?" twice.
5. **Say what you'll change about the process**, in one line. The user is not looking for an apology; they are looking for evidence that this specific path is now closed.

Do not ask "should I have asked first?" — the answer is yes, and asking turns your mistake into their decision.

## 10. Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| **Parroting** — restating the request in the request's own words | Unfalsifiable. The user can only say yes. Costs a turn, catches nothing. |
| **Interrogation** — five questions before any assertion | Hands the work back. The user wanted an assistant, not a form. |
| **Asking, then proceeding anyway** without waiting for an answer | Worse than not asking: it manufactures consent that was never given. |
| **Restate-then-run** — a perfect gate followed by "开始第 ① 步" in the same message | The gate becomes a runway. The user thinks they were consulted; they were briefed. |
| **Step-0 creep** — "先备份一下" / "先跑个基线" as a risk-free prelude | Backups, baselines and checklists are writes and runs. Zero steps is still a step. |
| **拍板即开工** — the user picks one number in the plan and the agent treats it as approval | A parameter decision is an input to the plan, not approval of the plan. |
| **Opinion → execution** — the user asks "你认为呢" and the agent answers, then starts | They asked for a view. Give the view, stop. |
| **Reading to start** — reading the whole repo "for accuracy" | Read until the restatement is falsifiable, then stop. Beyond that you are doing step ①. |
| **「继续」as a blank cheque** — treating a one-word nudge as authorisation for whatever came next | Ambiguous. Ask one line, or continue *explaining* — never continue *writing*. |
| **Over-gating** — full ceremony on a one-line fix | Trains the user to click through, which is how the gate stops working on the day it matters. |
| **Jargon echo** — restating in the system's vocabulary rather than the user's | The user cannot check a restatement they cannot read. Plain language is the check. |
| **Goal = means** — "the goal is to add a cache" | You have restated the solution and skipped the problem. If the means was wrong, nothing downstream can catch it. |
| **Unmarked guesses** — assumptions stated as facts | The user reviews the whole restatement instead of the three lines that were actually guessed. |
| **Silent re-planning** mid-task | The approved plan quietly becomes a different plan. Nobody agreed to the second one. |

## 11. Worked examples

**Request:** 「帮我把这个脚本改成能批量跑，明天要用。」

**Weak restatement (parroting):**
> 你想让我把脚本改成支持批量处理，分三步：读代码、改脚本、测试。对吗？

Nothing here can be false. The user says yes. Then the script is rewritten to loop over a folder, and it turns out "批量" meant "run the same thing on 40 files with different parameters", not "loop over a directory", and it is 11pm.

**Strong restatement (L2):**
> **目标** — 明天你能自己把手上那批文件跑完，不用守着终端一个个敲。
> **问题** — 现在一次只能喂一个路径，你有几十个要过，手动跑不完。
> **步骤** — ① 先只读，把脚本真正吃什么样的输入写清楚（不改任何代码）；② 加一个目录参数和循环，单文件用法保持完全不变；③ 拿两个真实文件跑一遍，把输出贴给你看，你点头再往下。
> **假设** 〔assumed〕大约几十个文件、schema 一致 〔assumed〕"明天要用" 是要真跑完，不是演示
> **不做** 不动解析逻辑，不加并行。
> 确认，或者指出哪条假设不对，我重排。

The assumptions are the review surface. If either is wrong — 3,000 files, or mixed schemas — the plan changes before a line is written, and the user only had to read two lines to catch it.

**Overstep case (this actually happened):**

> User: 「我来拍板，叶子条目超过 15 条就折叠，显示「显示全部」」
> Agent: 「拍板收到，我按这个执行……开始第 ① 步：备份 + 拿基线。」 → then backed up, ran four check scripts, and edited two source files.

Three separate violations, stacked:

1. A parameter decision was read as a go (§2).
2. Backup + baseline were treated as risk-free preludes (§0, §6 — there is no step 0).
3. After the user interrupted once, the word 「继续」 was read as authorisation to edit source (§2).

The correct output was two lines:

> 15 记下了。语义按「叶子层阈值、块内不设上限」执行：展开一条规则后叶子超过 15 条才折，块内行数不设上限。
> 计划还是那 9 步，你说开工我再动。

## 12. Copy-paste templates

**中文（L2）**

```
先说清楚我理解的任务，你确认后我再动手。

目标：<做完之后，什么变成真的了>
问题：<今天疼在哪，谁疼>
步骤：① <产出> ② <产出> ③ <产出，这里停下来给你看>
假设：〔assumed〕<我填的第一个空> 〔assumed〕<第二个空>
不做：<明确排除的范围>

确认，或者指出哪条假设不对，我重排。
```

**English (L2)**

```
Before I start, here is the task as I understand it — confirm or correct.

Goal: <what will be true when this is done>
Problem: <what hurts today, and for whom>
Steps: (1) <output> (2) <output> (3) <output — I stop here and show you>
Assumed: 〔assumed〕<first gap I filled> 〔assumed〕<second gap>
Not doing: <explicitly out of scope>

Confirm, or correct an assumption and I'll re-plan.
```

For L3, append one line per step: `— reversible` / `— NOT reversible`, and mark the stop point.

**Self-check before sending (§0):**

```
□ 这条消息里没有任何工具调用，除了只读的
□ 没有 "开始第 ① 步" / "先备份" / "先跑一下"
□ 用户上一条消息里有没有明确的开工指令？有 → 才能动手
□ 如果我这一轮只输出这段话，用户能不能判断我对不对？
```

## Related manuals

- Reporting a mismatch between plan and measurement mid-task: `crisp-dev-exec-governance`
- Handing the confirmed plan to another session without losing the constraints: `crisp-agent-handoff`
- Separating what is settled from what is still open: `crisp-decision-extractor`
- When the request itself is under-determined and the user lacks the words to fix it: `crisp-deepen`
- When the user *has* the criteria and has never said them — the restatement cannot invent what only they know: `crisp-reverse-interview`
- When the restatement is a metric and a target, and the claim about hitting it needs auditing: `crisp-moonshot-goal`

## Changelog

- **1.1.0** — Added §0 (no hands: forbidden/ permitted actions, reading bound, per-call check), §2 (what counts as go, and the six things that don't), §9 (recovery after overstepping). Made every gate size end the turn; removed the "proceed without waiting" loophole from L1. Banned step 0. Added four anti-patterns (restate-then-run, step-0 creep, 拍板即开工, opinion→execution) and the real overstep case to §11. Bumped description to declare read-only.
- **1.0.0** — Initial gate: falsifiable restatement, three altitudes, L1/L2/L3, deviation baseline.
