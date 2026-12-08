# Changing an owner's Base

This file ships identically inside `sb-performance-db-setup` and `sb-performance-analysis`, because each skill has to carry it into context on its own. The two copies are byte-identical on purpose. If they ever differ, one of them is wrong (see the repo README).

Read this before you touch an owner's Base with anything other than a read.

---

## 0. Before ANY write: confirm whose Base this is

⛔ **This runs first, every session, in both skills, before the first write of any kind.** Not once at install. Every session, because a later session inherits nothing but the note and the Base in front of it.

For a new build, bind writes to the Base token returned by `+base-create` under the owner's Lark user profile. Read it back with `+base-get` and confirm the owner can open that exact Base. On resume, compare the connected token with the verified creation result or the owner's IT-Systems note and check the user identity. For a Base without a note, establish the owner has write authority to the exact Base with its live URL and identity before performing any change. An unknown or conflicting identity blocks writes. Carry the verified token into Gate 9.

A `/wiki/` URL carries a node token. Resolve the full URL with `lark-cli wiki +node-get --node-token <full-wiki-url>` and use `data.obj_token` only when `data.obj_type` is `bitable`.

## 1. The rule

**The only legal change to an owner's Base is one that is skill-rule-driven and reproducible.** Four conditions, and it needs all four:

1. **Declared in the skill.** The change is written down in a skill file *before* any session runs it. Not decided in the session.
2. **Versioned with the skill.** It ships and changes with the skill's own text, so "which migrations exist" has exactly one answer at any moment.
3. **Recorded in the owner's vault note.** The IT-Systems note says this migration was applied, and when.
4. **Detectable as already-applied by inspecting the Base at run time.** You open the Base and look for the field, the formula, the workflow step. If it is there, the migration ran.

⛔ **Shape is decided by inspection, never by a label.** A label is a *claim* about the Base, and a claim about shape goes stale the moment anyone edits by hand in the UI, which users do. A runtime inspection cannot go stale, because it is looking at the thing itself.

Read `Account.template-version` as the release of the template used to build the Base. A blank stamp means the source is unknown. Inspect the live schema before any write. When the expected fields and the actual schema disagree, record the difference and verify the owner’s configuration before applying a declared migration.

⛔ **The banned thing is improvisation**: a change you thought of in the moment, applied because it seemed better, and wrote down nowhere.

**The test, and apply it honestly:**

> Can the next session, using only the skill and the vault note, state what shape this Base is in?

If it cannot, what you did was improvisation, whatever your intentions were. Good intentions are not one of the four conditions.

**Why this is strict.** A provisioned Base keeps the schema from the day it was installed. A later template release does not update it automatically. So the population of owner Bases fans out over time, and the only thing keeping any of them legible is that every difference is one the skill can *name* and *detect*. One undocumented hand-edit and the next analysis session is reading a Base of unknown shape while behaving as though it knows the shape. That session will not report uncertainty; it will report numbers.

⭐ **Most of the time the right answer is no change at all.** If the owner's funnel does not fit the template, say so plainly: that is a real answer and it is honest. Bending the Base to make a bad fit look like a good one is how you get a system that reports confidently about a business it no longer describes.

## 1a. Three kinds of change, and only one of them needs the four conditions

The four conditions above are written for **migrations**. Applied to everything, they forbid two things the product actually does, so name which kind you are in before you reach for them.

**Install-time configuration.** Gate 7 fills the workflow's placeholders: the token, the request URL and its filters, the timer's time of day. These are per-owner values the template ships as blanks, and filling a blank is what installing means. ⛔ The four conditions do not apply, because there is nothing to declare in advance and nothing for a later session to detect as "applied": the value is simply what this owner's install holds. ⚠️ **The read-back duty applies in full** (§2), and the non-secret configuration goes in the vault note, because the next session cannot re-derive them.

**Migration.** A change to a Base that is already installed and working, made because the skill now expects a different shape. **All four conditions, no exceptions.** This is the case the rule was written for.

**Custom Base.** The owner's funnel does not fit and, per the setup skill, the session may help them build their own version rather than pretend the template describes their business. ⛔ **This can never satisfy conditions 1 and 2** (nobody declared it in advance, and it does not ship with the skill), and that does not make it illegal. It makes it a different thing. What it owes instead:

1. **The vault note records what was built**, concretely enough that a session which has never seen this Base can tell what is there. This is condition 3 doing the whole job alone.
2. ⛔ **From that moment the skills treat this Base as unknown shape**, and `sb-performance-analysis` resolves every table and every field by name before computing anything, refusing in plain language when something it needs is absent. It never assumes the template's shape again for this owner.
3. ⛔ **Never migrate a variant.** A migration written against the template's shape, applied to a Base that no longer has that shape, is the worst outcome available here: it will mostly succeed and silently corrupt the parts that differ.

**The test at §1 still governs all three.** A variant that nobody wrote down fails it exactly as improvisation does, and for the same reason.

---

## 2. Read-back reconciliation, after every change

**Byte by byte, against what you intended, every time.**

- ⛔ "No error" is **not** a pass.
- ⛔ `ok:true` is **not** a pass.
- ⛔ An exit code is **never** evidence.

Two named traps make this non-negotiable rather than merely careful.

### Trap 1: `+field-update` silently wipes `formatter`

`+field-update` goes through v3 and is a **full PUT**, while v3 neither reads nor returns `property.formatter`. So the command treats that attribute as non-existent and clears it along with everything else it cannot see (`formatter` becomes `''`, `type.ui_property` becomes `null`), and returns **`ok:true`**.

⚠️ **The symptom is almost invisible.** The numbers are still there. The formula is still right. The column has just stopped displaying as a percentage or a currency. And **you can read back on v3 a hundred times and never see it**, because that key is simply absent from v3's output.

- **Verify:** only a **v1 GET** of the fields endpoint (`/open-apis/bitable/v1/apps/<app>/tables/<tbl>/fields`) shows `property.formatter`.
- **Repair:** only a **v1 PUT**, sending the whole `property` back (`formatter` plus `formula_expression` plus `type.{data_type,ui_property,ui_type}`). Read the description, formula and formatter back to confirm they were preserved.
- **Order is fixed: v3 first, v1 last.** Do the expression and description on v3, then restore the formatter on v1. Reversed, the v3 step wipes the formatter you just repaired, and returns `ok:true` while doing it.
- **Discipline:** before *any* `+field-update`, take a v1 GET snapshot of `property`; afterwards, take another and compare. Especially for percentage, currency and decimal-place attributes, because display-only attributes are exactly the ones nobody thinks to read back.

Two details that will cost you a round otherwise: `lark-cli api --data @file` accepts **only a relative path** (an absolute one is rejected outright, so pipe the body in instead), and `formula_expression` in a v1 body must be the **internal form** `bitable::$table[tblXXX].$field[fldXXX]`, not `[Field Name]`. GET once and copy the existing string rather than composing one.

### Trap 2: the same command's rate limit leaves mixed state

`+field-update` can hit a rate limit (`800004135 OpenAPIUpdateField limited`) after only part of a batch succeeds.

- **Reconcile field by field against your intent**, then re-run only the fields that were blocked.
- ⛔ **Never blind-retry the batch.** Re-sending an update to a field that already took is not a no-op: per Trap 1, every `+field-update` is another chance to wipe a formatter, including one you just repaired on v1.
- ⛔ Declaring the job done on the strength of the `ok:true` responses is precisely the failure mode. Those responses are true and the Base is still wrong.

---

## 3. Deletion

**Two containers cannot be deleted through the CLI: a Base, and a workflow.** (`+base-*` offers only create / copy / get / block-*; workflows offer disable / create / get / update / enable / list.) This is a fact about the tool, not about your permissions, so no amount of retrying changes it.

⚠️ **This does not generalise, and do not let it.** `+record-delete` accepts batches of up to 200 IDs per call; fields and tables have their own verbs too. ⛔ Writing "the CLI cannot delete" as a blanket fact sends a session to hand the owner manual work it could have done, and a stated capability limit that is false is the kind of thing the next reader inherits without rechecking.

**So when something must be deleted: hand the owner the exact UI step, and stop.** ⛔ Never loop retrying the CLI. It will fail the same way each time, and the only thing it consumes is the session.

### Cleanup order: workflows first, tables last

⛔ **Delete a table first and you orphan every workflow pointing at it.** `+workflow-update` **revalidates the entire step list**, so a workflow with a single step referencing a deleted table is rejected outright (`table_name: Input invalid: 'tblXXX' not found`), even when all you wanted to change was its title. Combine that with "the CLI cannot delete a workflow" and that workflow is now **neither editable nor deletable**: it can only be disabled, or removed by hand in the UI.

✅ **Correct order:** deal with the workflows first (rename, disable, or delete in the UI), and only then touch the tables.

---

## 4. Resolve by name, always

Resolve table and field IDs by name in the connected Base every session. When a field name contains punctuation and cannot be addressed by name, list fields and use the ID returned for that Base.

The [bundled template JSON](../../sb-performance-db-setup/template/meta-performance-base.json) describes the current build. An older Base may have a different shape. Inspect it before reading or proposing a migration.

## 5. Sync structure

Use the bundled template's `workflow.request.steps` as the build specification. Verify bindings, response shape and field mappings on the connected Base while wiring sync.

- **Gate before writing.** `FindRecord` and `IfElse` check `Account.sync-last-run` outside the write loop. The workflow also checks each HTTP status and whether the response has a continuation before it writes. A bare add-record action can duplicate rows on every trigger.
- **Link parents in two passes.** Inside the loop, find the Ads row and use it if present. The second pass collects daily rows without a link, creates their missing ad rows and fills the links. Lark can reject branches inside a loop (error 800004006). Clear the fixture rows before syncing and avoid importing several unlinked days before this pass, because multiple pending rows for one ad can create duplicate parents.
- **Verify the completion stamp.** The workflow writes `Account.sync-last-run` last. When it has not advanced, reconcile any partial rows before retrying. The workflow loads one day at a time and leaves subsequent corrections to a separate reconciliation.
- **Derive the date from the key.** The `response_value` sample declares the types used in mappings. Use numeric sample values for spend and impressions and verify conversion against the actual response. Write the date in the text key `<ad-id>__<YYYY-MM-DD>`; `TODATE(RIGHT([row-key],10))` turns it into the live date column.
- **Read the actions array as text.** Extract the matching action object, then extract its value with a second regex. Verify the action type in Meta and make an absent action count as zero. Keep `replies` blank if no verified reply metric is mapped.
- **Roll up by text key.** Link fields can remain blank while the workflow fills them. Aggregate raw result columns matched on the text key. The template specifies the formulas and fixtures used to verify this.
- **Enable after verification.** `+workflow-create` creates a disabled workflow. Verify the graph and obtain the owner's approval before enabling or running it.

## 6. Verify in the owner's Base

The bundled schema and JSON fixtures describe the expected behavior. Offline checks cover references, fixture arithmetic and workflow structure. Live Lark formula evaluation, workflow bindings and Meta responses must be verified during setup. Record evidence as the operation, actual before and after state, and any discrepancy. Remove credentials from records and logs.
