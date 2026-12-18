# crisp-stack-skills

English | [简体中文](README.zh-CN.md)

**Four skill packs for AI assistants. They stop the most common failure: the AI works fast, finishes, and you find out it built the wrong thing.**

Many AI tools (Claude Code, Cursor, Codex CLI, WorkBuddy and others) support skills. A skill is a Markdown file that the AI opens when it fits and then follows. This repo holds four of them, one for each common way AI work goes wrong. They are not programs. They have no scripts, no dependencies, and they do not change your machine.

## Contents

- [What each skill fixes](#what-each-skill-fixes)
- [Which one do I need](#which-one-do-i-need)
- [Install](#install)
- [How to use](#how-to-use)
- [A full example](#a-full-example)
- [FAQ](#faq)
- [License](#license)

## What each skill fixes

| Skill | The problem it fixes | In plain words |
|---|---|---|
| `crisp-anti-drift` | The AI misread the task and finished it anyway | Before starting, the AI restates what it is going to do, what it assumed, and what it will not touch. Then it stops and waits for your go. It touches no files while asking. |
| `crisp-deepen` | You know what you want but cannot put it into words | You give one sentence. The AI adds the 5 to 9 decisions an expert in the field would make, gives you 5 to 9 terms that name those decisions, then rewrites your sentence as a professional brief. |
| `crisp-reverse-interview` | You cannot state the standard, but you know it when you see it | The AI asks one question at a time, usually 4 or 5 in total (capped at 7), and each question is answerable from memory ("what did the last version you rejected look like?"). Then it reads back a 3 to 7 line acceptance checklist and starts only after you confirm. |
| `crisp-moonshot-goal` | The first version is fine, you want it ten times better, and you refuse to accept "done" without proof | Set the ruler before editing. The metric and baseline are locked first, the reported number is the measured one (3x is reported as 3x), and the delivery carries three ranked counterexamples, the first aimed at its own claim. |

## Which one do I need

Ask yourself one question: what is missing right now?

| What is missing | Use this | Say this |
|---|---|---|
| You are not sure the AI understood the task | `crisp-anti-drift` | "Restate the goal before starting" |
| You lack the words to describe it | `crisp-deepen` | "I lack the vocabulary. Deepen my request" |
| You can judge the result but cannot state the rule | `crisp-reverse-interview` | "Interview me, one question at a time" |
| A first version exists and you want a big jump with evidence | `crisp-moonshot-goal` | "Prove it works. Show me the failure modes" |

The first three run before work starts. Pick by where the missing piece lives: your reading of the request (`crisp-anti-drift`), the field's vocabulary (`crisp-deepen`), or your own unspoken criteria (`crisp-reverse-interview`). The fourth runs after a first version exists.

## Install

### Option 1: copy into your tool's skills directory (recommended)

Step 1, clone the repo:

```bash
git clone https://github.com/justcrisp/crisp-stack-skills.git
```

Step 2, copy the four folders into the directory your AI tool reads skills from:

```bash
# Claude Code (personal, all projects)
mkdir -p ~/.claude/skills && cp -r crisp-stack-skills/skills/* ~/.claude/skills/

# Claude Code (this project only)
mkdir -p .claude/skills && cp -r crisp-stack-skills/skills/* .claude/skills/

# Cursor
mkdir -p ~/.cursor/skills && cp -r crisp-stack-skills/skills/* ~/.cursor/skills/

# Codex CLI
mkdir -p ~/.codex/skills && cp -r crisp-stack-skills/skills/* ~/.codex/skills/

# WorkBuddy
mkdir -p ~/.workbuddy-ai/skills && cp -r crisp-stack-skills/skills/* ~/.workbuddy-ai/skills/
```

If you do not know which directory your tool reads, search "skills" in its settings, or ask it: "Where is my skills directory?" Some Cursor versions read `.agents/skills/` instead, so move the folders there if `~/.cursor/skills/` has no effect.

Step 3, check that it worked. Type "Restate the goal before starting" in a chat. If the AI restates the task and stops to wait for your confirmation, the skill is active.

### Option 2: skip the install and let it read the file

Paste the whole `skills/crisp-anti-drift/SKILL.md` into the chat, or put it in your project rules file (`CLAUDE.md`, `AGENTS.md`, `.cursorrules` and so on), then say "follow these rules". Good for a one-off.

## How to use

Once installed, you can trigger a skill in two ways.

**Say a trigger phrase.** Each skill lists Chinese and English trigger phrases in its `description`. The AI picks the right skill on its own. Common ones:

| Skill | Chinese triggers | English triggers |
|---|---|---|
| `crisp-anti-drift` | 先别着急执行、复述目标、确认后再动手、你理解我的意思吗 | restate the goal before starting, anti-drift |
| `crisp-deepen` | 我词穷、我不知道怎么说、专家会怎么做、有什么我没想到的 | I lack the vocabulary, deepen my request |
| `crisp-reverse-interview` | 我脑子有点乱、你先问我、每次只问一个问题、什么算不合格 | interview me, ask me one question at a time |
| `crisp-moonshot-goal` | 不要小修小补、给我证据、列三个反例、怎么证明有效 | prove it works, show me the failure modes |

**Name it directly.** If your tool supports `/skill-name`, type `/crisp-anti-drift`. If not, say: "Use the crisp-deepen skill on this sentence: ..."

## A full example

You say:

> Make this script handle batch runs. I need it tomorrow.

An AI without the skill usually starts editing code. An AI with `crisp-anti-drift` replies first and then stops:

> Goal: tomorrow you can run the whole batch yourself without babysitting the terminal.
> Problem: the script takes one path at a time, you have dozens to get through, and doing it by hand will not finish.
> Steps: (1) read only, write down the input contract the script actually expects (no code changes); (2) add a folder argument and a loop, single-file usage unchanged; (3) run it on two real files and show you the output, and you decide before step 3 starts.
> Assumed: about a few dozen files, all the same format; "tomorrow" means a real run, not a demo.
> Not doing: no changes to the parsing logic, no parallelism.
> Confirm, or correct an assumption and I will re-plan.

Now you do one of two things: say "go", or correct one line, such as "not dozens, three thousand, and the formats are mixed". Either is cheaper than finding out after the rewrite that the AI aimed at the wrong target.

## FAQ

**Does it work in Chinese?**
Yes. All four skills ship with Chinese and English templates. Speak Chinese and the AI answers in Chinese.

**Will it slow me down?**
`crisp-anti-drift` adds one round of confirmation on purpose. Do not use it for a typo or a copy tweak. The skill states when it should not fire.

**Does it change my code or my machine?**
No. Skills are Markdown instructions. Among the four, `crisp-anti-drift` is explicitly read-only: during the restatement round it touches no files.

**Do I need all four?**
No. Install what you use. They do not depend on each other. If you install one, start with `crisp-anti-drift`, it applies to the most situations.

**Is this Claude Code only?**
No. Any tool that reads `SKILL.md` works, including Claude Code, Cursor, Codex CLI and WorkBuddy. For tools without skill support, use Option 2.

**Who wrote these?**
`justcrisp`. Each skill states its version and the MIT license in the `SKILL.md` header.

## License

MIT. Use it, change it, ship it commercially, keep the copyright notice. See [LICENSE](LICENSE).
