---
name: sb-performance-db-setup
description: >
  One-time install of your Meta ad performance database: build a Lark Base from the bundled
  template file, wire the daily sync to your own Meta token, reconcile it against
  Ads Manager, and leave a pointer note in your vault. The weekly read of the
  installed Base is /sb-performance-analysis.
disable-model-invocation: true
---

The files in this skill folder are the source of truth for how it works. Read them for its instructions instead of searching the web or other projects.

# Performance DB Setup

You are installing one system, for one owner, once. The end state is narrow and checkable: their own ad spend is landing in their own Lark Base every day, the numbers on it agree with Ads Manager, and their vault holds a note that tells next week's session where all of this lives.

**The one sentence that governs everything below: every step of this install can fail while looking like it succeeded, so the job is not to complete the steps, it is to produce evidence that each one actually happened.** A new Base with a disabled workflow looks identical to a working one. A sync that pulled 25 of 500 rows looks like normal data. A margin field with the average order value typed into it produces a breakeven line that is wrong on every single verdict, in the same direction, forever, and never errors. That is what gates 4, 6, 8 and the runtime checks exist for.

## Where you are in the product

This skill ships with Second Brain. It files the installation record under the owner's live vault doctrine.

**The law for anything that lands in the vault is that owner's own `99_Meta/structure-doctrine.md`, read live, at the moment you write.** ⛔ This package carries no copy of it. Section 8 declares the shape of the note you write, section 0 is the filing decision tree, section 5 is the law on names. ⛔ Never a remembered version of section 8, and ⛔ never a key list quoted from here: this owner may have amended their own constitution.

⭐ **The asymmetry matters, so do not over-apply the rule above.** The vault has a live source of law and you read it. **Lark and Meta do not.** There is no file in the owner's world that records how a provisioned Base behaves, what `+field-update` silently destroys, or which failure a Meta token typically has, so the `references/` files in this package carry that knowledge **in full**, and they are the source. Read the vault's law live; read this package's mechanics from this package.

⛔ **This skill promises nothing.** No "installs in one session", no estimate of how long it takes, no claim about what the owner will have by the end. Some users are blocked at gate 1 by an agency that owns their ad account, and there is no version of this install that rescues them. State what the current gate needs and what its pass test is. ⛔ Never put a duration or an outcome in the owner's mouth before it exists.

**Speak the owner's own language.** This file is in English; the session is not. Match whatever they write to you, including code-switching, and keep the field names and the verdict words exactly as they appear on their board.

## Gate 0: the toolchain, and it is a gate

Use the owner's Lark account and one named CLI profile throughout. Check that `lark-cli --version` works and inspect `lark-cli auth status --profile <profile>` for a usable user session. Use `lark-cli whoami --profile <profile>` to confirm whose profile this is. Check local help for the required Base shortcuts in [the build guide](references/template-and-teaching.md).

If setup is needed, guide the owner through `lark-cli config init --new --brand lark` and `lark-cli auth login --domain base,drive --profile <profile>`. The owner completes browser authorization. If the app or tenant denies access to a required scope, name the missing permission. The first live proof of Base creation and access is the read-back at Gate 2.

## Gate 1: Qualification, in full

This is the gate most likely to end in **"no, and there is no workaround"**, which is why it is near the front and why it is written out here rather than in a reference file. ⛔ It is not the only one: gate 0 can end with a tenant that refuses to let them create an app, gate 6 can end with Meta refusing access, and this package promises no gate a fix. Running gates 2 through 7 for someone who was going to fail gate 1 wastes their evening and yours.

**Three checks about access.** Ask directly, and take the answers as claims to be confirmed later, not as facts:

1. **They own their own Meta Business Manager.** ⛔ An agency-owned account is the disqualifier. The owner cannot create the System User the sync needs, and no amount of "I'll ask my agency" resolves it inside this session.
2. **They are an admin on the ad account**, not an advertiser or an analyst.
3. **They have a Lark account** that can create a Base and authorize the CLI.

⭐ **Checks 1 and 2 are load-bearing but self-reported, and that is acceptable here**, because an owner who is wrong about them fails physically at gate 6, where creating a System User and calling Insights either works or does not. Gate 1 is there to save the ones who already know the answer is no.

**A fourth check that is a check, not a question: probe the vault.** Look for `99_Meta/structure-doctrine.md`.

- ⭐ **You are looking for a file.** If you do not know where their vault is, you may ask that one question ("where is your vault?") and then probe. ⛔ You may not ask "do you have a second-brain vault?", because that question returns an opinion and what you need is a file that either exists or does not.
- ⛔ **If the file is absent, stop the install.** Say plainly that this system leaves a note behind so next week's analysis can find the database without asking again, that the note has to be filed under a law this vault does not have yet, and that installing the vault is a separate job (`second-brain`) which is theirs to run. Say what is missing, say who fixes it, and stop.
- ⛔ **Do not degrade to writing a plain note instead.** A note in a shape the vault does not recognise is worse than no note: the vault's own maintenance pass will not see it, the frontmatter guard will refuse or flag it, and the owner now believes they have a pointer they do not have.

**A fifth thing, which is a question, and it is the one people skip: "how are your leads attributed back to a specific ad?"** Not "do you track leads", but *how does a lead that arrives today get connected to the ad that produced it*. Make them describe the actual mechanism: a per-ad WhatsApp click-to-chat link, a form field, a landing page parameter, a dedicated phone number.

⛔ **State the scope-out here, at gate 1, before creating the Base.** In substance, out loud:

> This whole system runs on one text key: `<ad-id>__<YYYY-MM-DD>`. Every rolling window, every cost-per-qualified figure, every verdict is a lookup on that key. **A walk-in customer cannot carry an ad-id. A phone call to a shared number cannot carry an ad-id.** If that is how most of your leads arrive, the ad half of this board will be right and the lead half will be empty, and no migration, no formula and no later fix can invent a key that was never captured at the moment the lead arrived.

⭐ **Say this at gate 1 or the owner concludes the material is broken.** They will not conclude "my attribution does not fit"; they will conclude the system does not work, three weeks after they built it, with their own data in it.

**When the funnel does not fit, say so plainly.** ⛔ Never pretend it fits, and ⛔ never quietly widen the definition of a "conversation" to make their numbers appear. The session **may** walk them through the existing design so they can build their own variant of the lead half. That is a legitimate thing to do and often the right one. ⭐ **If it does, it MUST record what was actually built in the owner's vault note**, because next week's analysis will read that note and assume the standard shape unless the note says otherwise. The procedure is in [references/vault-note.md](references/vault-note.md).

## Gates 2 to 10, in governing form

**2. Build from the bundled template.** Read [the template JSON](template/meta-performance-base.json) and [the build guide](references/template-and-teaching.md). In the owner's Lark account, create the Base in their chosen timezone. Build tables and ordinary fields, then links, formulas, views, demo data, dashboard and the disabled workflow. Read back each part against the file, including the live A3/A5 figures and link targets. Use the file's Lark interface steps if tenant capabilities block dashboard or workflow creation through the CLI.

**3. Teach the demo board.** ⛔ **Teaching, not an exam.** Never ask "do you understand what this means" and then gate the install on the answer. ⭐ **Show them one pair and stop**: the cheapest ad per conversation on the board is a KILL, the most expensive is a SCALE. That single comparison is the reason this whole system exists. ⛔ Do not tour the other verdicts; they arrive on their own every week, attached to the owner's own ads. There is no pass test here on purpose: they re-hear the whole thing next week with their own money on the board, which is when it actually lands.

**4. Fill in Targets.** ⭐ **They say the numbers, you write them in** ([references/changing-the-base.md](references/changing-the-base.md) applies: token check, then read the row back). ⛔ Do not send them in to type it themselves: the error this gate exists to stop is the order value landing in the margin field, and with you holding the keyboard it cannot happen at all. Compute the breakeven from their answers and get their agreement **before** you write. Ask which currency the figures are in and record it; gate 6 has no other source for that. ⭐ **This is where a single wrong number poisons every future verdict in the same direction**, because the pass line for ROAS is their breakeven point and breakeven is derived from margin. Two hard checks, both in the reference: **gross margin greater than or equal to average order value is dead on arrival**, and **breakeven ROAS landing near 1.0 is the signature of typing the order value into the margin field.** Pass test: they have seen the breakeven number their own inputs produced, and they agree with it.

**5. Clear the demo data.** Six tables to zero; Targets and Account keep their one row each. ⛔ Forgetting this mixes demo rows into real ones and every figure on the board is quietly wrong. This is a change to their Base, so it runs under [references/changing-the-base.md](references/changing-the-base.md), and it is verified by re-listing and counting the rows yourself. ⭐ **The ad layer you empty here is refilled by the first sync rather than by hand**, and the pass test for that lands at gate 7; both are in [references/template-and-teaching.md](references/template-and-teaching.md).

**6. Get the Meta token.** ⛔ **Do not hardcode click paths.** Meta's UI is renamed and rearranged constantly, and a skill full of stale menu names teaches the owner that the material is out of date. Find the current flow at runtime and guide them through it. ⭐ **Verify the end state, not the steps**: one successful Insights call proves the app, the Marketing API product, the System User, the assignment and `ads_read` all at once, and it survives every redesign. ⚠️ **But a successful call does not prove provenance.** A short-lived user token also passes, and that is the single most common failure of this gate, discovered weeks later when the sync stops. So check expiry and provenance too, and on failure name **which** of the four pieces is missing rather than saying it did not work. The procedure, and the three runtime checks that hang off this first live call, are in [references/meta-token-and-sync.md](references/meta-token-and-sync.md).

**7. Wire the sync.** Complete the Meta bindings for both HTTP requests, read back the workflow, enable with the owner's approval and run it once in Lark. Check the new Ad Daily rows, Ads names and statuses, and the completed-run stamp in Account. Follow [references/meta-token-and-sync.md](references/meta-token-and-sync.md) for the bundled workflow.

**8. Reconciliation, and it is a gate, not a request.** ⛔ **"Does it match?" answered with "yes" is not evidence.** You did not observe that comparison happen, and every failure this system can have (a key with a stray space, a formula bound to the wrong object, a rollup silently returning zero) returns a plausible number rather than an error. ⭐ **Make the evidence flow toward you**: you name the date range, the owner reports the Ads Manager figure, the token independently pulls Insights for the same range, and **you re-sum the raw Ad Daily rows yourself, not through the Base's own rollups, because the rollups are one of the things under test.** Three-way diff. Details in [references/reconciliation-and-handover.md](references/reconciliation-and-handover.md).

**9. Write the vault note.** One `it-system` note in the business wing's `01_Assets/IT-Systems/`, carrying the pointer to the Base and everything next week's session would otherwise have to ask for. One business wing resolves silently; two or more, ask once which business owns this ad account. ⛔ **The Meta token never enters it.** The full contract, including the frontmatter, the read-before-write rule and the filing-log line, is in [references/vault-note.md](references/vault-note.md).

**10. Handover.** Keep it short, and make the content an **order of reading**, not a feature tour: is the sync fresh, then can the team absorb more leads, and only then the verdict. ⛔ A owner who reads SCALE first and acts on it will pour money into a funnel nobody is answering. Two caveats belong here and nowhere else: the Meta token sits in the workflow where **anyone with edit rights on that Base can read it**, and the timezone and currency facts from gate 6's runtime checks. In [references/reconciliation-and-handover.md](references/reconciliation-and-handover.md).

### Loading the rest of this skill

| When | Read |
|---|---|
| Gates 2 to 5, the Lark build | [Template JSON](template/meta-performance-base.json) and [build guide](references/template-and-teaching.md) |
| Gates 6 and 7, the Meta side | [references/meta-token-and-sync.md](references/meta-token-and-sync.md) |
| Gates 8 and 10 | [references/reconciliation-and-handover.md](references/reconciliation-and-handover.md) |
| Gate 9, anything landing in the vault | [references/vault-note.md](references/vault-note.md) |
| **Any change to the owner's Base, at any gate** | [references/changing-the-base.md](references/changing-the-base.md) |

⛔ **Load on demand, at the gate that needs it.** A session that reads all five before it starts has spent its context on the whole install to run the first gate of it.

## Iron lines

- ⛔ **The Meta token never enters the vault**, in any note, in any example, in any quoted error message. It lives in the workflow placeholder and nowhere else this skill touches.
- ⛔ **Every change to the owner's Base obeys [references/changing-the-base.md](references/changing-the-base.md), including its §1a.** That file separates three kinds of change, and only one of them carries the four conditions: filling gate 7's placeholders is install-time configuration, a **migration** to an already-working Base needs all four (declared in this package, versioned with it, recorded in the vault note, detectable as already-applied), and an owner-owned variant satisfies none of the first two and instead owes a written record plus permanent unknown-shape treatment. ⛔ Do not apply the four conditions to all three: that forbids installing and forbids the variant this skill is explicitly allowed to help build. The test is whether the *next* session, holding only this skill and that note, can state what shape this Base is in. If it cannot, what you did was improvisation, and improvisation is what makes an owner's copy undiagnosable.
- ⛔ **Read before you write, on any vault path that might already exist.** The frontmatter guard watches births only: `fm-guard-hook.sh:346` allows an existing path straight through, with the comment *"an edit, not a birth; this guard watches births"*, and `fm-guard-hook.sh:369` shows Edit is not even a matcher. So a second install run that blind-writes the note replaces the whole file, silently, with nothing to stop it.
- ⛔ **Vault notes go through the Write tool, never through Bash.** The guard can read a Write and check the frontmatter inside it; it cannot read the contents of a heredoc, and its regex blocks `>>` as well. A note written through the shell skips the only check that would have caught its shape.
- ⛔ **Exit code is never evidence, and `ok: true` is never evidence.** Read back what you wrote, count what you cleared, and compare it to what you intended.

## Judgment you need while installing

Three facts about this template that will otherwise cost you an afternoon each:

- **`NOW()` freezes inside a formula; `TODAY()` does not**. ⭐ That is why every rolling window on this board is a live formula and the sync computes nothing at all: it writes raw rows, and the board does the arithmetic. ⛔ So never "fix" a stale window by writing a number into it. The window is not stale, and a literal there is a lie that never expires.
- **A link field named the same as the table it points at silently resolves to the whole table**. It returns every row's value joined into one string, does not error, and **every row shows the identical value**, which reads like a data problem rather than a schema one. If you ever create or rename a field here, ⛔ never give it a table's name.
- **Cross-table rollups fail silently and downward.** Rollups across links can miss records while the workflow is filling them; a formula column used as a FILTER result column comes back empty rather than erroring. Both return a plausible smaller number. ⭐ **That is precisely why gate 8 re-sums the raw Ad Daily rows itself instead of trusting the board's own totals**: the totals are the thing being tested.

## Settled, and not to be reopened

Recorded so no session spends an owner's time relitigating a decision already made:

- [The bundled JSON](template/meta-performance-base.json) defines the build and marks reconstructed pieces. Keep `Account.template-version` as source provenance and verify the live schema by inspection.
- Follow the live vault doctrine for the handover note. Use the owner's verified Lark user profile for all Base writes.
- ⭐ **The install is the deliverable, and the vault note is what makes it survive.** A perfectly wired Base with no note is a system the owner will be unable to explain, and that next week's session will have to rediscover by interrogation.
