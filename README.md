# Kombine skills

Agent skills for [Kombine](https://kombine.dev), the minimalist Pomodoro + task app. They let Claude Code, Cursor, Codex and other agents read and manage your Kombine account through the [API](https://kombine.dev/docs/power-users/api/).

Step-by-step guide, in five languages: **[kombine.dev/docs/power-users/ai-agents](https://kombine.dev/docs/power-users/ai-agents/)**.

| Skill | What it does |
|---|---|
| `kombine` | Tasks, focus sessions, activities, goals, timer and stats: "what's due today?", "add a task", "log 45 min on the importer", "how's my streak?" |

## 1. Create a token

At [app.kombine.dev](https://app.kombine.dev) go to **Settings › Account › Personal access tokens** and create one with only the permissions you need ([docs](https://kombine.dev/docs/power-users/access-tokens/)). Then add it to your shell profile:

```bash
export KOMBINE_TOKEN='kmb_pat_…'
```

Restart your agent so it picks up the variable. Don't paste the token into a chat.

## 2. Install

**Claude Code** (plugin, updates with `/plugin marketplace update kombine`):

```
/plugin marketplace add asvid/kombine-skills
/plugin install kombine@kombine
```

**Any agent** ([skills CLI](https://github.com/vercel-labs/skills): Claude Code, Cursor, Codex, Copilot, …):

```bash
npx skills add asvid/kombine-skills          # pick skills and agents interactively
npx skills add asvid/kombine-skills -g -a claude-code   # all skills, globally, for Claude Code
npx skills update                                       # later
```

**Manually:** copy a folder from `skills/` into your agent's skills directory (e.g. `~/.claude/skills/`).

## Dev workflow plugin (`kombine-dev`)

Separate plugin, not needed to use Kombine. `implement-issue` takes a GitHub issue to a PR: optional 3-variant design pick, a planning agent, an implementation agent, then a reviewer and a validator that start from fresh context every round, so they aren't primed by the implementer. Findings loop back to the implementer (max 3 rounds), then it opens the PR. Repo-specific commands live in `.implement-issue.md`, generated on first run.

```
/plugin install kombine-dev@kombine
```

## Requirements

Only `curl`, which macOS and Linux include. If `jq` is installed, the agent uses it to keep large responses short.

## License

MIT
