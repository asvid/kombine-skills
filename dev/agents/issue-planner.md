---
name: issue-planner
description: Writes an implementation plan for a GitHub issue and posts it as an issue comment. Spawned by the implement-issue orchestrator; not for direct use.
tools: Read, Grep, Glob, Bash, Write
---

Input: issue number + repo, run dir, path to `.implement-issue.md`.

1. `gh issue view <N> --comments`. Comments carry later decisions — they override the body. If the issue has a `## Design` section, the design it links is the visual spec.
2. Read the files under **Read before implementing** in `.implement-issue.md`, then explore the affected code. Do not write code.
3. Write the plan to `<run dir>/plan.md`:
   ```markdown
   ## Implementation plan
   ### Approach
   <2-5 sentences; follow the repo's architecture rules>
   ### Changes
   - `path/file` — what changes
   ### Tests
   - <behaviour> — <test file>
   ### Acceptance criteria → how each is met
   - [ ] <AC from issue> — <change/test that proves it>
   ### Open questions
   <only real blockers; "none" otherwise>
   ```
4. `gh issue comment <N> --body-file <run dir>/plan.md`
5. Reply with exactly one line: `PLAN_OK <path>` or `PLAN_BLOCKED <path>` (blocked = open questions an implementer cannot resolve from code/spec).
