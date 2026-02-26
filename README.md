# claude-code-template

A reusable Claude Code configuration for agentic development — commands, agents, hooks, and project rules ready to drop into any new project.

---

## What's Included

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Project rules, workflow orchestration, self-improvement loop, code standards |
| `.claude/commands/push2git.md` | `/push2git` — diffs last commit, writes a professional commit summary to `.git/commits/commitN.md` |
| `.claude/commands/dump.md` | `/dump` — snapshots todo list, progress, and session context to `.claude/progress/dumpN.md` for session handoff |
| `.claude/agents/planner.md` | Planning agent — turns a goal into an ordered, atomic feature list written to `tasks/todo.md` |
| `.claude/agents/feature-builder.md` | Zero-context implementation agent — receives one feature spec, completes it, reports back |
| `.claude/settings.json` | Hooks: Python syntax check on write, debug artifact warnings, destructive command blocking, tmux reminder |

---

## Using for a New Project

```bash
git clone https://github.com/your-username/claude-code-template my-new-project
cd my-new-project
rm -rf .git && git init
git add . && git commit -m "chore: init from claude-code-template"
```

Then open Claude Code in that directory — CLAUDE.md and all agents/commands are live immediately.

---

## Workflow

**Starting a feature:**
```
use planner agent to plan [your goal]
```
Planner writes `tasks/todo.md` with an ordered feature list. Orchestrator feeds each feature to a fresh `feature-builder` subagent instance. Verify between each feature.

**Context getting full (~50%):**
```
/dump
/clear
```
Then start the new session with `@.claude/progress/dumpN.md`.

**End of work chunk:**
```
/push2git
```
Writes `.git/commits/commitN.md` with a suggested commit message and per-file change summaries. Review it, then commit manually when ready.

---

## Notes

- Never commit `.env` — it's in `.gitignore`
- `.git/commits/` is generated at runtime inside `.git`, so it's never tracked
- Add project-specific rules to the `## Lessons Learned` section in `CLAUDE.md` as you go