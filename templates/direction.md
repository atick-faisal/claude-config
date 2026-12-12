---
phase: <phase>
---

<!-- TEMPLATE — delete this block when instantiating.

     Copy to <repo>/docs/direction.md. One per research repo, written by
     /research-init. This file existing is what turns research mode on.

     It says where the work is heading today, and it is expected to change.
     docs/goal.md holds the rules: what would make a result wrong, unlawful or
     impossible to reproduce. No rule belongs here, and no direction belongs
     there. Architectures, losses, datasets and methods belong in neither: the
     agent picks those freely, idea by idea.

     CHANGING IT — any section above the log can change on any day. The agent
     may propose a change, the human says yes, and the same edit appends a log
     entry. Rewrite the section so it reads as true today; the log keeps what
     it used to say.

     phase: exploring | converging | writing
       exploring    — looking for the result worth a paper
       converging   — the claims are chosen, the work is confirming them
       writing      — any idea is still welcome, but first say what it costs
                      against the deadline
     No phase is ever a reason to refuse an idea.

     CLAIMS — one row per claim the paper would make. IDs are C1, C2, ...
     never reused, so an idea card can name the claim it would change.

     Evidence — none | exploratory | confirmed
       none         — we believe it, nothing has tested it
       exploratory  — a quick test supports it: one seed, a data subset.
                      Never citable in the paper
       confirmed    — a fresh run through /feature-plan and /implement, with
                      full seeds and statistics and the success rule written
                      down before the run
     Rests on links the findings (F03) or idea cards (IDEA-07) behind the
     level. It never copies a number: docs/experiments/ is the one place for
     measurements. Moving a claim's evidence level is not a change of
     direction and needs no log entry. Adding, dropping or rewording a claim
     is one.

     OUT FOR NOW — what the paper leaves out today, each with its reason. A
     reader who knows the reason can tell when it stops holding. An entry here
     is a fact to mention once, never a reason to refuse an idea. Write
     "Nothing." when the list is empty.

     LOG — append-only, newest at the bottom. Never edit or delete an entry; a
     correction is a new one. The first entry records the starting direction.

     "Results already known" is the line that keeps us honest. It names every
     result we had seen, on this question, when the direction moved: that is
     how a reader tells a new question from a target moved to fit a result.
     Write "None." when there were none. Never leave it blank.

     Entry format:

       ### 2026-03-14 — Dropped the speed claim, added robustness (C2, C4)

       **Why:** Two papers from this spring already report the same speed-up.
       **Results already known:** F11 and F12 on the clean split; nothing yet
       on the shifted one.

     Keep everything above the log under a page: it is read at the start of
     every idea.

     Body placeholders after this block is deleted: <phase>, <project-name>,
     <question>, <claim>, <evidence>, <support>, <venue>, <deadline>,
     <exclusion>, <reason>, <yyyy-mm-dd>, <what-changed>, <why>,
     <known-results>.
-->

# <project-name> — Direction

## Question

<question — the one thing this work is trying to find out, as a question. If
the answer is already known, it is not a question yet.>

## Claims

| ID | Claim | Evidence | Rests on |
| --- | --- | --- | --- |
| C1 | <claim> | <evidence> | <support> |

## Venue

<venue — where this is headed and why there.> Deadline: <deadline, or "none set">.

## Out for now

- <exclusion> — <reason>

## Log

### <yyyy-mm-dd> — <what-changed>

**Why:** <why>
**Results already known:** <known-results>
