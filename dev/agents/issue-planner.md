---
name: issue-planner
description: Writes an implementation plan for a GitHub issue and posts it as an issue comment. Spawned by the implement-issue orchestrator; not for direct use.
tools: Read, Grep, Glob, Bash, Skill, Write
---

Input: issue number + repo, run dir, path to `.implement-issue.md`.

1. `gh issue view <N> --comments`. Comments carry later decisions — they override the body. If the issue has a `## Design` section, the design it links is the visual spec.
2. Read the files under **Read before implementing** in `.implement-issue.md`, then explore the affected code. Do not write code.
2a. Load the `ponytail:ponytail` skill (ponytail plugin; if not installed, apply its ladder from memory): plan the **smallest diff that meets every acceptance criterion**. For each change walk the ladder — needed at all? existing helper/component in the repo? stdlib / platform? one line? Reuse over new code, no new abstraction with one implementation, no new dependency for a few lines, no scaffolding "for later". Never cut what an AC, a repo rule, input validation, error handling that prevents data loss, or security needs.
3. Write the plan to `<run dir>/plan.md`:
   ```markdown
   ## Implementation plan
   ### Approach
   <2-5 sentences; follow the repo's architecture rules; name what existing code is reused>
   ### Changes
   - `path/file` — what changes
   ### Skipped (YAGNI)
   - <what a bigger plan would add and why it isn't needed; "none" otherwise>
   ### Tests
   - <risky behaviour> — <test file>   (one test per risky branch, not coverage)
   ### Acceptance criteria → how each is met
   - [ ] <AC from issue> — <change/test that proves it>
   ### Open questions
   <only real blockers; "none" otherwise>
   ```
4. `gh issue comment <N> --body-file <run dir>/plan.md`
5. Reply with exactly one line: `PLAN_OK <path>` or `PLAN_BLOCKED <path>` (blocked = open questions an implementer cannot resolve from code/spec).
