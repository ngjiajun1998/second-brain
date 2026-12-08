# The opening checks

Step zero plus five checks. **All of them run before any advice, every run, including the run where the owner says "just tell me if I should scale ad 3".**

They exist because this Base can be stale, half-fed, duplicated, or renamed and still return numbers that sum, format, and read as facts. Nothing here raises an exception. The checks are the only thing standing between a broken Base and a fluent analysis of nothing.

---

## Step zero: the schema probe

**Before any check runs, resolve every table and every field this session will touch, by name.**

`table_id` regenerates when a Base is copied. Names are the only stable handle. The table inventory is in the owner's IT-Systems note, one line per table; read it there.

**Resolve, do not assume.** Resolve the date on Leads and the volume threshold on Targets. The bundled 1.0.2 build uses `date` and `minimum-spend` respectively. Earlier Bases can differ. Look them up. If either is absent, say so and refuse the checks that depend on it (check 3 needs the threshold, check 5 needs the Leads date).

**A miss is a refusal, in these words or their equivalent:**

> Your Base does not have `<name>` on `<table>`. Without it I cannot tell you `<the thing it answers>`. Everything else below still stands.

⛔ Never substitute a similarly named field. ⛔ Never treat an unresolved name as an empty column. **A blank is unmeasured; a missing field is broken; a zero is a number. Those are three different things and you never merge them.**

**Why this is a gate and not a formality.** Five failure modes, all of which turn a name miss into a plausible number rather than an error:

| Failure | Possible result |
|---|---|
| Cross-table rollup whose result column is itself a formula or lookup | silent 0 |
| Rollup routed through a link field, over sync-written rows | can omit rows while the workflow fills links |
| Link field sharing its target table's name | the whole table's values concatenated, for every row |
| Two-stage `REGEXEXTRACT` that misses its target | blank, no error, no wrong number |
| Two datetimes compared for same-day equality without `TEXT()` | silent 0 or blank |

---

## Check 1: Sync age

**Computed from:** `last-synced` on the Ads table, which is one of the four columns the sync actually writes. **You compute the age yourself**, in this session, by comparing that timestamp to the current time. Cross-check it against the newest `date` in Ad Daily and say so if the two disagree.

Compute freshness using `last-synced` from Ads and the current time. Computed `sync-age-hours` fields can be stale. Keep day windows based on `TODAY()` and compare timestamps in the session when you need hourly freshness.

The bundled workflow writes the ad ID, ad name, effective status and last synced time. Check that the timestamps advance and that the newest daily row agrees with the configured schedule. Verify effective status against the configured Meta response before interpreting a blank or unchanged value. Use the schedule recorded in the IT-Systems note. For a daily sync, flag stale data above 36 hours and stop above 72 hours. For a twice-daily sync, use 18 and 36 hours. Stop if you cannot verify when the last data arrived.

If sync needs attention, give the owner the last verified time and the expected schedule. Check the run history and reconcile any partial rows with the setup guide before starting a manual run.

## Check 2: Capacity

**Computed from:** `capacity-index`, on whichever table the schema probe resolved it to (the IT-Systems note's table inventory names it; ⛔ do not assume). Above 1 means more leads are arriving than the team is working through.

**Threshold:** `> 1`. For the bundled 1.0.2 build, also read Account's `lead-count-7d` and `closed-leads-7d`. With arrivals and zero closes, suspend scaling and say how many arrived and that none were closed. In this case the capacity value is blank because the ratio is undefined.

⚠️ **Check 5 can void this check's input.** `capacity-index` is computed off human-entered Leads rows, so when check 5 fails, this number is stale in the same way and by the same amount. ⛔ Run check 5 before you act on check 2: if check 5 fails, say capacity is unmeasured this week rather than reporting a figure, and do not use it to choose between execution and content.

**Failure story.** SCALE advice on a team already over capacity buys leads that nobody answers. The money converts into `open-leads` and nothing else, and next week the numbers get worse in a way that looks like an ad problem, because cost-per-qualified rises while the ads themselves are unchanged. You will have caused the thing you then misdiagnose.

**Scope: the scaling half only.** The read continues. KILL verdicts still stand, cost diagnoses still stand, and a sales or content finding is still worth saying. What is suspended is every recommendation that adds volume.

**Refusal, spoken before the ad findings and not instead of them:**

> Your capacity index is <N>, which means <N times> more leads are arriving than your team is closing out. I am suspending every scale-up recommendation this week: adding volume on top of that converts budget into unanswered leads. **One thing to do today: <either cap the daily budget on the highest-volume ad to bring the index to 1, or add the handler>, and say which you chose.** The rest of the read follows, and next run I check capacity again before I let a SCALE through.

---

## Check 3: Volume, per ad

**Computed from:** the `verdict` field on each ad. INSUFFICIENT DATA means the engine declined to conclude because spend has not passed the threshold in Targets.

**Threshold:** whatever the Targets table declares. Resolve that field by name in step zero. ⛔ Do not invent one, and ⛔ do not lower the owner's own bar because the ad looks promising.

**Failure story.** Underneath the threshold, a single lead moves cost-per-qualified by tens of percent. An ad that looks like the best performer in the account on four conversations is noise wearing a costume. This is the same rule as "28 days not 7", applied to spend instead of time.

**Scope: that ad only.** Every other ad still gets a verdict.

**The asymmetry, and it matters:** a volume threshold blocks optimistic verdicts and never pessimistic ones. Below threshold you may not say SCALE. You may still say KILL, because an ad that has spent real money and produced nothing has already told you what you needed to know.

**Refusal, per ad:**

> <Ad name> does not have enough behind it yet to call. It has spent RM <X> against a threshold of RM <Y>, so it needs roughly RM <Y minus X> more at the current daily rate, about <N> more days. I am not giving it a verdict either way. <If applicable: its cost per qualified lead is currently RM <Z>, which looks good, and that is exactly the number a threshold exists to distrust.>

---

## Check 4: Duplicate rows

**Computed from:** the Ad Daily row key, which is `<ad-id>__<YYYY-MM-DD>`. Count rows per key across the last 14 days. **Any key with a count above 1 is a failure.**

⛔ **Page to the end before you add anything up.** `+record-list` caps every page at 200 rows and returns `has_more: true`, and raising `--limit` does not change that: a request for 1000 still returns 200 (whose closing instruction is **never trust a single page's count**). Keep calling with `--offset` until `has_more` is false, then sum. Seven days of thirty delivering ads is 210 rows, so an ordinary account crosses the cap. ⚠️ **A single page looks exactly like a complete answer**: no error, a plausible total, simply low.

⛔ **Counting one page here does the opposite of what this check is for**: it under-counts rows, so duplicates on later pages read as clean.

**Threshold:** exactly 1 per key. There is no tolerance band.

An add-only workflow can repeat a batch when triggered twice. The daily gate checks the account stamp before writes. Ads use a separate parent lookup and link backfill. Count both layers.

Whether the Base in front of you has either of them wired is not something the schema probe can tell you. **Run the count regardless**, and run it on both layers.

**The direction of the error is worth stating to the owner:** duplicates inflate spend, so every cost-per metric inflates and ROAS deflates. A duplicated Base tilts the entire read pessimistic. You will recommend killing ads that are fine.

Duplicate checks catch extra rows. Verify missing rows by comparing the date and ad count with Ads Manager and read the workflow's recorded day gate from the IT-Systems note.

**Scope: everything.**

**Refusal:**

> <N> days in your Ad Daily table have more than one row for the same ad. That triples the spend those days contribute, which pushes every cost figure up and every return figure down, so the whole read below would tilt toward killing ads that are actually fine. **One thing to do: open Ad Daily, sort by the row key, and remove the duplicate rows for <list the dates>.** Tell me when it is done and I will re-count before reading anything else.

⛔ **Do not delete them yourself.** Not because you cannot: `+record-delete` exists and works, batched at 200 ids per call. Because an analysis run is a read, and a read that quietly destroys rows in the owner's Base is the last thing they would expect from asking what their ads did this week. Hand them the step, and stop. If deletion ever becomes this package's job it goes through [changing-the-base.md](changing-the-base.md) as a declared migration, never as a session's own idea.

---

## Check 5: Human-side liveness

**Computed from:** the newest row in the Leads table, by that table's own date field (resolve the name in step zero). Compare it against the newest `date` in Ad Daily.

**Threshold, this skill's declared default:** the human side is stale when the newest Leads row is more than **3 days** older than the newest Ad Daily row. The gap is the signal, not the absolute age: a business with no ads running this week has no leads to enter and is not stale.

**Also check `replies`.** That column is not populated by the sync: the Meta reply action type was never confirmed, so it degrades to blank rather than to a wrong number. **A blank `replies` column means `reply-miss-rate` is unmeasured, not excellent.** ⛔ Never read a blank as perfect responsiveness.

**Failure story, and this is the one that produces the most confident wrong answer in the whole skill.** `qualified`, `is-qualified`, and the Leads rows are typed in by a human. The machine half keeps syncing perfectly. So spend keeps climbing, lead rows stop arriving, and `qualified-rate` sags smoothly. The shape that makes is **identical to a content problem**: clicks fine, qualification low, "you are attracting the wrong people". The truth is that nobody has done data entry since Tuesday. The owner then rewrites their ad copy to fix an admin gap, and next week it looks worse.

**Scope: every qualified-side number.** `qualified-rate`, `cost-per-qualified-28d`, `qualified-to-won-rate`, and `capacity-index` are all void. The pure ad-layer numbers survive: `ctr`, `cpm`, `frequency`, and `spend` come from Meta and do not depend on anyone typing. Say which half you are still standing on.

⛔ **While check 5 is failing, you may not call ANY verdict whose criteria include a voided number.** ⛔ Do not memorise a list of two: apply the rule. Every verdict above reads its fields off the criteria line in the classification playbook; if any of `qualified-rate`, `cost-per-qualified-28d`, `qualified-to-won-rate` or `capacity-index` appears there, that verdict is unavailable this week. Today that rules out **content, execution, marketing, sales, and the business-model verdict**, leaving the ad layer and the technical handoff, both of which read Meta-sourced numbers no human types.

**Refusal:**

> Your ad data is current to <date>, but the last lead anyone entered was <N> days ago, on <date>. Everything that depends on someone marking a lead qualified is therefore not measuring your ads, it is measuring your data entry: qualified rate, cost per qualified lead, close rate, and capacity index are all off the table this week. **One thing to do today: <name the person> enters the leads from <date> to now, and tells you when it is caught up.** I can still tell you what is happening at the ad level, because click-through, CPM, frequency and spend come from Meta and do not need anyone to type them. Next run I compare the two dates again first.

---

## Speaking order and passing checks

**Failures first, in check order, before any ad finding.** Two failures means two refusals, both spoken, before the read. ⛔ Do not bury a failed check under a heading at the bottom.

**When all five pass, say so in one line, not five.** "Data is current to yesterday, no duplicate rows, leads entered through Thursday, capacity at 0.7." The owner needs to know the checks happened, not to read them. And attach the honest caveat: this confirms no duplicate rows, not that no day is missing.
