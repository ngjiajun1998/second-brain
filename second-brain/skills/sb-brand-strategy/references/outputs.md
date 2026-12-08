# Outputs: what lands, where, and in what shape

> Load before anything is written to disk, in any phase. This file covers the research folder and how it is born, the evidence notes, the workbench, and the protocol for writing a pillar and flipping its status. The three objects and the rules that keep them separate are in [SKILL.md](../SKILL.md); this file is how each one is actually written.

⛔ **The law is the vault's own `99_Meta/structure-doctrine.md`, read live.** Section 8 declares what frontmatter each note carries, section 0 is the filing decision tree, section 5 is the law on names. This file names which keys matter and why they matter here. It does not carry their list, and ⛔ neither do you: read the list off section 8 in the vault at the moment you write, because this owner may have amended it.

## Writing rule, before anything else

⛔ **Create every note with the Write tool. Never through the shell.** Not a heredoc, not a redirect, not a copy. The frontmatter guard reads a Write and tells you on the spot whether the note is being born legally, including whether the filename passes section 5. It cannot read a shell redirect, so a note created that way skips the only check that would have caught it.

**Every note created appends one line to `99_Meta/filing-log.md`:** the date, what it was, where it went, and which rule decided it. That log is what the weekly maintenance pass reads for patterns, so a filing that never appears in it is invisible to the vault's own upkeep.

## The research folder, and how it is born

`<Brand>-Brand-Assets/Brand-Research/`. Scaffold does not build it, and ⛔ neither do you until there is a real note to put in it. An empty folder is a promise, and the product does not make promises.

**On the first evidence note, three things happen in one breath:**

1. The folder is created, with the note in it.
2. **Its door is written**, `_Brand-Research-Guide.md`, carrying `guide_family: brand`. Its shape is the `Guide.md` template in the vault's `99_Meta/Templates/`, ⛔ not a shape invented here. Two lines fill its blanks:
   - **What lives here:** the evidence the brand's answers rest on: what was found about this market, and what the owner already believed before anyone looked.
   - **Files here when:** it is something found or something believed that a pillar in `Brand-Strategy/` gets built on. The answer itself files in `Brand-Strategy/`; only the evidence behind it files here.
3. **`02_Command-Base/Home.md` gains its entry.** That file is the vault's only directory, and the weekly maintenance pass checks it in both directions: a folder missing from it is a finding, and an entry pointing at nothing is a finding too.

⛔ **A folder without its door and its directory entry is a finding raised against the owner, caused by you.** All three, or none of them.

## The eight evidence notes

Filed flat in that folder, one subject each:

`Company-Founder-Research.md` · `Consumer-Research.md` · `Competitor-Research.md` · `Category-Research.md` · `Channel-Research.md` · `Cultural-Research.md` · `Strategic-Constraints.md` · `Founder-Backbone.md`

**The shape is the `Brand-Research.md` template in the vault's `99_Meta/Templates/`.** Open it and write from it. ⛔ This package carries no copy of that shape, because the vault's copy is the one the owner's other sessions write from and a second copy here would be the one that drifts.

**Three keys, and what each is actually for.** Read the authoritative list off section 8; this is why they are there.

- **`updated`** is the day this note was last checked against reality. ⚠️ **Nothing reads that date.** No script checks it, nothing warns when it goes stale, and ⛔ do not tell the owner otherwise. It is there so that whoever opens the note six months from now can weigh how old the evidence is before building on it, because research is the one kind of note whose age changes whether it can be trusted while it goes on sounding exactly as certain as the day it was written.
- **`source`** separates what was actually looked up from what the owner told you. ⭐ Both are legitimate evidence here and they are not worth the same. A pillar built on the owner's impression of a competitor while reading as though it were researched is precisely the drift this key exists to catch, and it is the audit trail behind the claim that the brand foundation is the owner's own rather than a model's.
- **`brand`** matters only in a vault holding more than one.

**Filenames.** The name is the subject, because section 8 declares no list of research topics, so the filename and the title are the only place the subject is written. ⚠️ The name gate in the vault checks three things: no spaces, the whole stem is not a bare generic noun, and the folder does not already hold a second door file. ⭐ **It compares the whole stem, not a fragment**, so a compound name containing a common word passes and only a file actually named after that bare word is refused. The eight names above all pass. A ninth note gets a name that says what question it answers.

⛔ **Do not go back and edit an evidence note when an answer changes later.** It is dated evidence. Editing it destroys the only thing it was good for, which is saying what was true and known on the day the answer was built.

**One exception, and it is declared in the note itself:** `Strategic-Constraints.md` is a standing note. It holds what the brand can and cannot claim today, it is refreshed in place when Design closes and again when Style locks, and it is read for what is currently true. Say so in the note, so nobody reads its date as the date of a snapshot.

### The war declaration lives in two places, on purpose

The Founder Backbone's war declaration is carried word for word into `Brand-DNA.md` when that pillar locks. That is two copies of the same sentences, and it is deliberate, because they are two different roles rather than two sources of truth.

The vault's own law already settles this shape: a record of a change and the note that holds the current state are separate objects, and both get written.

**Three rules, and they are absolute:**

1. **The pillar wins.** Anything outward facing reads `Brand-DNA.md`. ⛔ It never reads the research folder, and ⛔ you never send it there.
2. **A revision changes the pillar only.** When the war declaration changes a year from now, `Brand-DNA.md` changes. ⛔ `Founder-Backbone.md` does not. It is dated evidence of what this founder believed on the day the brand was built, and a version of it that keeps getting quietly updated is worth nothing to anybody.
3. **Say this to the owner once, when DNA locks.** They will otherwise notice the duplication later and fix it, and the fix they reach for is deleting one of them.

## The workbench

`Brand-Strategy-State.md`, at the root of `<Brand>-Brand-Assets/`, alongside the rooms rather than inside one, because it is about the work rather than about the brand.

⛔ **No frontmatter.** It is not a note of any family: it is the working surface, rewritten constantly, read only by the next session. ⚠️ **The frontmatter guard will say something about that on the first write**, a note that this file is landing without frontmatter and pointing at section 0. That message is a comment and not a refusal, the file lands, and ⛔ do not answer it by inventing a family for this file. If the owner asks, say plainly what it is: a scratch surface, deliberately outside the note families, so that nothing downstream ever mistakes it for an answer.

**What it holds**, written as prose under plain headings, kept short enough to be read at the start of every session:

- **Where this is.** Which phase, which pillar is next, and what the routing agreement was.
- **Locked.** One line per pillar locked, with the date and the one sentence that captures the decision. This is a quick index, ⛔ not a copy of the pillar.
- **Still open.** The half settled things. A pillar discussed and not locked leaves its whole discussion here: the candidates that were on the table, which way the owner was leaning, and what was unresolved. ⭐ This is the section that makes a pillar safe to leave half done, so write it properly rather than in shorthand.
- **Roadmap.** Accepted commitments with their timeframes, and To-do items from the four way menu. ⛔ Neither belongs inside a pillar note.
- **How we are working.** The research depth chosen per subject, so the same question is not asked twice, and anything else about the owner's preferences that a later session would otherwise re ask.
- **Next session opens with.** One sentence. What the next session does first.

**Rewritten at the close of every session**, and ⛔ never left describing a session that has already moved on.

## Writing a pillar, and flipping its status

This is the only place in the entire vault where this skill writes frontmatter, and it writes exactly one key.

**The protocol, and every clause of it is load bearing:**

1. **An explicit yes, in this session, to the text as written.** ⛔ Not a plan to lock. ⛔ Not a lock left over from a previous session that is being tidied up. ⛔ Not agreement with a summary of the text. Silence is not a yes, and neither is "sounds good".
2. **One Write.** The body of the answer goes in and the `status:` key comes off `empty` in the same write. ⛔ Never two writes. ⛔ Never a status flip promised for later. A pillar whose body is written and whose status still says it has no answer is a file arguing with itself, and every reader downstream has to guess which half to believe.
3. **The other frontmatter is untouched.** ⛔ Not `type`, ⛔ not `pillar`, ⛔ not anything else, on this note or any other.
4. **The stub's own closing status line goes with the seed.** The template's closing line and the empty cost line were there to describe an unanswered pillar. An answered pillar does not carry them.
5. **The filing log gets its line**, the same as any other write.

⛔ **Never `Target-Audience/Customer-Journey-Mapping.md`.** The eighth pillar is left exactly as it shipped, seed and door sign and status, and the close says so out loud.

**What goes in the body** is the answer and nothing else: what was decided, in the owner's own terms, at a length someone can actually read. ⛔ Not the candidates that lost. ⛔ Not the reasoning that got there. ⛔ Not a transcript of the session. Where a pillar rests on a specific piece of evidence, reference the research note by name and let the reader open it. The pillar holds what; the research folder holds why.

⭐ **Read the stub before you overwrite it.** The What line and the empty cost line the vault shipped with are the best short statement anywhere of what this pillar is supposed to do, and the answer you write should visibly be an answer to them.

## A vault with more than one brand

Everything above repeats per brand folder, which means two brands can hold two files with the same name in different folders. ⭐ That is the shape the product already has, since every brand folder carries its own set of pillar stubs with identical names, so it is not something this skill introduces. Ask which brand once, at the start, and only when a second brand folder exists.
