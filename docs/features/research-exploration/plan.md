---
slug: research-exploration
title: Research mode with room to explore
status: in-progress
created: 2026-12-12
---

# Research mode with room to explore

## Summary

The spec workflow suits software: the goal is known, so the rules protect it. Research is different.
The goal is a question, the path is unknown, and a better direction often appears halfway through.
Applied to research, the same rules make agents defend a plan written months ago.

This feature adds a **research mode** that applies only to repos that opt in. Its one idea is:

> **Lock how we measure. Free what we try. Log every change of direction.**

It comes from three real complaints in two active research repos:

| What happened | Why it happened |
| --- | --- |
| A new direction was refused as a Non-Goal, with advice to start a second paper | `docs/goal.md` holds integrity rules, the current direction and paper-editing choices in one file, and all of it is called immutable |
| "Is this publication ready?" was graded only against the six-month-old goal | No skill or guideline says to compare with the literature, so the local goal becomes the yardstick. `/ask` and `/audit-feature` **cannot** compare: their agents have no web access |
| New architectures were refused in favour of the ones chosen at the start | The choice sits in the goal and in `## Resolved`, which every skill treats as settled law |

Both repos have already edited their "immutable" goal three times each, mostly in `[no-task]`
commits. The convention was already broken in practice. This feature replaces it with one that
expects change and records it.

It follows `docs/features/research-workflow/`, which covers how experiments are run and recorded.
That feature stays as it is. This one covers how directions are chosen.

**Software repos see no change.** Existing research repos keep working until the human opts in.

## Tech Stack / Approach

### The risks on both sides

| | Too strict (today) | Too loose | What this plan does |
| --- | --- | --- | --- |
| **Direction** | Good ideas refused; the paper ages while the field moves | Constant pivots, nothing finished | The direction can change any time, with a dated log entry and the human's yes |
| **Evidence** | Every quick test needs a full plan | One lucky run becomes a claim | Two levels of evidence. Quick tests are cheap, claims are strict |
| **Goalposts** | A weak early target is defended for months | The target moves to fit the result | The log says which results were already known when the direction changed |
| **Many tries** | Too few ideas tested | Trying 20 variants and reporting the best | Each idea records how many variants were tried |
| **Compute** | Planning costs more than the test | GPU days spent on vague ideas | Each idea has a budget and a stop signal, written first |
| **Code** | Throwaway code polished to product quality | Prototype code leaks into the main package | Prototypes live apart and are rewritten when they earn it |
| **Negative results** | Already recorded well | Dropped ideas forgotten, then retried | Dropped ideas keep their card, with the reason |

### Three layers

One test sorts every rule: **would breaking this make a result wrong, unlawful or impossible to
reproduce?** If yes, it is a rule. If no, it is direction.

| Layer | Examples | Who can change it |
| --- | --- | --- |
| **Rules** | no tuning on a test split, provenance on every run, data licences, private data stays private | Rarely, and only as a conversation |
| **Direction** | the question, the claims, target venue, what the paper leaves out | The human, any time, with a log entry |
| **Path** | architectures, losses, datasets, methods, baselines to add | The agent, freely |

### New files in a research repo

- **`docs/direction.md`**: the current question, the claims and how strong each one is, the venue,
  what is out *for now* and why, and an append-only log. A log entry has the date, what changed,
  why, and which results were already known. **This file existing is what turns research mode on.**
  It follows the deck precedent, where `guidelines/presentation.md:3` keys on files.
- **`docs/ideas/<NN>-<slug>.md`**: one short card per idea, under a page. It holds the idea, why it
  could be new, the cheapest test, the budget, what would make us continue or stop, the variants
  tried and the outcome. Status is `open`, `promising`, `promoted`, `parked` or `dropped`.
- **`explore/<NN>-<slug>/`**: prototype code for that idea. It may import from `src/`. `src/` never
  imports from it.

### Two lanes

- **Explore** uses the new `/explore`. Card, prototype, smoke test, runbook if a GPU is needed. One
  seed and a data subset are fine. No `plan.md`, no Open Questions, no task table.
- **Confirm** uses today's `/feature-plan` and `/implement`, unchanged. An idea moves here when it
  is `promising` and the human says yes. The code is rewritten into `src/`, and the success rule is
  written down before the run.

**An exploratory number is never a paper claim.** It becomes one only through a fresh run in the
confirm lane, with full seeds and statistics. This is the guardrail that makes the freedom safe.

### New skills and one agent

All are typed by the human, and none calls the next.

- **`/research-init`** turns on research mode. It runs on a repo `/project-init` has already
  onboarded, so `just verify` and the goal exist. It follows the same propose, approve, write shape
  as `skills/project-init/SKILL.md`. Re-running it on a finished repo writes nothing.
- **`/explore "<idea>"`** starts an idea, or continues one by ID. It also works with no idea given:
  the agent then proposes a few, based on open findings and the literature.
- **`/paper-check`** answers "is this publishable?". It reads the literature **first**, then
  our findings, and our own direction file **last**. It ends with the gaps that matter most and any
  direction change it recommends.

### How agents should respond to a new idea

This goes into `guidelines/research.md` as an "Exploring" section:

- "It is not in our direction" is never a reason to refuse. It is a fact to mention once.
- Judge an idea on four things: is it new, what is the cheapest test, what does it cost against the
  time left, and which claim would it change.
- Suggesting an unplanned method or a change of direction is welcome, not scope creep.
- Pushback is still expected on the rules layer, on ideas the literature has already done, and on
  ideas a past record already refuted. The last two need a citation.

`CLAUDE.md` gets one sentence: in a repo with `docs/direction.md`, that section beats Core mindset
and Planning for exploratory work. Without it the global "smallest change" rule still wins, because
the existing precedence line covers only guidelines. The file loads in every session, so it stays
at one sentence plus a wider trigger on the existing research row.

### What already works and is reused

- **The commit guard needs no change.** Exploratory commits carry `(IDEA-07)`, which
  `hooks/guard-task-commit.py:50` already accepts. One test case pins that.
- **`/commit-task`, `/runbook` and `/log-experiment` already accept an ID that is in no
  `tasks.md`.** An `IDEA-NN` in the experiment ledger's existing Task column marks a run as
  exploratory, so the ledger format does not change.
- **`docs/experiments/`** stays the single place for measurements. Cards link to records and never
  copy numbers.

### Backward compatibility

- No `docs/direction.md` means no change in behaviour, for software and research repos alike.
- Existing features, task IDs, experiment records, findings, ADRs, roadmaps and runbooks are never
  moved, renumbered or rewritten.
- Features already in progress finish under their current plan.
- `just verify` stays required, as this repo's `docs/goal.md` demands.

### Re-onboarding the two active repos

`/research-init` on an onboarded repo does this, and shows everything before writing:

1. Sort each line of the goal into rules, direction or path, using the test above. Anything unclear
   is asked, not guessed.
2. Draft `docs/direction.md` from the direction lines, with the goal's past edits from git as the
   first log entries.
3. Find other places that still pin the old direction: `CLAUDE.md`, `AGENTS.md`, the roadmap, and
   the saved memories for that repo. Propose each edit separately. This step matters: a saved
   memory saying "don't propose this" would quietly undo the rest.
4. List past directions that were refused or parked, so the human can turn any into idea cards.

It runs on one repo first. The second follows once the first has been used for a real idea.

`just verify` does not check Markdown, so each new skill is tested by a real run, not only by a
green check.

## Open Questions

## Resolved

### Q1: What happens to an existing `docs/goal.md`?

- [x] Slim it once to the problem and the rules, move the rest to `docs/direction.md`, and tag the
      commit before it (recommended) — the shared skills check scope against `goal.md`, so this
      removes the cause without editing them. Cost: about 40 files across the two repos cite
      `goal.md` by line number, and those citations would resolve at the tag, not on `main`. One of
      the repos already uses a tag this way.
- [ ] Leave it untouched and say `direction.md` wins — no edit to an old file and every citation
      holds. But agents would still read the old Non-Goals on every task and be pulled back by them.
- [ ] No new file: make `goal.md` itself editable, with a log — fewest files. But rules and
      direction stay mixed, and every skill that calls it immutable needs a research exception.

### Q2: Do the shared skills change?

- [x] Leave `/feature-plan`, `/implement`, the explorer and the auditor untouched (recommended) —
      software work cannot break, and strictness is right for the confirm lane. It relies on Q1's
      slimmed goal. It also keeps the earlier research feature's Out of Scope promise.
- [ ] Add a small "if `docs/direction.md` exists" branch to each — softer in the confirm lane too.
      Cost: four files that software repos depend on gain a second behaviour, with no tests.
- [ ] Make research copies of them — full separation, and two versions to keep in step forever.

### Q3: How strict are checks on prototype code?

- [x] Light: it lives in `explore/`, gets linting and one short smoke run, and skips type checks and
      unit tests (recommended) — in both repos the type checker and tests already cover only `src`,
      `scripts` and `tests`, so this needs no config change. `just verify` still has to pass.
- [ ] Full: the same checks as the main package — safest code, but it makes every throwaway test
      slow, which is part of the complaint.
- [ ] None: exclude it from `just verify` completely — fastest, but a typo is then found on the GPU
      server instead of here.

### Q4: How far may an agent go on one idea before it stops for you?

- [x] Until the card's budget is used (recommended) — it writes the card, builds one or several
      variants, smoke-tests them and prepares the runbook without stopping. You still start every
      GPU run yourself, so that stays a natural checkpoint.
- [ ] Stop after the card for approval, then run freely — catches a bad idea early, and adds a wait
      to every idea.
- [ ] One variant at a time — tightest control, and closest to what feels restrictive today.

### Q5: Who answers "is this publishable?"

- [x] A new `/paper-check` with its own web-enabled reviewer agent that starts cold and saves a
      dated report (recommended) — it did not do the work, so it is not grading itself, and reports
      can be compared over time. Search queries use general technical terms only, never our
      unpublished numbers or data details. Cost: one more skill and agent.
- [ ] Give `/ask` web access — no new skill. But `/ask` saves nothing, and every software question
      would gain web access it does not need.
- [ ] Use the existing deep-research skill with a set prompt — nothing to build and a broad search.
      But it does not know our findings ledger, so comparing our results stays manual.

### Q6: Should the balance shift as a deadline gets closer?

- [x] Yes: one `phase:` line in `direction.md`, `exploring`, `converging` or `writing`
      (recommended) — in `writing`, agents still take any idea, but first say what it costs against
      the deadline. It never becomes a reason to refuse. This protects against never finishing.
- [ ] No: the same behaviour all year — simpler, and you keep the deadline in your own head.

## Out of Scope

- **Any change to how software repos work.** That includes `templates/goal.md`, `/project-init` and
  the immutable goal.
- **New enforcement hooks.** This repo's `docs/goal.md` rules out enforcement beyond the commit
  guard. The research rules are written guidance.
- **Dropping `just verify` for research repos.** It is a constraint in `docs/goal.md`, and the
  earlier research feature already rejected it.
- **Changing the experiment record or ledger format**, or the two-machine workflow.
- **Rewriting old plans, records or findings** in existing research repos.
- **Choosing the new direction of either paper.** This builds the process. The science happens in
  those repos.
- **Running experiments automatically**, on the GPU server or anywhere else.
