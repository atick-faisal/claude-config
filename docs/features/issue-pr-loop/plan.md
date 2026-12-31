---
slug: issue-pr-loop
title: GitHub Issue to PR Loop
status: in-progress
created: 2026-12-31
---

# GitHub Issue to PR Loop

## Summary

Planned work in software repos leaves no record on GitHub, and `/implement` builds on whatever
branch is checked out, which is usually `main` unless the human remembers to switch. This feature
adds one consistent path from plan to merge:

```
/feature-plan → /issue → /implement → /commit-task → /pr → human merges, issue closes
```

- `/feature-plan` creates a branch before it writes the plan docs, so they never land on `main`.
- `/issue` turns the approved plan into a labelled GitHub issue and puts its number in the branch
  name.
- `/implement` stops when it is about to build on the default branch.
- `/pr` opens a pull request that closes the issue when it is merged.

Research, experimental and deck repos are not affected.

## Tech Stack / Approach

Two new skills and small edits to existing Markdown. No hook, no script, no new dependency beyond
the `gh` CLI, which is installed and logged in with the `repo` scope. `just verify` does not check
skill wording, so each task is also tried by hand.

**When the convention applies.** The repo has a GitHub remote, and has neither `docs/direction.md`
(research mode, `skills/research-init/SKILL.md:14`) nor `docs/roadmap.md` (a deck,
`skills/deck-init/SKILL.md:56`). Otherwise `/issue` and `/pr` say why and stop, and `/feature-plan`
and `/implement` behave as they do today.

**`skills/feature-plan/SKILL.md`.** On the spec path (`:83-121`), after the slug is settled and
before `plan.md` is written, run `git checkout -b <type>/<slug>` from the default branch, e.g.
`feat/issue-pr-loop`. `<type>` uses the commit types in `skills/commit-task/SKILL.md:60-64`. The
inline path (`:70-81`) creates no branch. Three cases stop and ask first:
- there are uncommitted changes, because they would move to the new branch too: list them;
- the current branch is not the default one, because the new branch would include its commits;
- after `git fetch`, the local default branch is behind the remote: suggest pulling first.

**`skills/issue/SKILL.md` (new).** Human-typed only (`disable-model-invocation: true`).
- Works from `plan.md` and `tasks.md`, or from the inline plan in the conversation when
  `/feature-plan` wrote nothing to disk. One issue per feature or fix, not one per task.
- Fixed body: Problem, Findings, Proposed approach, Done when, Out of scope.
- One label from GitHub's defaults: `bug`, `enhancement` or `documentation`. If the repo lacks the
  label, it asks before creating it.
- Shows the full draft and waits for a yes before creating anything, with a warning when the repo is
  public.
- After creating the issue, puts its number in the branch name, e.g. `feat/12-issue-pr-loop`:
  - on the branch `/feature-plan` made: `git branch -m <type>/<issue#>-<slug>`;
  - on the default branch (a small inline fix): `git checkout -b <type>/<issue#>-<slug>`.
- Stops before creating anything if the branch name already carries an issue number, if the branch
  has been pushed (a rename would leave the old name on GitHub), or if it belongs to other work.

**`skills/implement/SKILL.md`.** Add one check beside "Check the gate" (`:111-121`), and add it to
the complete list of STOPs (`:24-32`). When the convention applies and the current branch is the
default one, stop and offer two answers: run `/issue` first, or carry on here.

**`skills/pr/SKILL.md` (new).** Human-typed only.
- Reads the issue number from the branch name. The branch name is the only record of it, which works
  for both plan paths.
- Stops if the tree has uncommitted changes, if the feature's `tasks.md` has unfinished rows, if
  the branch is the default one, or if it shares no history with the default branch (this protects
  `yolo` and `private-backup` in this repo).
- Title: the commit shape from `skills/commit-task/SKILL.md:50-64`, without a task ID. Body: Summary,
  Changes, How it was verified, then `Closes #<issue>`. Same label as the issue.
- Shows the draft, waits for a yes, then runs `gh pr create --base <default> --head <branch>`.
  `--head` stops `gh` from pushing by itself, which would get around the `git push` deny rule.
- Never merges. Ends by reminding the human to pick "Rebase and merge", and that the local branch
  then needs `git branch -D`, because git no longer sees it as merged.

**Suggestions and docs.** No skill runs another; each one only names the next command.
- `skills/feature-plan/SKILL.md`, at the end of both paths: suggest `/issue` when the convention applies.
- `skills/commit-task/SKILL.md`: suggest `/pr` when no rows are left. Its "never branch or push"
  rule stays.
- `skills/audit-feature/SKILL.md:68`: mention `/pr` after `/code-review` on a ready verdict.
- `CLAUDE.md:27-31` and `templates/project-claude.md:57-61`: add both commands, in a line or two.
  Repos already onboarded keep their old copy.

## Open Questions

## Resolved

### Q1: Who pushes the branch before `/pr` opens the pull request?

`settings.json:277-280` denies `git push`, and a deny rule cannot have exceptions.

- [x] You push (recommended) — `/pr` stops with the exact `git push -u origin <branch>` line to run, then continues; the safety rule stays whole at the cost of one command per PR
- [ ] Claude pushes — you remove the deny on plain `git push` and keep the force-push ones; saves a step, but every session in every repo could then push, including `main`

### Q2: When is the branch created, and which planned work gets one?

Proposed by the human: `/feature-plan` switches to a new branch before it writes the plan docs.
Creating a branch keeps every uncommitted file, so nothing is lost. The issue number does not exist
at that point, so the branch starts as `feat/<slug>` and `/issue` renames it to `feat/<issue#>-<slug>`.
Renaming is safe because the branch has not been pushed yet.

- [x] `/feature-plan` branches when it writes `plan.md`, and `/implement` asks on `main` for small inline fixes (recommended) — written plans never touch `main`, and a small fix can still skip the issue on purpose
- [ ] `/feature-plan` branches for small inline fixes too — nothing planned is ever built on `main`, but a dropped small plan leaves a stray branch, and that path is meant to leave nothing behind
- [ ] `/feature-plan` branches for written plans, and small inline fixes build on `main` without a question — least friction, but small bugs leave no record on GitHub
- [ ] `/issue` creates the branch for both — no renaming, but plan docs start on `main` and forgetting `/issue` leaves them there

### Q3: Does `~/.claude` itself follow this convention?

It has a public GitHub remote and no research marker, and commits go straight to `main` today.

- [x] Yes, for planned work (recommended) — no special case to write, and this repo becomes the first real test
- [ ] No — keeps today's direct commits, but needs an opt-out marker that the skills must check

### Q4: How should these pull requests be merged?

`/audit-feature` and `git log --grep` find work by the task ID in each commit subject.

- [ ] Merge commit (recommended) — every task commit and its ID stays on `main` unchanged, and the merge marks where the feature landed
- [x] Rebase merge — keeps the subjects and a straight history, but rewrites the commit SHAs, so local branches no longer match
- [ ] Squash merge — one commit per PR on `main`, but task IDs leave the subject line and the audit can no longer trace them

## Out of Scope

- Merging pull requests, or watching CI and review comments after one is opened.
- A hook that blocks commits on `main`. `docs/goal.md` rules out enforcement beyond the commit guard.
- Progress comments or per-task updates on the issue. `docs/goal.md` rules out a journal.
- Changing ad-hoc work that never went through `/feature-plan`.
- Research, experimental and deck repos.
- Custom labels, milestones, project boards and `.github/` templates.
- An `issue:` field in `plan.md`. The branch name already records the number.
- Updating the `CLAUDE.md` of repos that are already onboarded.
