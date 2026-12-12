---
description: Try a research idea cheaply — write its card in docs/ideas/, build prototype variants in explore/, smoke-test them, prepare the server runbook, and stop when the budget is used or the result is clear. With no idea given, propose a few.
argument-hint: "[<idea> | IDEA-NN]"
disable-model-invocation: true
---

# Explore an idea

`$ARGUMENTS` is one of three things:

| Given | Meaning | Go to |
| --- | --- | --- |
| an idea, in the human's words | start it | §2 |
| an ID, e.g. `IDEA-07` | continue that card | §3 |
| nothing | propose a few | §1 |

This is the explore lane: cheap tests that decide whether an idea deserves a real one. The rules are
the "Exploring" section of `~/.claude/guidelines/research.md`. **Read it first, every time.** This
file is only the procedure.

**Run it in one turn, and stop only where this file says.** The card's budget is what makes that
safe: the human agreed to spend that much, and no more. Each **STOP** means: end your turn, say
nothing further, wait for the human.

Right before a STOP or a question picker, call `PushNotification` (`status: "proactive"`) with one
line that leads with what the human must do. A "not sent" result is expected; do not retry it.

---

## Before anything else

Run `git rev-parse --show-toplevel`, then check:

- **Not a git repo, or the root is `~/.claude`**: say so and **STOP**.
- **No `docs/direction.md`**: research mode is off here. Suggest `/research-init` and **STOP**.
- **No `verify` recipe in `just --list`**: suggest `/project-init` and **STOP**.

Then read, in parallel: `docs/direction.md`, `docs/goal.md` (the rules), the repo's `CLAUDE.md`,
`docs/experiments/index.md`, the frontmatter, title and Outcome of every card in `docs/ideas/`, and
`git status`. A missing ledger or an empty `docs/ideas/` is normal in a young repo.

---

## 1. No idea given: propose a few

Write nothing in this section.

**Look in four places:** the claims in `docs/direction.md` with the weakest evidence, the `open`
findings in the ledger, the parked cards whose reason may no longer hold, and recent literature
(§2 says how to search). Let `phase:` decide what comes first, as the guideline sets out.

Propose two to four. Give each one a few lines: the idea, the claim it would change, the closest
published work, the cheapest test and its rough cost. **Include at least one from outside the
current direction** when you have a good one, and say once that it is outside.

If a card is already `open` or `promising`, say so in a line before the proposals. Finishing it may
be worth more than starting another.

Ask which one with the `AskUserQuestion` picker, your recommendation first. The pick goes to §2, or
to §3 if it is an existing card.

---

## 2. A new idea: check it, then write the card

### Has it been tried?

- **By us.** Search `docs/ideas/` and the findings ledger for the same idea under other words. A
  live card for it means this is a continuation: say so and go to §3 with that card.
- **By others.** Search the literature for the closest published work. One focused pass is enough.
  - **Queries carry general technical terms only.** Never our numbers, our unpublished method's
    name, or anything about private data. A search query leaves this machine.
  - **Cite only a page you opened**, with its link. A title in a list of search results is not a
    citation. If the search did not work, the card says "Not checked yet."

### When to push back

**STOP** and say why, before writing anything, only when:

- it **breaks a rule** in `docs/goal.md`. Name the rule, and offer the nearest version that keeps
  it;
- **its question is already answered**, by a paper or by a past record of ours that refuted it. Cite
  it, say what would still be new, and ask with the picker whether to go ahead anyway. A yes
  settles it.

**A known method is not an answered question.** Most good ideas try something published on data, a
setting or a comparison nobody has reported. When that is the case, put the paper and the gap under
"Why it could be new", aim the cheapest test at the gap, and carry on.

Being outside the direction is none of these. Mention it once and carry on. In the `writing` phase,
also say what the idea costs against the deadline, and carry on.

### Write the card

Allocate the number: the highest in `docs/ideas/` plus one, two digits, starting at `01`. Never
reuse one. The slug is kebab-case, two to four words.

Write `docs/ideas/<NN>-<slug>.md` from `~/.claude/templates/idea.md`, using the template rules in
`skills/feature-plan/SKILL.md`. Read the strip block before removing it: it defines every section.

- **Budget.** Use the human's number when they gave one. Otherwise set the smallest that can answer
  the cheapest test, usually up to three variants and one server session, and say in the Summary
  that you chose it.
- **Signals.** Each names what is measured, what it is compared against, and how big a difference
  counts. "It looks better" is not a signal. Continue and stop must not both be true of one result.

Show the idea, budget and signals in a few lines, so the human can interrupt. Then go to §4.

---

## 3. Continue a card

Read the whole card, its `explore/<NN>-<slug>/` directory and `git log --grep=<ID>`. No such card:
list the ones that exist and **STOP**. Never create a card from an ID alone.

**First, by status:**

- `open`: carry on below.
- `promising`: go to the promotion question in §5.
- `promoted`: name the feature in its Outcome, suggest `/implement` or `/feature-plan`, **STOP**.
- `parked` or `dropped`: repeat the reason in its Outcome, say what has changed since, and ask with
  the picker whether to reopen it, and with what new budget. On a yes, set it back to `open` and
  add the new budget as a dated line. The old Outcome stays, under its own date.

**Then bring the card up to date.** For every variant whose Record is `pending`, look in the ledger
for a run whose Task is this ID:

| Found | Do |
| --- | --- |
| a record | link it in the Record cell and fill the verdict |
| a log `logs/*-<ID>-*` from committed code | ask the human to run `/log-experiment` on it, **STOP** |
| only a log from uncommitted code | repeat the run, as below |
| no log, and the run fits this machine | run it, as below |
| no log, and the run needs the server | name its runbook and **STOP** |

**A run worth recording comes from committed code.** Otherwise its SHA points at a tree without the
prototype, and nobody can reproduce it. If this idea's work is still uncommitted, suggest
`/commit-task <ID>` and **STOP**. Once it is committed, run the same settings here and save the log
under a new name ending in `-rerun`; never overwrite the first log. A repeat is not a new variant.
Then ask for `/log-experiment` on the new logs and **STOP**.

Judge the result with the table in §5. If the card stays `open` with budget left, go to §4.

---

## 4. Build until the budget is used

Repeat for each variant, cheapest and most informative first:

1. **Build it** in `explore/<NN>-<slug>/`, under the guideline's "Prototype code" rules. Never edit
   `src/`: import from it, or copy the part that has to differ.
2. **Smoke-test it** on this machine: a few rows or tiny synthetic tensors, through the whole path,
   up to the printed provenance and results blocks.
3. **Add its row** to Variants tried straight away, even if it failed. Record says `smoke only`, or
   `pending` when a real run still has to be recorded.
4. **Run the cheapest test here if it fits here.** Save the output unfiltered to
   `logs/<YYYY-MM-DD>-<ID>-<what-ran>.txt`. This log may guide your next variant. It does not settle
   a signal until it is recorded, and recording needs a repeat from committed code (§3). So when a
   run is too long to do twice, stop at the smoke test and leave the real run for after the commit.

**Count as you go.** A variant is one row, and changing a setting to try for a better number is a
new variant. Server time counts from the wall clock in each record. A prepared run counts at its
expected time, so the last one has to fit too.

**Stop building** when the budget is used, or when the next choice depends on a run that has not
come back or been recorded. Never invent variants only to use the budget up.

**Ask first** when a variant needs a new dependency, because it changes the lock file on both
machines, or before deleting or overwriting anything this idea did not create. Finish what does not
depend on the answer, then ask.

### If it needs the server

Write one runbook for all the variants that are ready. Read `~/.claude/skills/runbook/SKILL.md` and
follow its sections 2 to 5 yourself, with this ID as the task ID. Two things differ here:

- The prototype is not committed yet, so the SHA you can see does not contain it. Above `git push`
  in step 0, add a line telling the human to commit this idea's work first.
- If a value is missing that only the human knows, such as the server path, ask for it at the end
  with everything else ready.

**Never start a run on the server.** The human does, every time.

### Check

Run the repo's linter on `explore/<NN>-<slug>/`, check that nothing in `src/` imports from
`explore/`, then run `just verify`. Fix mechanical failures in this idea's own files, at most three
attempts. A failure anywhere else is reported, not repaired. If `just verify` type-checks `explore/`,
say so and ask; never loosen the repo's config yourself. Red after that: report the output and
**STOP**.

---

## 5. Judge, record, report

**Only a record in `docs/experiments/` can meet a signal.** A smoke test or an unrecorded log leaves
the card `open`. Judge against the signals as written, and never round a near miss up.

| The records say | Status | Then |
| --- | --- | --- |
| the stop signal is met | `dropped` | Outcome says why and links the record |
| the continue signal is met | `promising` | ask about promotion, below |
| neither, budget left | `open` | back to §4 |
| neither, budget used | `open` | ask: extend the budget, park it, or drop it |

Write the Outcome in plain words, without numbers, and say how many variants it took. A budget
extension is the human's: add it as a dated line under the original. Never change the original or
the signals once a variant has a row.

**Promotion.** Say which claim it would change, how many variants were tried, and what a confirming
run would cost. Then ask with the picker: promote it, keep exploring with a new budget, or park it.
On a yes, set `promoted`, and have the Outcome name the feature that will confirm it. Suggest
`/feature-plan` with a one-line description that carries the idea's ID. Never start it.

**Direction.** If the result suggests changing `docs/direction.md`, such as a new claim or a changed
evidence level, propose the exact edit and ask. On a yes, make it. A change of direction also
appends a log entry, with the results already known; an evidence level does not.

**End with the closing block** (`CLAUDE.md`, "How I like answers"). The Summary says what the idea
is, what was built and smoke-tested, how much budget is left, and whether `just verify` is green.
Call every result exploratory. Then **STOP**, and suggest the one next step that fits:

- new work to commit: `/commit-task <ID>`. With a runbook, the human then pushes and runs it;
- a log waiting to be recorded, with the work already committed: `/log-experiment <path>`;
- promoted: `/feature-plan <description>`.

---

## Guardrails

- **Card first, code second.** No prototype without a card that has a budget and both signals.
- **Never exceed the budget, and never extend it yourself.**
- **Never hide a variant.** Failed and abandoned ones keep their rows.
- **Never put a number on a card**, and never call an exploratory one a paper claim.
- **Never delete or renumber a card**, and never delete a dropped idea's prototype.
- **Write only** this idea's card and prototype, its logs and runbook, the `.gitignore` line the
  runbook steps add, and `docs/direction.md` after a yes. Never `src/`, `docs/goal.md`,
  `docs/experiments/` or `docs/features/`.
- **Never stage, commit or push**, and never invoke another command from here.
