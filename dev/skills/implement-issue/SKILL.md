---
name: implement-issue
description: 'Agentic workflow for a GitHub issue: optional 3-variant design pick, separate planning, implementation, then independent review + validation by fresh agents in a fix loop, then PR. Project-agnostic — reads build/test/lint/architecture/design rules from a per-repo .implement-issue.md (generated on first run). Use when user says "implement issue #N", "work on issue", "pick up issue", "do issue #N", or asks to implement a GitHub issue. Flags: --solo (single-context, no subagents), --setup (regenerate setup file), --no-design / --design (force skip / force design phase).'
---

# Implement Issue (orchestrator)

You are the **orchestrator**. You run in the main session because subagents cannot spawn subagents. Every phase below runs in a **fresh agent**; you only pass issue numbers, refs and file paths between them — never your own reasoning, never one agent's narrative to another. That isolation is the point: reviewer and validator must not be primed by the implementer.

Agent types: `issue-designer`, `issue-planner`, `issue-implementer`, `issue-reviewer`, `issue-validator`. Installed as a plugin they are namespaced (`kombine-dev:issue-planner`) — use whichever name the Agent tool lists.

Keep your own context thin: read agent replies (one line each), read verdict lines, not full reports, unless deciding something.

`--solo` → skip the agents and do Steps 3–6 yourself in this context (old single-agent flow: implement, test, lint, self-review, PR). Use for trivial fixes.

## Step 0 — Project setup file

Skip if `.implement-issue.md` exists and `--setup` was not passed.

Scan the repo (manifests, Makefile, CI, CLAUDE.md, CONTEXT.md, docs/), infer tech, test, lint, build, docs, architecture rules the repo actually states. Ask the user only for gaps. Write:

```markdown
# implement-issue setup

## Tech
## Read before implementing
- <path> — <why>
## Architecture rules
## Test
## Static analysis
## Self-review
<review skill the reviewer agent should run, or "manual diff review">
## Design
<omit if the repo has no UI>
- design guide: <path to the design system's SKILL.md / README>
- design source: <artifact URL or folder>; kit conventions: <naming, companions, changelog>
- after promote: <how the design reaches this repo, e.g. "pull-design step 2">
## PR
- default branch / commit convention / CI gates
```

## Step 1 — Fetch & validate issue

```bash
gh issue view <N> --comments --json number,title,body,labels,url,comments,state
```

Read comments — they carry later decisions. Closed/locked → ask before continuing.
Insufficient (no clear goal, no acceptance criteria / repro) → invoke `/gh-issue-spec`, then continue.

## Step 2 — Branch + run dir

```bash
ISSUE=<N>
git fetch origin
DEFAULT=$(git symbolic-ref --short refs/remotes/origin/HEAD | sed 's@^origin/@@')
SLUG=$(gh issue view "$ISSUE" --json title --jq '.title | ascii_downcase | gsub("[^a-z0-9]+"; "-") | ltrimstr("-") | rtrimstr("-")' | cut -c1-50)
git checkout -b "feature/${ISSUE}-${SLUG}" "origin/${DEFAULT}"
BASE=$(git rev-parse HEAD)
RUN="$(git rev-parse --absolute-git-dir)/agent-run/${ISSUE}"   # inside .git → never committed
mkdir -p "$RUN"
```

Every agent prompt below gets: issue number + repo (`gh repo view --json nameWithOwner`), `RUN`, `BASE` where relevant, absolute path to `.implement-issue.md`.

## Step 3 — Design (conditional)

Run when `--design`, or the issue has label `needs-design`. If neither, but the issue clearly adds/changes UI, has no `## Design` section, and `.implement-issue.md` has a `## Design` section → ask the user once whether to run the design phase (suggest adding `needs-design`). Skip on `--no-design`, when the issue already has `## Design`, or the repo has no `## Design` setup.

1. Spawn **3 `issue-designer` agents in parallel** (one message, three Agent calls), mode `variant`, letters A/B/C, each with a different direction — pick three that genuinely differ for this issue (e.g. *minimal / reuse existing components*, *information-dense*, *bold / new interaction pattern*). Pass the `## Design` section text.
2. Read the three `variant-*.md` files. `AskUserQuestion`: one option per variant, label = title, description = idea + tradeoffs + url, `preview` = the ASCII sketch. "Other" lets the user ask for changes → resume that designer (SendMessage) with the feedback, re-ask.
3. Spawn one fresh `issue-designer`, mode `promote`, with the chosen variant file. Then apply the repo's **after promote** step yourself (e.g. `pull-design` step 2 into the hub — show the diff, don't commit hub changes).
4. Update the issue: append a `## Design` section (chosen artifact URL, design-source paths, one-line summary of the variant), remove `needs-design`, add `has-design` (create labels if missing). If the issue body or comments list companion issues in other repos that have UI, add the same `## Design` section there (those then skip their own design phase).

## Step 4 — Plan

Spawn `issue-planner` — it plans the smallest diff that meets the ACs (ponytail ladder, `### Skipped (YAGNI)` section). `PLAN_BLOCKED` → read the Open questions in `$RUN/plan.md`, ask the user, append the answers as an issue comment, re-spawn a fresh planner.

## Step 5 — Implement → review/validate loop

1. Spawn `issue-implementer` (first run). **Keep its agent ID** — fixes resume the same implementer (its context isn't the one that needs isolating). `IMPL_BLOCKED` → surface to user.
2. Round `k` (start 1): spawn **`issue-reviewer` (runs `ponytail:ponytail-review`; lean findings are blocking) and `issue-validator` in parallel, both fresh**, with `BASE`, `RUN`, `k`. Never pass them the implementer's reply, the plan's rationale, previous rounds' reports, or `disputed.md`.
3. Both `PASS` → Step 6.
4. Any `FAIL` → merge blocking findings into `$RUN/round-k/findings.md` (copy lines verbatim, prefix with source). Resume the implementer via `SendMessage` (load with `ToolSearch select:SendMessage` if deferred) with that path. Then round `k+1` with **new** reviewer + validator.
5. After round 3 still failing, or the same finding disputed twice → stop, show the user the open findings and `disputed.md`, ask how to proceed.

## Step 6 — PR

```bash
git push -u origin HEAD
gh pr create --title "<commit-prefix>: <concise title>" --body "$(cat <<'EOF'
## Summary
- <bullet>

## Design
<chosen variant url — omit if no design phase>

## Verification
- Review: PASS (round <k>)  ·  Validation: PASS — <n>/<n> criteria met
- [ ] <each `unverifiable` criterion from the last validate.md — manual check>

Closes #<N>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

Return the PR URL and a 3-line summary: rounds taken, findings fixed, anything disputed or left for manual check.

## Abort conditions

- Issue closed/locked → ask first
- Spec still ambiguous after `/gh-issue-spec` or planner blocked twice → stop, say what's missing
- Fix needs an architectural change → surface to user
- Loop cap hit (Step 5.5)
