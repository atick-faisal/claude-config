---
description: Turn on research mode in a repo /project-init has onboarded — checks the goal and `just verify`, interviews for the direction, then writes docs/direction.md and the research version of the CLAUDE.md Planning section.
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
check the repo → sort the goal → interview → show every proposed write → ask
yes → write → check → report → STOP (suggest /explore)
```

**Nothing is written before the human has seen it in full and said yes.** Each **STOP** means: end
your turn, say nothing further, wait for the human. Right before a STOP or a question picker, call
`PushNotification` (`status: "proactive"`) with one line that leads with what the human must do. A
"not sent" result is expected; do not retry it.

You write two files, `docs/direction.md` and one section of `CLAUDE.md`, and no others.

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
| present | not the research version | skip to §4 and propose the Planning section only |
| present | the research version | say research mode is already on, write nothing, **STOP** |

The section is the research version when it carries every line of the text in §4. Lines the human
added to it do not count against it.

**An existing `docs/direction.md` is never edited here**, not even to fill a gap. It changes by the
rules in the guideline, with a log entry.

## 2. Sort the goal

Read every line of `docs/goal.md` and put it in one of these:

| Kind | Test | Where it belongs |
| --- | --- | --- |
| **Problem** | says what is missing or unknown today | the goal |
| **Rule** | breaking it would make a result wrong, unlawful or impossible to reproduce | the goal |
| **Fixed fact** | nobody here can change it: the hardware, who may see the data | the goal |
| **Direction** | the question, a claim, the venue, the deadline, what the paper leaves out | `docs/direction.md` |
| **Path** | an architecture, loss, dataset, method or baseline we picked | nowhere: the agent picks it, idea by idea |

Ask about any line you cannot place. Never guess one. A `<TODO: …>` marker is not a line to sort:
mention it in the report and carry on.

**Every line belongs in the goal:** go to §3.

**Any line is direction or path:** show those lines, each with its kind, and **STOP**. Left there,
they would keep pulling every later task back to the starting plan, because `/feature-plan` and
`/implement` check scope against the goal. This skill does not edit a goal. Say which case it is:

- **The repo is new**, with nothing in `docs/features/` or `docs/experiments/`: nothing depends on
  the goal yet. Show how it would read without those lines, ask the human to make that edit, and
  say to run `/research-init` again afterwards, passing the removed lines as its argument so they
  are not lost.
- **The repo already has work in it**: records and plans may cite the goal by line, so a quick edit
  would break them. Say that splitting the goal of a repo in use is not supported here yet.

## 3. Interview for the direction

Read `$ARGUMENTS`, the conversation, the README, `docs/goal.md`, and `docs/experiments/index.md` if
there is one. Take each fact below from there when it is stated, and note where you found it.
**Ask for the rest. Never invent one**: a claim the human never made becomes the thing every idea
is measured against.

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

Ask everything in one go. Facts with answers you can list, such as the phase, the venue and the
deadline, go in the `AskUserQuestion` picker. Free text, such as the question and the claims, goes
in a short numbered **Needs your input** list. If that list has anything in it, **STOP** after
asking.

## 4. Propose

Show all of this in one response:

1. **`docs/direction.md` in full**, as it would be written, with a line on where each fact came from.
2. **The Planning section before and after.** Point out every line in the old one that is not
   `/project-init`'s standard text: the human added it, so it is kept at the end of the new section
   unless they say otherwise. One that pins a direction or a path is the exception: name it and ask.
3. **What becomes public.** This file holds unpublished ideas and is committed. If the repo has a
   public remote, or a docs site that builds `docs/` without excluding `direction.md`, `ideas/` and
   `reviews/`, say so first. The fix is the human's; never edit the site's config here.

Then ask with the picker: write both files (Recommended), change something first, or write nothing.
When only the Planning section is missing, propose only that.

### `docs/direction.md`

From `~/.claude/templates/direction.md`, using the template rules in
`skills/feature-plan/SKILL.md`. Read the strip block before removing it: it defines every section,
and its last lines are your checklist of placeholders.

- **No claims yet:** "None yet." replaces the whole claims table.
- **Claims** are numbered from `C1`. **Rests on** links the records, or says "nothing yet". Never
  copy a number into it.
- **The first log entry** is dated today and titled "Starting direction". **Why** is the human's
  reason for this question, in a sentence or two.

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

## 5. Write, check, report

On a yes, write only what was approved. Then check, and fix what fails:

- `docs/direction.md` has no strip block and no `<angle-bracket>` placeholder left;
- `git diff -- CLAUDE.md` shows the Planning section and nothing else. Compare with what was there
  before you wrote, in case the human had uncommitted edits;
- `just verify` is as green as it was. A failure these two files did not cause is reported, not
  repaired.

Create no `docs/ideas/`, `explore/` or `docs/reviews/`. Each command makes its own on first use.

End with the closing block (`CLAUDE.md`, "How I like answers"). The Summary says that research mode
is on, what the direction now says in a sentence, and which facts are still open. The files are the
human's to commit: `📝 docs(direction): turn on research mode [no-task]`.

**STOP**, and suggest `/explore`.

---

## Guardrails

- **Never edit `docs/goal.md`**, and never turn on research mode while it still holds the direction.
- **Never overwrite or edit an existing `docs/direction.md`.**
- **Never invent a question, a claim, an exclusion or its reason**, and never write "None." for
  results already known unless the human said so.
- **Touch only the Planning section of `CLAUDE.md`**, and never drop a line the human added to it
  without asking.
- **A second run on a finished repo writes nothing** and says so.
- **Never stage or commit**, and never invoke another command from here.
