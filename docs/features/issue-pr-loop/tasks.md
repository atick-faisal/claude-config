# GitHub Issue to PR Loop — Tasks

| ID | Description | Complexity | Suggested Model | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| ISSUE-PR-LOOP-01 | `/issue`: new `skills/issue/SKILL.md` with the "when it applies" check, fixed body, one default label, draft and yes before creating, then the issue number put in the branch name | moderate | opus | done | Q2; hand test: create this feature's own issue |
| ISSUE-PR-LOOP-02 | `/feature-plan`: create `<type>/<slug>` before writing `plan.md`, with the three cases that stop and ask; suggest `/issue` at the end of both paths | small | sonnet | pending | depends on -01; Q2 |
| ISSUE-PR-LOOP-03 | `/implement`: stop on the default branch when the convention applies, offering `/issue` or "carry on here"; add it to the list of STOPs | small | sonnet | pending | depends on -01; Q2 |
| ISSUE-PR-LOOP-04 | `/pr`: new `skills/pr/SKILL.md` with its stop checks, the push command for the human, draft and yes, `gh pr create --head`, `Closes #N`, and the rebase merge reminder | moderate | opus | pending | depends on -01; Q1, Q4; hand test: open this feature's own PR after -05 |
| ISSUE-PR-LOOP-05 | Name the new commands: next-step suggestions in `commit-task` and `audit-feature`, command lists in `CLAUDE.md` and `templates/project-claude.md` | trivial | haiku | pending | depends on -01, -04; keep `CLAUDE.md` to a line or two |
