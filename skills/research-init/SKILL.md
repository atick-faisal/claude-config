---
description: Turn on research mode in a repo /project-init has onboarded, new or already in use — moves the direction out of docs/goal.md, writes docs/direction.md and the research version of the CLAUDE.md Planning section, then finds old text that still pins the starting plan.
argument-hint: "[the question, claims, venue or deadline, in your own words]"
disable-model-invocation: true
---

# Turn on research mode

Research needs room to change its mind. This skill adds the file that holds the direction, so it can
change on any day, and leaves `docs/goal.md` holding what must not: the problem and the rules.

`$ARGUMENTS` is whatever the human said about the work, in their own words. It may be absent.

**`docs/direction.md` existing is what turns research mode on**, for `/explore`, `/paper-check` and
the "Exploring" section of `~/.claude/guidelines/research.md`. Read that section before you start.

## Propose, approve, write

Read the whole file, then run it in order:

```
check the repo → sort the goal → split it, if a line has to leave → interview
→ find old pins and parked directions, if the repo has work in it
→ show every proposed write → ask
yes → write → check → report → STOP (suggest /explore)
```

**Nothing is written before the human has seen it in full and said yes.** Each **STOP** means: end
your turn, say nothing further, wait for the human. Right before a STOP or a question picker, call
`PushNotification` (`status: "proactive"`) with one line that leads with what the human must do. A
"not sent" result is expected; do not retry it.

You always write `docs/direction.md` and one section of `CLAUDE.md`. Only where the repo needs it,
you also split `docs/goal.md`, once, and make the single edits and idea cards the human ticks.
Nothing else.

---

## 1. Check the repo

Run `git rev-parse --show-toplevel`, then check in this order:

- **Not a git repo, or the root is `~/.claude`**: say so and **STOP**. `~/.claude` holds the system
  itself, and it is not a research project.
- **No `docs/goal.md`, no root `CLAUDE.md`, or no `verify` in `just --summary`**: name what is
  missing, suggest `/project-init` and **STOP**. Never create any of them here.

Then look at the two files this skill writes:

| `docs/direction.md` | Planning section in `CLAUDE.md` | Do |
| --- | --- | --- |
| absent | anything | the full run, from §2 |
| present | not the research version | skip to §6 and propose the Planning section only |
| present | the research version | say research mode is already on, write nothing, **STOP** |

The section is the research version when it carries every line of the text in §6. Lines the human
added to it do not count against it.

**An existing `docs/direction.md` is never edited here**, not even to fill a gap. It changes by the
rules in the guideline, with a log entry.

**A goal is split at most once per repo**, and the tag `pre-research-mode` is what says so. Check
with `git rev-parse -q --verify refs/tags/pre-research-mode`, then
`git diff --quiet pre-research-mode -- docs/goal.md`:

| Tag | Goal against the tag | Do |
| --- | --- | --- |
| absent | | §3 may split it |
| present | the same | an earlier run stopped right after tagging: §3 may split it, and reuses the tag |
| present | different | already split: never edit it again |

Already split, but no `docs/direction.md`: an earlier run stopped halfway. Sort
`git show pre-research-mode:docs/goal.md` in §2 to recover the lines that moved, and take only the
log from §3, stopping at the tag. If today's goal still has a direction or path line in it, show it,
ask the human to move it, and **STOP**.

## 2. Sort the goal

Read every line of `docs/goal.md` and put it in one of these:

| Kind | Test | Where it belongs |
| --- | --- | --- |
| **Problem** | says what is missing or unknown today | the goal |
| **Rule** | breaking it would make a result wrong, unlawful or impossible to reproduce | the goal |
| **Fixed fact** | nobody here can change it: the hardware, who may see the data | the goal |
| **Direction** | the question, a claim, the venue, the deadline, what the paper leaves out | `docs/direction.md` |
| **Path** | an architecture, loss, dataset, method or baseline we picked | nowhere: the agent picks it, idea by idea |

Goals in use mix these, often inside one bullet. Where the hard ones usually go:

- **A success criterion** is a claim, so it is direction, success bar included. *How* it has to be
  measured is a rule: the seeds, the intervals, the correction for many tests, the frozen splits.
- **A non-goal** is direction when the paper leaves something out, and a rule when something must
  never happen, such as releasing private data.
- **The question** often hides in the Problem section. It is direction.
- **One line of two kinds is split**, each half keeping the words it had.

**The costly mistake is moving a rule out**, because then nothing protects it. Ask about any line
you cannot place, giving the kind you would pick and why, together with the questions in §4. Never
guess one. A `<TODO: …>` marker is not a line to sort: mention it in the report and carry on.

**Every line belongs in the goal:** go to §4. **Any line is direction or path:** go to §3.

## 3. Split the goal

`/feature-plan` and `/implement` check scope against the goal, so a direction left there keeps
pulling every later task back to the starting plan. This is the only skill that may edit a goal.
Everything in this section is a draft until §7.

**The goal must be committed, with no uncommitted edits** (`git ls-files --error-unmatch` and
`git status --porcelain` on it). Otherwise the tag would not hold the version being replaced. Ask
the human to commit it, and **STOP**.

### The slimmed goal

- **What stays, stays word for word**, in the same order. Never tidy, sharpen or add a rule.
- **Half of a split line must still read as a full sentence about the same thing.** Add only the few
  words that takes, and never leave a "…" where the claim was. Cut down to "Consistency — … reported
  for every dataset", a rule about one comparison turns into a rule about another.
- **Keep every section heading**, because the shared skills look for them by name. An emptied
  section says: "None here. What the paper claims and leaves out is in `docs/direction.md`."
- **Add this at the end:** "The direction moved to `docs/direction.md` on <date>. The goal before
  that is `git show pre-research-mode:docs/goal.md`. A line number cited elsewhere means the goal as
  it was when the citing line was written: find that commit with `git blame`, then run
  `git show <commit>:docs/goal.md`."
- **Never edit a line that cites the goal by line number.** Count the files with
  `git grep -lE 'goal\.md:[0-9]'` for the proposal. Never write, here or in a pin, that old line
  numbers resolve at the tag: every edit to the goal moved them, so only the newest ones do. A saved
  memory is the one exception: see Pins.

### What leaves it

**Moving a line changes where it lives, not what it says.**

- **A claim** may be shortened to one row, but it keeps its comparison, its dataset and its success
  bar. A bar that drops on the way is a target moved to fit a result.
- **Keep the claim IDs the repo already uses**, and number new ones after the highest. Old records
  cite them.
- **Something the paper promises**, such as a dataset or an audit, is a claim row too.
- **Path lines go nowhere.** List them in the proposal. They stay readable at the tag.
- **A change the human wants now** is a change of direction, with its own log entry dated today.

### The log, from the goal's history

Run `git log --follow --date=short --format='%h %ad %s' -- docs/goal.md` and read every diff, oldest
first. Do not add `--reverse`: together with `--follow` it drops commits.

- **The first version** becomes "Starting direction", dated by its commit.
- **Each later commit that changed** the question, a claim, the venue, the deadline or an exclusion
  gets one entry, dated by that commit, its hash at the end of the title. One that only corrected a
  rule or a fact gets none.
- **Why** comes from the commit message. If it does not say: "Not recorded."
- **Results already known** names the records that bear on the question, without their numbers. Start
  from the ledger as it stood then: `git show <hash>:docs/experiments/index.md`. **A missing or empty
  ledger does not mean nothing was known**, because a repo often gets its ledger after its first
  results. So also count records added later whose run date is earlier, and results the goal itself
  quoted in that version. If you still find nothing: "Not recorded." Never "None.", which nobody can
  vouch for now.
- **The last entry is dated today**: "Moved here from `docs/goal.md`", naming the tag.

## 4. Interview for the direction

Read `$ARGUMENTS`, the conversation, the README, `docs/goal.md` with the lines §3 moves out of it,
and `docs/experiments/index.md` if there is one. Take each fact below from there when it is stated,
and note where you found it. **Ask for the rest. Never invent one**: a claim the human never made
becomes the thing every idea is measured against.

| Fact | What to settle | If there is none yet |
| --- | --- | --- |
| **Question** | the one thing this work tries to find out, as a question | required: no question, no direction |
| **Claims** | each claim the paper would make | "None yet." |
| **Venue** | where it is headed, and why there | "Not decided yet." |
| **Deadline** | a date | "none set" |
| **Out for now** | what the paper leaves out, and the reason for each | "Nothing." |
| **Phase** | `exploring`, `converging` or `writing` | required |
| **Results already known** | everything already seen on this question, in this repo or outside it | "None.", and only when the human says so |

- **Ask for the last one even in an empty repo.** A pilot in an old notebook counts. It is what
  later shows that a claim was chosen before its result, or after.
- **"None yet" is a real answer** for a young project. Offer it, and do not press for a claim.
- **An exclusion needs its reason.** Without one, nobody can tell when it stops holding. Ask.
- **Set the evidence level yourself, from the records.** With no record in `docs/experiments/` it is
  `none`, whatever the human remembers seeing. It is `confirmed` only as the template defines it. In
  doubt, take the lower level.
- **A claim that a record already refutes** is not yours to drop. Link the record and ask: keep it,
  reword it or drop it.
- **In a repo with a ledger**, take the results already known from it, and ask only what was seen
  outside it.

Ask everything in one go. Facts with answers you can list, such as the phase, the venue and the
deadline, go in the `AskUserQuestion` picker. Free text, such as the question and the claims, goes
in a short numbered **Needs your input** list. If that list has anything in it, **STOP** after
asking.

## 5. Find old pins and parked directions

Only in a repo with something in `docs/features/` or `docs/experiments/`. Otherwise go to §6.

### Pins

A pin is text outside the goal that would quietly bring the old plan back. Read all of these:

- the root `CLAUDE.md` outside its Planning section, every file it imports with `@`, and `AGENTS.md`;
- the roadmap: `docs/roadmap.md`, or whatever this repo uses for one;
- the README, the design doc and every other live doc that names the goal:
  `git grep -n 'goal\.md' -- '*.md' ':!docs/goal.md' ':!docs/features' ':!docs/experiments'`;
- the saved memories for this repo: `MEMORY.md` and every file beside it, in the memory directory
  your own instructions name. If that directory belongs to another project, say so and skip it.

| It is a pin when it | It is not a pin when it is |
| --- | --- |
| says not to suggest or try something, and the reason is not a rule | a rule or a fixed fact |
| treats a question, claim, venue, deadline or method as settled | house style, or a footgun |
| calls `docs/goal.md` immutable, or the home of the direction | a plain record of what happened |

**Keep what happened, and remove the ban.** "Don't propose runs to chase the small-object claim"
becomes "The small-object claim was closed on 2026-03-14 after record 024. Raise it again when there
is something that record did not test."

- **Roadmap:** never change, move, renumber or remove what is there, because commits and records cite
  it. A pin gets a dated note on the line below it.
- **Saved memory:** one edit covers the file, its `description` and its line in `MEMORY.md`, which is
  the part every session loads. Never delete a memory. These files have no git history, so the
  proposal shows the whole old text. For the same reason `git blame` cannot date a memory that
  cites the goal by line number, so that memory needs an edit even when the line is a rule: replace
  the number with the rule's own words.
- **Plans, ADRs, records, findings and runbooks** are history. Leave them, pins included. A feature
  in progress finishes under its current plan.

### Parked directions

List every research direction that was refused, parked or dropped. Look in the lines going to "Out
for now", the goal's history, the roadmap, the findings ledger, the Out of Scope sections in
`docs/features/`, and the saved memories. A design option that lost in a plan's `## Resolved` is not
one. Give each a line: what it was, when, why, where you found it, and whether the reason still
holds.

Each one the human ticks becomes a card from `~/.claude/templates/idea.md`, numbered as `/explore`
does:

- **Status** is `parked`, or `dropped` when a record or a paper refuted it. Never `open`:
  `/explore IDEA-NN` reopens it, with a budget.
- **Outcome** gives the reason, the original date and the link. If it was tried before, link those
  records and say how many variants were tried, or that nobody counted.
- **Variants tried** has no rows. **Cheapest test, budget and both signals** say "Not set. Decide
  when this is reopened.", and "Why it could be new" says "Not checked yet.", unless a source says
  more. Never invent one.

## 6. Propose

**First run the "Nothing was lost" check from §7 on the drafts**, against today's goal. Found after
the yes, a lost line means changing words the human already approved.

Show all of this in one response, leaving out what does not apply. **"In full" means in the response
itself**, however long: every claim, exclusion and log entry, word for word. A draft file or a
summary does not count. Only goal paragraphs that do not change may be given as a line range.

1. **The goal, when §3 splits it:** every line that leaves, with its kind and where it goes; the
   slimmed file in full; and how many files cite it by line.
2. **`docs/direction.md` in full**, as it would be written, with a line on where each fact came from.
3. **The Planning section before and after.** Point out every line in the old one that is not
   `/project-init`'s standard text: the human added it, so it is kept at the end of the new section
   unless they say otherwise. One that pins a direction or a path is the exception: name it and ask.
4. **Each pin**, numbered: the path and line, the old text, the new text.
5. **Each parked direction**, numbered.
6. **What becomes public.** `docs/direction.md` holds unpublished ideas and is committed. If the
   repo has a public remote, or a docs site that builds `docs/` without excluding `direction.md`,
   `ideas/` and `reviews/`, say so first. The fix is the human's; never edit the site's config here.
   Name anything taken from a saved memory too: that text was private until now.

Then ask with the picker, in this order:

1. **The main files, as one choice:** write them (Recommended), change something first, or write
   nothing. The goal, the direction and the Planning section go together, because research mode with
   the direction still in the goal does not work. On "nothing", **STOP**.
2. **The pins, then the parked directions, each approved on its own.** Use tick lists
   (`multiSelect`): one option per item, naming the item and what changes, at most three to a
   question, plus "None of these". The picker holds four questions, so call it again for the rest,
   and never put two items in one option to make them fit. An item left unticked stays as it is.

Write nothing until the last answer is in. When only the Planning section is missing, propose only
that.

### `docs/direction.md`

From `~/.claude/templates/direction.md`, using the template rules in
`skills/feature-plan/SKILL.md`. Read the strip block before removing it: it defines every section,
and its last lines are your checklist of placeholders.

- **No claims yet:** "None yet." replaces the whole claims table.
- **Claims** are numbered from `C1`. **Rests on** links the records, or says "nothing yet". Never
  copy a number into it.
- **The log** is the one §3 drafted. If no line left the goal, it has one entry, dated today and
  titled "Starting direction". **Why** is the human's reason for this question, in a sentence or two.

### The Planning section

Replace the body of `## Planning` in the root `CLAUDE.md` with exactly this text, the same in every
research repo. Everything outside that section stays as it is. If there is no such section, add it
at the end of the file.

```markdown
## Planning

This is a research repo. We lock how we measure, free what we try, and log every change of
direction. The rules are the "Exploring" section of `~/.claude/guidelines/research.md`.

- `docs/goal.md` holds the problem and the rules: what would make a result wrong, unlawful or
  impossible to reproduce. Read it first. Changing it is a conversation, not a routine edit.
- `docs/direction.md` holds the question, the claims, the venue and what is out for now. It is
  expected to change. Propose a change whenever you see a better one; once the human says yes, the
  same edit adds a log entry.
- Architectures, losses, datasets and methods are in neither file. Pick them freely. "It is not in
  our direction" is never a reason to refuse an idea.
- **Explore lane:** `/explore` tries an idea cheaply, with a card in `docs/ideas/` and prototype
  code in `explore/`. It needs no feature plan, and its numbers are never paper claims.
- **Confirm lane:** `/feature-plan`, then `/implement`, for anything the paper will claim. Each
  feature lives in `docs/features/<slug>/`: `plan.md`, `tasks.md`, `decisions.md` and
  `pitfalls.md`. A plan's `## Resolved` section is settled law for that feature, not for a new idea.
- `/paper-check` compares the work with the published literature. Like every command here, it runs
  only when a human types it.
- Every commit names its task or idea in the subject, e.g.
  `✨ feat(eval): add shifted split (ROBUSTNESS-04)` or `🧪 feat(explore): try a wider kernel
  (IDEA-07)`. A commit that belongs to neither says `[no-task]` instead.
```

## 7. Write, check, report

Write only what was approved, in this order:

1. **The tag**, when §3 splits the goal and the tag is not there yet. Check again that the goal is
   committed and clean, then run
   `git tag -a pre-research-mode -m "docs/goal.md before the direction moved to docs/direction.md"`.
2. **`docs/goal.md`**.
3. **`docs/direction.md`**. It comes after the goal because it turns research mode on: a run that
   stops halfway must not look finished.
4. **The Planning section**, then the ticked pins and cards.

Then check, and fix what fails. A fix that changes words the human approved is named in the report:

- **Nothing was lost.** Read `git diff pre-research-mode -- docs/goal.md`. Every removed line is in
  `docs/direction.md`, was shown as a path line, or is half of a split line whose other half stayed.
  Every added line is the other half of one, an emptied section's sentence, or the closing pointer;
- **Old citations still resolve.** Follow the closing pointer for one citation from each version of
  the goal that has any, and check that the text is what the citing line talks about. No saved
  memory still cites the goal by line number;
- `docs/direction.md` and every new card have no strip block and no `<angle-bracket>` placeholder
  left;
- `git diff -- CLAUDE.md` shows the Planning section, the ticked pins and nothing else. Compare with
  what was there before you wrote, in case the human had uncommitted edits;
- the roadmap's diff only adds lines;
- `just verify` is as green as it was. A failure these edits did not cause is reported, not
  repaired.

Create no `explore/` or `docs/reviews/`, and no `docs/ideas/` unless a card was ticked. Each command
makes its own on first use.

End with the closing block (`CLAUDE.md`, "How I like answers"). The Summary says that research mode
is on, what the direction now says in a sentence, what was left as it was, and which facts are still
open. The files are the human's to commit: `📝 docs(direction): turn on research mode [no-task]`. A
new tag needs its own push, `git push origin pre-research-mode`. Until then it exists on this machine
only.

**STOP**, and suggest `/explore`.

---

## Guardrails

- **Split `docs/goal.md` once per repo, never without the tag**, and never change the words of a rule
  that stays. Never turn on research mode while the goal still holds the direction.
- **Never overwrite or edit an existing `docs/direction.md`.**
- **Never invent a question, a claim, an exclusion or its reason**, and never write "None." for
  results already known unless the human said so.
- **Touch only the Planning section of `CLAUDE.md` and the ticked pins**, and never drop a line the
  human added without asking.
- **One tick, one edit.** Never bundle pins or parked directions, and never delete a saved memory.
- **Never move, renumber or rewrite** a feature, a task ID, a record, a finding, an ADR or a roadmap
  row.
- **A second run on a finished repo writes nothing** and says so.
- **Never stage, commit or push.** The tag is the only git object you create. Never invoke another
  command from here.
