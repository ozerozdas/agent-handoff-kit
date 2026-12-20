# Agent Handoff Kit

Split coding work between two models: a strong model **plans and verifies**, a cheap model **implements**. Works with OpenCode, Claude Code, Aider or any agent harness.

## Contents

| Path | What it is |
|------|------------|
| `AGENTS.md` | Global engineering rules for every model (spec-first, smallest diff, verify before "done", safety). |
| `skills/handoff-plan/` | Creates a branch and writes a specification-grade plan a weaker model can execute without questions. |
| `skills/handoff-verify/` | Reviews the worker's diff against the plan: scope creep, silent deviations, missing criteria → approve / fix / reject. |
| `agents/verifier.md` | Cheap subagent that runs tests, typechecks, linters and builds and reports raw PASS/FAIL. Never edits code. |
| `templates/.handoff/` | `PLAN.md` and `PROGRESS.md` templates for the handoff protocol. |

## Flow

1. **Plan**: strong model runs `handoff-plan` and writes the plan on a `plan/*` branch.
2. **Implement**: cheap worker follows the plan and appends to `PROGRESS.md`.
3. **Check**: `verifier` runs the verification commands.
4. **Review**: strong model runs `handoff-verify`.
5. **Merge**: only approved branches.

## Install

```bash
# Claude Code
cp -r skills/* ~/.claude/skills/
# OpenCode
cp -r skills/* ~/.config/opencode/skills/
cp agents/verifier.md ~/.config/opencode/agents/
# Rules: copy or merge AGENTS.md into your global or project AGENTS.md
# Per project
cp -r templates/.handoff your-project/
```

Set the `model:` field in `agents/verifier.md` to a fast, cheap model you have access to.

> Note: the skills store numbered plans in `docs/plans/`, while `AGENTS.md` refers to `.handoff/PLAN.md` for single-plan projects. Pick the one that fits your workflow.

## License

MIT
