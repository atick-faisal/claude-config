---
description: Check whether a research project is publishable — sends a web-enabled reviewer to read the literature first and our own direction last, saves its dated report in docs/reviews/, and proposes changes to docs/direction.md for the human to approve.
argument-hint: "[<venue or question to focus on>]"
disable-model-invocation: true
---

# Paper check

`$ARGUMENTS` is optional: a venue to judge against, or something the human wants looked at closely.

The question is: **is this publishable, and what would make it stronger?** A reviewer that did none
of the work answers it, with the published literature as the yardstick. This skill briefs the
reviewer, saves the report and brings back what matters.

Run it in one turn. Each **STOP** means: end your turn, say nothing further, wait for the human.
Right before a STOP or a question picker, call `PushNotification` (`status: "proactive"`) with one
line that leads with what the human must do. A "not sent" result is expected; do not retry it.

---

## 1. Check the repo

Run `git rev-parse --show-toplevel`, then check:

- **Not a git repo, or the root is `~/.claude`**: say so and **STOP**.
- **No `docs/direction.md`**: research mode is off here. Suggest `/research-init` and **STOP**.

Read the "Exploring" section of `~/.claude/guidelines/research.md`, `docs/direction.md`,
`docs/goal.md`, and the newest report in `docs/reviews/` if there is one.

No `docs/experiments/index.md`, or an empty one, is not a reason to stop. An early check tells the
human whether the question is still open before they spend GPU time on it.

## 2. Brief the reviewer

Use the Agent tool with `subagent_type: reviewer`. It starts cold and inherits none of this
conversation. The prompt carries these five things and nothing else:

- **Repo root:** the absolute path.
- **Topic:** one or two sentences in general technical terms: the task, the kind of data, the kind of
  method. Take it from the Question in `docs/direction.md`. Every word of it may end up in a search
  engine.
- **Never search for:** every private name you found while reading: our method's name, the project's
  name, people, partners, other organisations, and datasets that are not public. Say "none found"
  if there are none.
- **Today's date**, so it knows what counts as recent.
- **The human's words**, if `$ARGUMENTS` has any, quoted. If they contain something private, add it
  to the "never search for" list too.

**Do not tell it our claims, our results, our venue, the last verdict or how you think it is going.**
It reads the claims, results and venue itself, in an order that keeps our plan from becoming the
yardstick. A venue the human typed in `$ARGUMENTS` is fine.

## 3. Save the report

Write it to `docs/reviews/<YYYY-MM-DD>-paper-check.md`, creating the directory on first use. If that
file exists, add `-2`, then `-3`. Never overwrite or edit an earlier report: the point of dating them
is to compare them.

Above the report, put this header:

```
# Paper check — <YYYY-MM-DD>

Checked at `<git rev-parse --short HEAD>`<, with uncommitted changes>. Focus: <$ARGUMENTS, or "none">.
A dated opinion, not a source: cite the records and papers it links to, never this file.
```

Below the header, save the report **word for word**. Do not fix, soften or shorten it.

**Then check the Searches section** against the "never search for" list. If a private name or one of
our numbers went out, tell the human plainly, first thing in §4. It cannot be taken back, so they
need to know.

If the reviewer returned no report, save nothing, say what went wrong and **STOP**.

## 4. Bring back what matters

A subagent's report never reaches the human on its own. Show **Verdict**, **Biggest gaps**,
**Suggested direction changes** and **Not checked** near-verbatim, with their links. Say in a line
that the tables and the list of searches are in the saved file, and name it.

**If there was an earlier report**, add a short "Since the last check" of your own: which gaps
closed, which are still open, and what is new in the literature. Mark it as yours.

Add anything else only if you know something the reviewer could not, and mark that as yours too. Never
argue with the verdict. The plan saying otherwise is not an argument.

## 5. Propose direction changes

Skip this when the reviewer suggested none.

For each suggestion, work out the exact edit to `docs/direction.md`, then ask with the
`AskUserQuestion` picker which to make: one multi-select question, one option per change. The
picker needs two to four options, so a single change is a yes or no question, and more than four go
in a numbered **Needs your input** list.

On a yes, make only the approved edits, following the rules the human's own direction file works by:

- Rewrite the section so it reads as true today. A new claim takes the next unused ID and starts at
  the evidence level its records support. A dropped claim's ID is never reused.
- Append **one** log entry covering all the approved changes. **Why** links the saved report.
  **Results already known** names every finding on this question so far, never blank. This line is
  what shows later that the target was not moved to fit a result, so take it from the ledger.
- Never edit an earlier log entry.

**A new method or experiment is not a direction change.** Offer it as a `/explore` idea instead; it
needs no edit here. A suggestion that would break a rule in `docs/goal.md` is not offered at all: say
which rule and why.

## 6. Finish

End with the closing block (`CLAUDE.md`, "How I like answers"). The Summary gives the verdict, the
one or two gaps that drive it, and what changed in `docs/direction.md`, in plain words. Then
**STOP**.

The report is a doc-only change the human commits. It belongs to no task:
`📝 docs(reviews): add paper check for <YYYY-MM-DD> [no-task]`.

Suggest the one next step that fits, if one clearly does:

- the biggest gap is an untested idea: `/explore <idea>`;
- the biggest gap is a run that would confirm a claim: `/feature-plan <description>`.

Suggest; never invoke.

---

## Guardrails

- **The literature is the yardstick.** Never grade the project against `docs/goal.md` or
  `docs/direction.md`, and never let the reviewer see a summary of them from you.
- **The reviewer reviews; you relay.** Do not re-review, soften or overrule it.
- **Nothing private goes into the topic.**
- **Never change `docs/direction.md` without a yes**, and never without a log entry.
- **Write only** the new report and, after a yes, `docs/direction.md`. Never `docs/goal.md`,
  `docs/experiments/`, `docs/ideas/`, `docs/features/`, a paper draft or code.
- **Never stage, commit or push**, and never invoke another command from here.
