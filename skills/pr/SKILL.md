---
description: Open a pull request for a finished feature branch, linked so that merging it closes the issue. Shows the draft and waits for a yes. The human pushes and merges.
argument-hint: "[feature-slug]"
disable-model-invocation: true
---

# Open the pull request

The work is built and committed on its own branch. This skill opens the pull request that brings it
to the default branch and closes its issue.

`$ARGUMENTS` is an optional feature slug, used only to confirm that the right branch is checked out.

**The human pushes and the human merges.** You write no code and no files.

`~/.claude/skills/issue/SKILL.md` defines when this convention applies and how branches are named.
Read those two sections first.

## A protocol across turns

```
Turn 1  check the repo and branch → run just verify → show the draft → ask → STOP
Turn 2  human says yes → is the branch pushed?
          no   → give the push command → STOP, continue when the human has run it
          yes  → create the pull request → STOP (remind how to merge)
```

A pull request is visible to others the moment it exists, so never create it in the turn that
drafts it. Answering the picker counts as the human's turn.

---

## Turn 1 — draft

### Check the repo and branch

Resolve the root with `git rev-parse --show-toplevel`, then run:

```
gh repo view --json nameWithOwner,visibility,defaultBranchRef,rebaseMergeAllowed
git branch --show-current
git status --short
git fetch origin
git merge-base origin/<default> HEAD
git log --oneline origin/<default>..HEAD
gh pr list --head <branch> --state open
```

**STOP**, saying which check failed and what would fix it, when:

- the convention does not apply here, or `gh` is not logged in;
- no branch is checked out, or it is the default one;
- a slug was given and the branch is not for that slug;
- there are uncommitted changes: list them and suggest `/commit-task`;
- `git merge-base` finds nothing: the branch shares no history with the default one. It may be a
  private branch, so do not suggest pushing it;
- there are no commits to merge;
- the branch already has an open pull request: give its URL;
- `docs/features/<slug>/tasks.md` exists and has a row that is not `done`: list those rows. No such
  file is fine, because small fixes have none.

### Find the issue

Read the number from the branch name, `<type>/<issue#>-<slug>`, and check it:

```
gh issue view <issue#> --json number,title,state,labels,url
```

If the issue is missing, closed, or clearly about something else, say so and **STOP**. Merging would
link this work to the wrong place.

**No number in the branch name** means `/issue` never ran. Say so, ask with the picker, and
**STOP**:

- **Run `/issue` first** (recommended): it must happen before the push, because it renames the
  branch. Leave this option out if the branch is already on GitHub.
- **Open it without an issue**: carry on, and leave out the `Closes` line.

### Run the checks

Run `just verify`, so the pull request reports a real result. If it is red, show the failure and
**STOP**: fixing it is `/implement`'s job. If the repo has no such recipe, say that in the draft.

### Write the draft

Read `git diff origin/<default>...HEAD` and the commit subjects. Describe what the branch contains,
not what the plan hoped for.

**Title**: the message shape in `skills/commit-task/SKILL.md`, without the task ID:
`✨ feat(auth): rotate refresh tokens on every login`.

**Label**: the same one as the issue. With no issue, pick it from the branch type as `/issue` does.

**Body**: these sections, in this order:

```
## Summary
What changes for the user of this code, and why. Two or three sentences.

## Changes
- One line per meaningful change, with repo-relative paths where they help.

## How it was verified
- `just verify` passes.
- Any check done by hand, and what it showed.

Closes #<issue#>
```

- **Claim only checks that really happened**, in this conversation or as the human reports them. If
  something was not tested, say so.
- **Keep `Closes #<issue#>` on its own line, outside backticks**, or GitHub will not link it.
- **Write it for a reader who has only the pull request.** The rules in `/issue` on plan references,
  private details, `@name` and `#12` apply here too.
- Follow whatever pull request attribution this session's own instructions specify. Do not hardcode
  it here.

### Ask

Show the target repo, its visibility, the base and head branches, the commits, the title, the label
and the full body. If the repo is public, warn that anyone can read the pull request and every
commit on the branch.

End with the closing block (`CLAUDE.md`, "How I like answers") and ask with the picker: open it,
change it, or drop it. **STOP.** After a change, show the new draft and ask again.

---

## Turn 2 — push check, then create

Only after a yes to the draft as last shown. If the branch has new commits since then, go back to
Turn 1.

**1. Check the push.** Compare the two commits:

```
git rev-parse HEAD
git ls-remote --heads origin <branch>
```

If they differ, or the second prints nothing, give the human this exact line and **STOP**:

```
! git push -u origin <branch>
```

`settings.json` denies `git push` to Claude on purpose, so never look for another way to push. When
the human says it is done, repeat this check and continue. The yes still counts, so do not ask
again. If the push was rejected, report why and **STOP**. Never suggest a force push.

**2. Create the pull request.** Pass the body on standard input, with the quotes around `EOF` so the
shell leaves it alone:

```
gh pr create --base <default> --head <branch> --title "<title>" --label <label> --body-file - <<'EOF'
<body>
EOF
```

**Always pass `--head`.** Without it `gh` may push the branch by itself, which gets around the deny
rule.

If it fails, report the output and **STOP**. Run `gh pr list --head <branch>` before any second try:
the first call may have worked.

**3. Report.** End with the closing block: the pull request URL, the issue it will close, and how to
finish:

- On GitHub, pick **"Rebase and merge"**. It keeps every commit subject, and so every task ID, on
  the default branch. If `rebaseMergeAllowed` is false, say that it must be turned on in the repo
  settings first.
- After the merge, clean up locally:

  ```
  git checkout <default> && git pull --ff-only && git branch -D <branch>
  ```

  It has to be `-D`: a rebase merge gives the commits new SHAs, so git does not see the branch as
  merged and refuses `-d`.

**STOP.** The next step is a person reviewing the pull request.

---

## Guardrails

- **Never push**, by any route.
- **Never create a pull request without a yes.**
- **Never merge, approve, or turn on auto-merge.**
- **Never delete a branch.** Give the human the command.
- **Never write a file, stage or commit.**
