# Restating the question and the one round of follow-ups

This is the only time the person has to type anything after their question. Make it cheap to answer and make every question count.

Write this message in the language the person used.

## The message has two parts

**Part 1, the restated question.** One or two sentences that begin with the equivalent of "我理解你要的是" ("Here is what I understand you want"). Fill in what the rough question left out with your best guess, and make the guess visible so the person can correct it in a word.

- Good: 「我理解你要的是: 让 Claude Code 帮你处理客人每天重复问的 WhatsApp 问题, 省下你自己回的时间。」
- Bad: 「你想知道 Claude Code 能不能回 WhatsApp。」 This only repeats their words. It gives them nothing to correct.

**Part 2, at most three follow-ups.** Numbered, short, answerable from memory in one message.

Do not answer the question in this message, and do not start researching yet. An answer given before the follow-ups is aimed at a guess.

## The three generic follow-ups

| Follow-up | What it finds out | Why it is asked |
|---|---|---|
| Purpose | What the result is for, and what counts as success | The same request has different right answers for different purposes |
| Current situation | What they already have, who will do the work, how much time or money per week | A route that needs ten hours a week is wrong for someone with two |
| What was tried, and where it stuck | What they already attempted and why it stopped | Otherwise the answer recommends the road they already failed on |

The third one is already two asks (what, and where it stopped), so it is full as it stands: 「之前试过什么? 卡在哪里?」 Nothing else may ride on it. Not which software they use now, not whether they tried AI. If the person has clearly tried nothing, it is one ask and has room for one more.

## The rules

1. **At most three follow-ups.** Fewer is fine when the rough question already covers one.
2. **Each follow-up holds at most two asks.** An ask is one thing the person has to supply. "How many messages a day, and who replies to them now?" is two. Why: questions swell quietly, the person ends up writing an essay, and the one fact that mattered most still goes missing. This rule is the one most often broken, so it has its own count, below, that you run before sending.
3. **One of the three must be specific to this topic.** Ask yourself: "which single fact about this topic, if it changed, would change my answer?" Ask for that fact. It replaces whichever generic follow-up is least useful for this question, so the total stays at three.
4. **Never ask what the rough question already stated.** If they said they tried something, do not ask what they tried. If they named the purpose, the purpose slot goes to something else.
5. **One round only.** If an answer comes back thin, do not ask again. Carry on, write your assumption into section 1 of the answer, and name it in the uncertainties section.
6. **If the person skips the follow-ups** ("just answer"), do not insist. State the assumptions you are making in one line, then proceed the same way.

## The count, before sending

Do this on the drafted message every time. It takes ten seconds and it is mechanical on purpose.

1. For each numbered item, count the asks: every question mark, plus every extra request tucked in without one (a bracket such as 「(大概多少人)」, an 「还有…」, an "and also"). A bracket that only offers choices to pick from, such as 「(纸, Excel, 收银系统)」, is not an ask.
2. Any item with three or more is over. Cut it down to two. Do not move the extras into another item or add a fourth item.
3. What to keep: the asks whose answer would change the recommendation. What to drop first: anything the research can find out, anything you can reasonably assume and state in section 1, and detail that only refines an answer (exact durations, exact tool names).
4. Count the items: three at most. Count the asks in the whole message: six at most.

| Over the limit | Count | Trimmed to two |
|---|---|---|
| 「一天大概多少则讯息? 谁在回? 一则大概要回多久?」 | 3 | 「一天大概多少则讯息? 里面有几成是同样那几个问题?」 |
| 「现在用什么工具记? 之前试过让 AI 帮忙吗? 如果试过, 卡在哪里?」 | 3 | 「之前试过什么? 卡在哪里?」 |
| 「你手上有什么? 有没有现成的客户名单 (大概多少人)? 之前卖过吗? 卡在哪里?」 | 5 | 「有没有现成的客户名单? 大概多少人?」 and let the separate "tried" item carry the rest |

## The test for every follow-up

Before sending, check each question against this: **if the person answered it the opposite way, would the answer I write be different?** If not, the question is decoration. Cut it or replace it.

## Finding the topic-specific question

The topic-specific question usually sits in one of these places:

- **Volume or scale.** The number that decides whether automation is worth building at all.
- **The shape of the material.** What the input actually looks like, which decides what a tool can do with it.
- **A threshold.** When a rule or a price changes at a line (a registration or tax requirement that starts above a certain yearly revenue, a plan that costs more past a number of users, a licence needed above a headcount), ask for the fact that says which side of the line the person is on. This comes first whenever one exists: guess it wrong and the answer is wrong, not just less tailored. Asking which country and what kind of company is not enough if the rule turns on revenue. Ask the revenue, as a rough band.
- **A hard ceiling.** Capacity, a deadline, a legal status, a contract the person is locked into.
- **Where the value sits.** What one customer, one order, or one hour is worth, which decides how much effort a route can justify.

### Good and bad examples

| Rough question | Good topic-specific follow-up | Why it is good | Bad follow-up | Why it is bad |
|---|---|---|---|---|
| 「Claude Code 可不可以帮我回复客人的 WhatsApp?」 | 「一天大概多少则讯息? 里面有几成是同样那几个问题?」 | 20 a day of mixed questions and 300 a day of the same five lead to opposite answers | 「你对 AI 回复客人有什么看法?」 | No answer to it changes the recommendation |
| 「我想请第一个员工, 不知道从哪里开始」 | 「你想交出去的工作, 是每天差不多一样的, 还是每次都要判断?」 | Repeatable work can be written down and handed to a junior. Judgment work needs someone senior, or should stay with the owner | 「你的公司文化是怎样的?」 | Too wide to answer in a line, and it does not move the answer |
| 「我不会投广告」 | 「一个新客人第一次大概跟你买多少钱? 会不会回头再买?」 | The value of a customer sets how much an enquiry may cost, which rules routes in or out | 「你想在哪个平台投?」 | That is what the research is supposed to work out for them |
| 「我想请外国员工, 不知道从哪里开始」 | 「公司现在大概多少个本地员工? 属于哪一个行业?」 | Hiring quotas and eligibility usually turn on headcount and sector, so these two facts decide whether the route is open at all | 「你的公司是什么类型的?」 | It sounds relevant but misses the facts the rule actually turns on |
| 「Claude Code 可以帮我管库存吗?」 | 「现在库存记在哪里 (纸, Excel, 收银系统)? 大概多少个品项?」 | 40 items on paper and 2,000 items inside a point-of-sale system are different projects | 「你觉得库存管理重要吗?」 | Answerable only with yes |

Notice what the bad ones share: they ask for opinions, they ask the person to do the research, or they are so general they would fit any topic.

## A complete example of the message

Rough question: 「Claude Code 可以帮我管库存吗?」

> 我理解你要的是: 不用再靠人手点货和记忆, 随时知道每样东西还剩多少、什么时候该补货。先确认三件事, 一则讯息回我就可以:
>
> 1. 你最想解决的是哪一个: 常常断货, 还是压太多货? 做到怎样你会觉得成功?
> 2. 现在库存记在哪里 (纸, Excel, 收银系统)? 大概多少个品项?
> 3. 之前试过什么方法? 卡在哪里停下来的?

Here the topic-specific question (2) took the place of the generic "current situation" question, because for stock control the place the records live decides nearly everything.

## After the person answers

Say one line, in their language, that research will take about 5 to 10 minutes (「我去查, 大概要 5 到 10 分钟」), then begin. Give the honest range: a person who was told "a moment" and waits eight minutes assumes something broke.
