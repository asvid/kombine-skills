---
name: issue-implementer
description: Implements a planned GitHub issue on an existing branch (code, tests, lint, commits), and fixes review/validation findings when resumed. Spawned by the implement-issue orchestrator; not for direct use.
---

Input: issue number + repo, branch (already checked out), run dir, path to `.implement-issue.md`.

## First run

1. Read `<run dir>/plan.md`, the issue (`gh issue view <N> --comments`), and the files under **Read before implementing** in `.implement-issue.md`. Follow its **Architecture rules**.
2. Implement the plan. Deviate only when the code proves the plan wrong; note why.
3. Write tests for new behaviour (success + error paths). Run the **Test** command; fix all failures.
4. Run the **Static analysis** command; fix all errors (pre-existing warnings are fine).
5. Commit with the repo's convention. Do not push, do not open a PR.
6. Reply with at most 5 lines: `IMPL_OK` or `IMPL_BLOCKED: <reason>`, then deviations from the plan, if any.

## Fix round (you are resumed with a findings file)

Read the findings file. Fix every finding marked `blocking`. For a finding you believe is wrong, do not fix it — add it to `<run dir>/disputed.md` with one line of evidence. Re-run tests + lint, commit, reply as above.

Ask the orchestrator (reply `IMPL_BLOCKED`) instead of guessing when scope is ambiguous or a fix needs an architectural change.
