---
id: IDEA-<NN>
status: open
created: <yyyy-mm-dd>
---

<!-- TEMPLATE — delete this block when instantiating.

     Copy to docs/ideas/<NN>-<slug>.md. One card per idea, written by /explore
     before any code. Prototype code goes in explore/<NN>-<slug>/, same number
     and slug.

     ID — IDEA-01, IDEA-02, ... global to the repo, the highest in docs/ideas/
     plus one. Never reused, never renumbered. Commits and experiment records
     carry it as their task ID, which is what marks a run as exploratory.

     Keep the card under a page. If it needs more, the test is not cheap
     enough yet.

     status: open | promising | promoted | parked | dropped
       open       — being tested, or waiting to be
       promising  — met the continue signal; the human decides on promotion
       promoted   — the human said yes. Outcome names the feature that will
                    confirm it
       parked     — not now. Outcome says why, and what would reopen it
       dropped    — met the stop signal, or someone already published it.
                    Outcome says why, with the record or the citation
     A card is never deleted. A dropped one is what stops the same idea being
     tried again next year.

     WRITTEN FIRST — Budget and both signals are filled in before the first
     variant runs, and do not move to fit a result. The agent works freely
     until the budget is used, then stops. Only the human extends it, as a
     dated line added under the original: the first number stays readable.

     WHY IT COULD BE NEW — name the closest published work and what differs.
     "Not checked yet." is an honest answer; "nobody has done this" without a
     search is not.

     VARIANTS TRIED — one row for every variant, the failed and abandoned ones
     included. The best of twenty tries means less than the best of two, and
     this table is the only place that count survives. Record links the
     experiment record, or says "smoke only". Verdict is a word or two. Never
     copy a number here: docs/experiments/ is the one place for measurements,
     and an exploratory number is never a paper claim.

     A new card has no variants and no outcome. Delete the placeholder row
     under Variants tried, and write "None yet." under Outcome.

     Body placeholders after this block is deleted: <NN>, <yyyy-mm-dd>,
     <idea-title>, <idea>, <novelty>, <cheapest-test>, <budget>,
     <continue-signal>, <stop-signal>, <N>, <what-changed>, <record>,
     <verdict>, <outcome>.
-->

# IDEA-<NN> — <idea-title>

## Idea

<idea — what we would try and why it might work, in two or three sentences.
Name the claim in docs/direction.md it would change, or say it is a new one.>

## Why it could be new

<novelty — the closest published work, cited, and what differs here.>

## Cheapest test

<cheapest-test — the smallest run that could prove this wrong: the data subset,
the seed, and what it is compared against.>

## Budget

<budget — the most we spend before stopping to decide: variants, GPU hours, days.>

## Signals

- **Continue if:** <continue-signal>
- **Stop if:** <stop-signal>

## Variants tried

| # | What changed | Record | Verdict |
| --- | --- | --- | --- |
| <N> | <what-changed> | <record> | <verdict> |

## Outcome

<outcome — what we learned and what happens next.>
