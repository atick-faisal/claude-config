---
description: Turn an approved plan into a labelled GitHub issue, then put the issue number in the branch name so /pr can close it. Shows the draft and waits for a yes.
argument-hint: "[feature-slug | task-id]"
disable-model-invocation: true
---

# Create the issue

`/feature-plan` has settled what to build. This skill records the problem on GitHub and names the
branch after the issue, before any code exists.

`$ARGUMENTS` is an optional feature slug, e.g. `auth-token-rotation`, or a task ID from
`/feature-plan`'s inline path, e.g. `LOGIN-TYPO-01`.

**One issue per feature or fix, never one per task.** You write no code and no files.

## When this convention applies

Software repos only. All three must be true:

- `gh repo view` finds a GitHub repo;
- there is no `docs/direction.md`, which marks a research repo;
- there is no `docs/roadmap.md`, which marks a deck.

## Branch names

`<type>/<slug>` before the issue exists, `<type>/<issue#>-<slug>` after: `feat/auth-token-rotation`
becomes `feat/12-auth-token-rotation`. **The branch name is the only record of the issue number**,
and `/pr` reads it from there. `<type>` is a commit type from `skills/commit-task/SKILL.md`.

## A protocol across two turns

```
Turn 1  check the repo and branch → gather the plan → show the draft → ask → STOP
Turn 2  human says yes → create the issue → name the branch → STOP (suggest /implement)
```

An issue is visible to others the moment it exists, so never create it in the turn that drafts it.
Answering the picker counts as the human's turn.

---

## Turn 1 — draft

### Check the repo and branch

Resolve the root with `git rev-parse --show-toplevel`, then run:

```
gh repo view --json nameWithOwner,visibility,hasIssuesEnabled,defaultBranchRef
git branch --show-current
git status --short
```

**STOP**, saying which check failed and what would fix it, when:

- the convention does not apply here, `gh` is not logged in, or issues are turned off;
- no branch is checked out;
- the branch name already carries an issue number (`<type>/<number>-...`): this work has its issue;
- the branch is not the default one and is not `<type>/<slug>` for this work: it belongs to
  something else;
- the branch is not the default one and is already on GitHub (`git ls-remote --heads origin <branch>`
  prints a line): renaming it would leave the old name behind.

### Gather the plan

- **Slug given, or the branch is `<type>/<slug>`**: read `docs/features/<slug>/plan.md` and
  `tasks.md`. No `tasks.md`, or `status: draft`, means the plan is not approved yet: say so and
  **STOP**.
- **Otherwise**: use the inline plan in this conversation. If there is none, say so, ask the human
  to restate it or run `/feature-plan`, and **STOP**. Never build an issue from the shape of an ID.

Then search for a duplicate: `gh issue list --state open --search "<key words>"`. If one looks like
the same problem, show it with the draft and let the human decide.

### Write the draft

**Title**: plain words, under 72 characters, no gitmoji and no task ID. A bug names what goes
wrong ("Login fails when the email has a plus sign"); anything else names the outcome ("Rotate
refresh tokens on every login").

**Label**: exactly one, from the branch type. `fix` → `bug`, `docs` → `documentation`, everything
else → `enhancement`. Check it with `gh label list`. If it is missing, ask to create it as part of
the same yes.

**Body**: these five sections, in this order, each a few lines at most:

```
## Problem
What is wrong or missing today, and who it affects.

## Findings
What the exploration showed: the cause or the constraint, with repo-relative file paths.

## Proposed approach
The chosen approach, and the main alternative that was rejected, with the reason.

## Done when
- One observable result per line.

## Out of scope
- What this deliberately leaves alone.
```

- **Write it for a reader who has only the issue.** No task IDs, no "see Q2", no links to
  `docs/features/`. Summarise the plan, do not paste it.
- **Use only what the plan and the conversation say.** Leave out a section that has nothing true to
  say.
- **Keep private things out**: secrets, client names, hostnames, absolute paths, personal details.
- **Put `@name` and `#12` in backticks** unless you mean them. GitHub notifies the person and links
  the issue.

### Ask

Show the target repo, its visibility, the title, the label, the full body, and the branch name
before and after, with `<issue#>` still a placeholder. Then add, when true:

- **the repo is public**: anyone can read this issue;
- **on the default branch with uncommitted changes**: list them, because they move to the new
  branch too.

End with the closing block (`CLAUDE.md`, "How I like answers") and ask with the picker: create it,
change it, or drop it. **STOP.** After a change, show the new draft and ask again.

---

## Turn 2 — create and name the branch

Only after a yes to the draft as last shown.

**1. Create the issue.** Create the label first if that was agreed. Pass the body on standard input,
with the quotes around `EOF` so the shell leaves it alone:

```
gh issue create --title "<title>" --label <label> --body-file - <<'EOF'
<body>
EOF
```

The command prints the issue's URL, which ends in its number.

**2. Name the branch.**

- On the work's own `<type>/<slug>` branch: `git branch -m <type>/<issue#>-<slug>`
- On the default branch: `git checkout -b <type>/<issue#>-<slug>`

**If either step fails, report the output and STOP.** Never run `gh issue create` a second time
without checking `gh issue list`: the first call may have worked. If only the branch step failed,
give the issue URL and the exact branch command.

**3. Report.** End with the closing block: the issue URL, the label, and the branch now checked out.
Suggest `/implement <first pending task ID>`. **STOP.**

---

## Guardrails

- **Never create an issue or a label without a yes.**
- **Never push**, and never use `gh issue develop`: it creates the branch on GitHub, which gets
  around the `git push` deny rule.
- **Never comment on, edit or close an issue.** Git history is the progress record.
- **Never write a file, stage or commit.**
- **Never chain into `/implement`.** Suggest it.
