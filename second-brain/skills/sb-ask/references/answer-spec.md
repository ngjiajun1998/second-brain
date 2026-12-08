# The answer: ten sections

Load this after the verification pass. It defines what the answer contains, how long it is, how to test it, and where it is saved.

## Language

Write the answer in the language the person wrote in. Section headings may stay bilingual as shown below (Chinese with the English name in brackets), which helps a reader who mixes both. For an answer in English, use the English names.

## The order, and why it is fixed

Understand first, then see what others do, then choose, then start. Each section leans on the ones before it: the first principles are the yardstick used in every later judgment, and the starting step only makes sense once a route has been picked. Do not reorder.

## Header

```
# <a title that names this person's actual question>
查于 YYYY-MM-DD
```

In English: "Researched on YYYY-MM-DD". Take the date from the system (`date +%F`), never from memory. The date is there because prices, tools, and rules go stale, and a reader returning in three months must be able to see how old the answer is.

## The sections

| # | Section | The reader's question it answers | Good | Filler | Length | Budget |
|---|---|---|---|---|---|---|
| 0 | 一句话答案 (Bottom line) | What is the answer to what I asked, and what do you suggest? | Answers yes, partly, or no outright, with one clear recommendation | "It depends" | 3 lines | 80 |
| 1 | 题目 (The real question) | Did you understand me? | States the purpose, the conditions, and the sticking point | The original sentence reworded | 2 to 3 lines | 80 |
| 2 | 第一性原理 (First principles) | What actually decides the result? | Each item carries a "所以" (so) that rules out or ranks an approach for this person | "Content is king" | 3 to 4 items | 180 |
| 3 | 认知地图 (Concept map) | Which ideas must I understand to judge for myself? | Each term in one sentence plus its effect on this person, and one common misconception | A glossary | 4 to 6 lines | 180 |
| 4 | 市场做法 (Market best practice) | What do people who do this well actually do now? | Concrete practices with numbers and sources | "Stay consistent" | 3 to 5 items | 160 |
| 5 | 成败因素, 所以我们 (Why it works or fails, so we) | Why do some succeed and others quit, and which rules should I hold? | Specific causes of failure, closed with three rules | "Keep at it" | 3 that work, 3 that fail, 3 rules | 190 |
| 6 | AI 能接手哪几段 (What AI can take over) | What can Claude Code do here, do only passably, and not do? | Three bands, what must be installed, what was verified on this machine | "AI can greatly improve efficiency" | 4 lines | 120 |
| 7 | 解法比较与选择 (Options and the pick) | Which routes exist, which one, and why? | A table of routes, one clear pick, the condition for switching | "Each has pros and cons" | Table plus 3 lines | 180 |
| 8 | 怎么开始 (How to start) | What do I do today, this week, and how do I know it is working? | A first step that fits in 30 minutes, and a checkpoint with a date or a count | "Make a plan" | 3 steps plus 1 line | 200 |
| 9 | 还不确定的, 与保质期 (Uncertainties and shelf life) | Which claims should I not fully trust, and when do I recheck? | Names the specific claims | "For reference only" | 2 to 3 lines | 80 |
|  | 这次查了什么, 来源 (What was researched, sources) | What did you look at, and can I check it myself? | Research scope, date, numbered sources | | A list | not counted |

**Budget** is in Chinese characters and counts everything in the section, including table cells and the paste-ready prompt. The ten budgets add up to about 1,450. They are ceilings to write towards, not minimums to fill: a section that says what it must in fewer characters is finished.

Only section 7 uses a table. Every other section is short bullets or lines. A second table makes the answer look thorough and read slowly.

## Rules for particular sections

### Section 0, bottom line

Answer the question that was actually asked, in its own terms, in the first line. If they asked "can it", the first word is yes, partly, or no. Then one recommendation. Three lines at most: a reader who stops here must still leave with the answer.

**When the conclusion rests on a fact you assumed, state the condition in the same sentence.** This matters most for thresholds: do not write "you probably do not need to register". Write "if your yearly revenue is under X, you do not need to register; above it, you do", with the real figure and its source. A reader who stops at the bottom line must be able to tell whether it applies to them.

### Section 2, first principles

These come from the decomposition done before research, refined by what the research found. Each item must end in a consequence that removes or ranks an option for this person. An item that is true but changes nothing does not belong. Mark an item as your own inference when no source backs it.

### Section 6, only when the question involves AI

Include this section only when the question is about what AI or Claude Code can do. When the topic has nothing to do with AI, drop the section completely and **renumber what follows so the reader sees a continuous 0 to 8**: options becomes 6, how to start becomes 7, uncertainties becomes 8. Never leave a gap in the numbering, and never write "section 6 does not apply". A reader who sees a missing number assumes something was lost.

When it is present, write three bands: what Claude Code does well here, what it does only passably, and what it cannot do. Then a status line: what must be installed, and for each capability whether it is 已在本机验过 (verified on this machine, with what the check showed) or 未试 (untested). A capability you only read about is untested, however confident the source sounds.

### Section 7, options and the pick

- The table compares real routes on what this person cares about: their time per unit, the money, who it suits.
- **One row must be a route that uses no AI.** The person should see what they are choosing against, and sometimes the plain route wins. When the topic has nothing to do with AI in the first place, this row becomes **the cheapest or free route** instead.
- Below the table, three lines: **the pick** (one route, not two), **why**, tied to this person's own constraint, and **the switch condition**: the specific observation that should make them change routes.
- Every price in the table has a source number and passed the verification pass. A price that could not be verified is shown as not found or marked 未核原文, never estimated silently.

### Section 8, how to start

Three steps: today, this week, and a checkpoint.

- **The first step must be doable in 30 minutes** with what the person already has. A first step that needs a free afternoon does not get done.
- **Match the first step to the real setup time.** If total setup takes more than 30 minutes, the first step is the first 30-minute piece of setup, and the section states how long the full setup takes. ⛔ Never promise a first result in 30 minutes while the setup alone takes an afternoon. The two statements contradict each other, and the reader discovers it on day one.
- **When the first step uses Claude Code, include a prompt the person can paste as is**, in a code block, in their language, filled with their real details. Someone unsure how to ask should not be left to compose the request that starts the work.
- Nothing is installed by this skill. If the first step involves installing something, it is written as a step the person triggers, and the prompt asks for it openly.
- **The checkpoint has a date or a count**, and says what to do if it is missed.
- **Close with one line naming the one or two things most likely to bite in the first month.** These are the dull practical matters around the route that the research itself rarely surfaces: consent forms, refund rules, keeping personal and business money apart, who owns the account, data privacy. Name the ones that apply to this person's route. Label the line, for example 「第一个月最可能咬你的事」.

### Section 9, uncertainties and shelf life

Name the specific claims in this answer that rest on thin evidence, on inference, or on something untested, by pointing at them ("the price in route B", "the second item of section 2"). Then say which claims expire soonest and when to recheck, as a period ("recheck prices in three months"). Any assumption made because a follow-up was unanswered is listed here.

### Sources block

Close with what was researched (the scope, in one or two lines, and the date), then a numbered list of sources: title, URL, and the source's own date. List only pages that were actually opened. Citations in the body point to these numbers, for example [来源 3]. Statements that are your own inference are marked as such in the body (我推的) and carry no source number.

## Length

Target for the body: **about 1,300 to 1,600 Chinese characters.** Count only Chinese characters. English words, numbers, and the whole sources block do not count.

For an answer written in English or another alphabetic language, the equivalent is **about 850 to 1,050 words**, sources block excluded.

The per-section budgets in the table add up to about 1,450, the middle of this range. When the AI section is dropped, the body is about 1,330 and that is fine: do not spread its budget over the others. For an English answer, scale each budget by about two thirds to get words.

Drafts run long far more often than short, because every section feels worth one more line. So the length is measured, not estimated. See "Count and trim" below. Do not drop a section to save space, and do not pad to reach the floor.

## The one test for every sentence

**Would this sentence still be true if the topic were something else?** If yes, it is filler. Delete it.

"Consistency matters", "start small", "know your customer" are true of everything and therefore tell this person nothing.

**The hard rule:** every section contains at least one number, one name, or one consequence that is true only for this person. A section that cannot meet this has not been researched enough, or should be shorter.

## Four ways the answer fails, and the gate for each

| Failure | Gate |
|---|---|
| **Stale research** | The header carries the research date. Every tool fact and price carries its own date. Section 9 names which claims expire first |
| **Confident wrong statements** | Every claim has a source label or is marked as inferred. Numbers passed the verification pass. Claude Code capabilities are verified on this machine or marked untested |
| **Filler that fits any topic** | The swap-topic test on every sentence, plus the hard rule on every section |
| **Too long to use** | Section 0 gives the conclusion in three lines. Every section has a budget, and the body is counted and trimmed to 1,600 or under before it is shown. The first step in section 8 can be done today |

Run the four gates on the finished draft before showing it.

## Count and trim, before anyone sees it

Write the finished draft to its file first (see "Delivering and saving" for where), then measure it. Do not judge length by eye.

```bash
python3 -c "import re,sys; t=open(sys.argv[1],encoding='utf-8').read(); b=re.split(r'\n[#*> ]*这次查了什么', t)[0]; b='\n'.join(b.split('\n')[2:]); print(len(re.findall(r'[\u4e00-\u9fff]', b)))" "<path to the saved answer>"
```

This counts Chinese characters from after the title and date lines up to the sources heading, which is how the target is defined. For an English answer, count words in the same span instead (`wc -w` on the body).

- **1,300 to 1,600: done.** Show it.
- **Over 1,600: trim, save, count again.** Repeat until it is inside the range. Cut in this order:
  1. The sections furthest over their budget. The concept map (3) and why it works or fails (5) are the usual ones: cut the concept map to the terms this person will actually meet this month, and cut each list in section 5 to exactly three short items.
  2. Any sentence that fails the swap-topic test.
  3. Anything said twice. A point made in first principles does not need restating in the rules or the pick.
  4. Table cells written as sentences. A cell is a number or a few words.
- Never trim by removing a source label, a date, a currency, a condition on a threshold, the switch condition, the paste-ready prompt, or the first-month line. Those are the parts that keep the answer correct and usable.
- **Under 1,300:** check whether a section is missing its number, name, or person-specific consequence. Add that. Do not add general sentences.

## The 所以 check on section 2, before anyone sees it

Run this on the saved draft together with count and trim. Read each first-principles item on its own and check two things:

1. **It contains the literal word 所以** (in an English answer, "so"). A consequence that is only implied, or put in a following sentence without the word, does not pass: the word forces the consequence to be written.
2. **What follows 所以 rules out or ranks a route for this person.** It names something they should not do, or says which of two things comes first. A 所以 that only says something "matters" or "is important" does not pass.

| Does not pass | Why | Passes |
|---|---|---|
| 「看完要有很短的下一步。没有这条路, 观看变不成询问。」 | No 所以, and no route is ruled out | 「看的人只会做一个动作。所以结尾只放一个 WhatsApp 按钮, 不放『私讯我』加网址加电话三选一。」 |
| 「你一周只有 2 小时。所以时间很重要。」 | The 所以 ranks nothing | 「你一周只有 2 小时。所以每条要花一小时以上的做法先排除, 不管效果多好。」 |

If an item fails either check, rewrite that item. If no honest consequence for this person can be written, the item is not a first principle for this answer: delete it, as long as three remain. Count again if the rewrite added length.

## Delivering and saving

1. **Show the full answer on screen.** All of it, not a summary with a pointer to the file. Show the trimmed version, the same text that is in the file.
2. **Save the same text as one markdown file.** The answer carries dates and sources, so the person will come back to it.
   - If the person's workspace has its own rules for where notes or research go (look in the workspace's instruction file, such as `CLAUDE.md`), follow those rules, including their naming convention.
   - Otherwise save in the current folder, with a name built from the topic and the date, for example `ask-walk-in-customers-2026-01-15.md`.
   - This skill has no filing logic of its own. Do not create folder structures or invent a filing system.
3. **Say where the file is**, in one line, after the answer.
4. If the person wants to turn the answer into a project and has `sb-project-consultant` installed, that skill takes the saved file from here. Mention it in one line at most, and only if the answer points at multi-week work.

Then stop. ⛔ Do not append advice on how to phrase questions, a comparison of their question with a better one, or a list of further things you could research. The answer is the product. If the person asks a follow-up about the answer, answer it normally.
