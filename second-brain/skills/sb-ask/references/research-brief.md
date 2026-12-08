# The research step

Load this once the person has answered the follow-ups. It covers five things, in the order they happen:

1. Decompose the goal by first principles (decides what to search)
2. Launch the research subagents in parallel
3. Run read-only checks on this machine, at the same time
4. The verification pass, between research and writing
5. The fallback when the web cannot be searched

The principle for the whole step: **first principles frame the question, the experience of people who have done it fills in the answer, first principles filter it again.**

## 1. Decompose before searching

Before any search, break the goal down: **which few things must be true for the result this person wants to happen?** Write three or four of them. Each one becomes a thing to research, and later becomes a line in the first principles section of the answer.

Example. Goal: more walk-in customers for a neighbourhood shop from social posts. What must be true: (a) nearby strangers see the post, (b) they understand in two seconds what is sold and where, (c) the owner can keep posting on the time available. So the research looks for how reach to nearby non-followers works, what the first seconds of a post need, and why owners stop posting. It does not look for "the best editing tricks", which none of the three depends on.

Why decompose first: without it the search terms are just the person's own words, and the results are whatever is most popular for those words, not what decides their outcome.

Use the same list a second time when the research comes back: for each practice found, ask whether it still holds under this person's conditions (their time, budget, scale, country). A practice that works for a team of five may fail for one person with two hours a week. Drop it or say so.

## 2. The research subagents

Research runs on every invocation. Launch the subagents as general-purpose subagents **in one message, so they run in parallel**. Each uses the built-in web search and web fetch tools. The person does nothing during this step.

| Subagent | What it researches | Feeds answer sections |
|---|---|---|
| A, how others do it | The concrete practice of people who do this well today, and where the people who gave up went wrong | 4 (market practice), 5 (why it works or fails) |
| B, solutions and tools today | Which routes exist right now, each with its price, limits, and dates | 6 (what AI can take over), 7 (options and the pick) |
| C, local facts (optional) | Rates, regulation, or market conditions specific to the person's country or city | Wherever its facts land, usually 5, 7, and 8 |

Add C only when the answer turns on local facts that general sources will not carry: local price levels, a tax or licensing rule, a filing deadline. Most questions need only A and B.

If subagents are not available in this environment, run the same research yourself, A then B, under the same brief rules. Do not skip it.

Each subagent starts with no knowledge of this conversation. The brief is everything it knows.

**While they are out, wait for their results.** Run the machine checks from part 3 in the meantime, then wait. Do not schedule a wake-up, set a timer, or poll: the results come back to you on their own. Do not start writing the answer from memory while waiting, and do not write any section until every subagent has reported.

### The six must-haves of every brief

1. **Give situation cues, not premises.** Write who the person is, what result they want, and what conditions they work under. Do not write the conclusion into the task. "Find the best Claude Code workflow for X" has already asserted that Claude Code is the answer, and a researcher handed a premise returns it confirmed. Write "a one-person shop wants X, has Y, two hours a week: how do people in that position get X done today?"
2. **Hunt for failures and contradictions on purpose.** Ask specifically for accounts of people who quit and why, and for places where sources disagree. Success stories are over-published. The failures are what protect this person.
3. **Every finding carries its source and date, labelled "seen in source" or "inferred".** Tool or price information older than 12 months is flagged old. Why: tools and prices change within months, and an inference presented as a finding is how confident wrong statements are born.
4. **"Evidence is thin" and "none of these fit" are legal reports.** Say so in the brief in those words. A researcher who believes it must return something useful will stretch weak material.
5. **Report findings only, no recommendations.** The synthesis belongs to the main session, the only one that knows this person. A recommendation made without knowing them is a guess with a confident tone.
6. **Every money, law, or tool number carries the source's original sentence, verbatim, and is labelled "opened the page" or "search snippet only".** The quote stays in the source's language, untranslated. Why: a number separated from its sentence loses its direction, unit, and conditions, and a snippet is not the page.

### The brief template

Fill the bracketed parts and paste the whole thing as the subagent's task. Do not paste the conversation.

```
You are researching on behalf of one specific person. Report what you find.
Do not recommend anything: someone else, who knows this person, decides.

THE PERSON
- Who: [one line: what they run, size, country or city]
- The result they want: [the outcome in their terms, and what counts as success]
- Conditions: [who does the work, hours per week, budget, equipment, skill level]
- Already tried: [what, and where it stopped]

YOUR QUESTION
[A: How do people in this position actually get this result today, and
    where did the ones who gave up go wrong?]
[B: What routes exist today for getting this result, including routes
    that use no AI at all, and what does each cost and limit, as of when?]
[C: What are the local rates, rules, or conditions in <place> that bear
    on this, as of when?]

WHAT MUST BE TRUE FOR THE RESULT (research around these)
1. [...]
2. [...]
3. [...]

RULES
1. Look deliberately for failures: people who tried this and stopped, and
   why. Look for places where sources contradict each other and report
   both sides.
2. Every finding needs a source URL and the date the source was published
   or updated. If a page has no date, write "undated".
3. Label every finding "seen in source" or "inferred". If inferred, say
   from what.
4. Flag any tool, price, or feature information older than 12 months as
   OLD.
5. For every number about money, law or regulation, or what a tool can do
   (prices, discounts, limits, thresholds, deadlines, error rates), copy
   the source's original sentence word for word, in its original
   language. Do not translate or paraphrase the quote.
6. For each such number, say whether you OPENED THE PAGE and read it
   there, or saw it in a SEARCH SNIPPET ONLY. Open the page whenever you
   can.
7. "The evidence is thin", "I could not find this", and "none of these
   fit this person" are valid results. Report them plainly. Do not fill
   gaps with general knowledge. If you add something from your own
   knowledge, label it "from prior knowledge, not checked".
8. If web search or web fetch does not work for you, stop and say so in
   the first line of your reply. Do not answer from memory as if you had
   searched.
9. Someone is waiting on this. Aim to report within about 6 minutes:
   opening the 5 to 8 most relevant pages properly is worth more than
   skimming 20. When you have enough to answer the question with
   sources, stop and report. Say what you did not get to.

RETURN FORMAT
## Findings
F1. [the finding, one or two sentences]
- Source: [title], [URL]
- Source date: [date or "undated"]  |  OLD: [yes/no]
- Access: [opened the page / search snippet only]
- Basis: [seen in source / inferred from ...]
- Original sentence: "[verbatim, original language]"
  (required for money, law, and tool numbers)
F2. ...

## Failures and why people stopped
(same fields per item)

## Contradictions between sources
[claim, source X says, source Y says]

## Looked for and did not find
[what you searched for that produced nothing reliable]

## Searches run and pages opened
[search terms, and the URLs you actually opened]
```

## 3. Read-only checks on this machine

Run these yourself in the main session while the subagents are out. Run them **only when the question touches what AI or Claude Code can do**. A question that has nothing to do with AI needs no machine check.

Why they exist: whether Claude Code can do a job on this person's computer is a fact about this computer, not something the web knows. One read-only command often settles what an hour of searching cannot, such as a tool being installed but built without the one feature the job depends on.

**What to check.** Work out which tools the likely routes depend on, then look at:

- Is the tool present, and which version (`which pandoc`, `python3 --version`, `node --version`)
- Can the installed copy do the specific thing the job needs (`python3 -c "import openpyxl"`, a tool's own list of supported formats or features, filtered with `grep`)
- The basics the job leans on (operating system version, free disk space with `df -h`)
- If the person pointed at a folder of their material: how many files, which formats, how big (`ls`, `file`, `du -sh`). Look at names and sizes. Do not open or read the contents of private files.

**Report what the recommended tool can use, not what happens to be on the disk.** A file or program that belongs to another application does not count as available. A speech model sitting inside some other app's private folder, a runtime bundled inside an editor, a tool installed for a different user: finding one of these is not the same as the route in the answer being able to use it. For each check, the question is "can the tool this answer recommends call this, from where it is, as it is?" If you cannot tell, record what you saw and where, and mark the capability untested. Also note the exact version or model size you found, since capability figures differ between them.

**The line you do not cross.** ⛔ Read-only means nothing on the machine is different afterwards:

- No installing, upgrading, or downloading (`brew install`, `npm install`, `pip install`, `curl` to fetch a tool)
- No `sudo`, no editing configuration, no logging in to anything, no creating files other than the answer itself
- No running the person's material through a tool "just to try"

If a check would need any of these, do not run it. Record the capability as untested. Installing waits until the person has read the answer and said yes.

**Where the results go.** Into the "what AI can take over" section, each capability claim marked one of two ways:

- **已在本机验过** (verified on this machine): you ran a check and saw the result. Say what you saw, for example "pandoc 3.1 is installed" or "not installed".
- **未试** (untested): everything else, including anything you only read about.

If the checks show the main route needs a tool that is missing, estimate the setup time honestly. The "how to start" section depends on that number.

## 4. The verification pass

Run this after the research returns and **before writing a single section**. It is a separate step on purpose: research can be accurate and the answer still wrong, because the damage happens when a source sentence is compressed and translated into the answer.

**Build a short ledger.** List every number you intend to use that concerns money, law or regulation, or a tool (prices, discounts, limits, thresholds, deadlines, quotas, accuracy figures). **Counts are numbers too:** "changed N times", "N out of M", "three of the five tools" go in the ledger and need a source like any other figure. If you arrived at a count by tallying a researcher's list yourself, tally it again from that list and write the count the list supports, or leave the count out. For each one, find the original sentence in the research report and check that your sentence means what it means. Matching the digits is not enough. Check:

| Check | The trap |
|---|---|
| Direction | "30 to 50% off" means the price drops by that much. In Chinese that is 便宜三到五成, or 打五到七折. Writing 打 3 到 5 折 reverses it |
| Unit and period | Per month or per year, per user or per account, before or after tax, which currency |
| Who it applies to | A threshold or exemption has conditions. A limit belongs to one plan, one version, one product tier. Do not carry it to another |
| Above or below | "Up to", "from", "at least", "more than", "under": each one flips what the number allows |
| Scale words | Million and billion against 万 and 亿 |
| Date | A number true last year is stated with its date, or left out |
| The source itself | Cite only pages a researcher actually opened. Never attach a number to a page nobody read |
| What kind of number it is | When the source calls a figure an assumption, an example, an estimate, a projection, or a rule of thumb, the answer calls it the same thing. A planning assumption of "2%" written as if it were measured data is a wrong statement, even with the right digits and the right source |
| A schedule, not one value | When a rule or price changes on a timetable (one figure this year, another next year), give the value that applies on the answer's date and the next change with its date. Quoting only the earliest figure in the source misleads a reader who acts next year |
| Currency and unit on the page | Every price is written with its currency and what it buys: "US$0.24 per minute of audio", never a bare "0.24". If the source is in a foreign currency, keep that currency. A converted figure may sit beside it, marked as approximate with the date |
| The version on this machine | An accuracy, speed, or limit figure belongs to one model, size, or version. Use the figure for the one actually on this machine or the one the answer recommends. If only a figure for a different one exists, say which one it is for, or leave it out |

**Then check the answer against itself.** Do this once more on the finished draft, since these errors appear during writing:

- **Every number that appears twice is identical.** A count, price, date, or duration stated in one section must be the same in every other section, in the table, and inside any paste-ready prompt or ready-to-send message. "The first 10 customers" in one place and "12 places" in another is an error even if both came from good sources. Search the draft for each key number and compare.
- **A named quantity has one value everywhere.** The full price, the launch price, the number of seats, the deadline: each is one figure for the whole answer. If section 0 says the full price is one amount, no other section may use a different full price.
- **Never invent a base to make a source's percentage fit.** If a source says early buyers typically get a certain percentage off, apply it to the answer's own full price and show the result, or state the source's range without doing the sum. Do not introduce a second, higher "full price" so that the discount works out to the figure already chosen.
- **Every price carries its currency and unit**, in every place it appears, including table cells.
- **The bottom line, the pick, and the first step agree** on which route is recommended and on how long setup takes.

**The snippet rule.** A number labelled "search snippet only" may not go into the market practice, AI capability, or options sections (4, 6, 7 in the full numbering) as a checked fact. You have three choices: open the page yourself now and confirm it, mark the number 未核原文 in the answer (in English: "not checked against the original"), or leave it out. Leaving it out is usually right.

**When a number will not verify.** If the original sentence is missing, ambiguous, or says something different from what you were about to write: drop the number, or state what the source actually says in its own terms. Never smooth it into a cleaner claim.

Also apply the first-principles filter from step 1 here: discard practices that do not survive this person's conditions.

## 5. When the web cannot be searched

Signs: the search or fetch tool is denied or errors, or a subagent reports in its first line that it could not search.

1. If a permission prompt was declined, tell the person once, in one line, that research needs web search and web fetch allowed, and ask whether to try again.
2. If it still cannot search (the account or environment does not support it), **do not pretend.** Carry on, and put a plain statement at the very top of the answer, under the date line, in the person's language: 「这次没有查到网络资料, 以下内容凭旧知识写成, 没有经过核对。」
3. Write all the sections anyway. In the market practice, AI capability, and options sections, every price and tool fact is marked as from memory and unchecked. Machine checks still run, since they do not need the web.
4. The uncertainties section is still written, and it leads with this: nothing was checked online, and prices, tool features, and regulations are the first things to verify before acting.
5. The closing "what was researched" block says that no web research ran. It lists no sources that were not opened.

If only one subagent failed, say which part of the answer rests on research and which does not.
