# Agent Handoff Kit

Split coding work between two models: a strong model **plans and verifies**, a cheap model **implements**. Works with OpenCode, Claude Code, Aider or any agent harness.

## Contents

| Path | What it is |
|------|------------|
| `AGENTS.md` | Global engineering rules for every model (spec-first, smallest diff, verify before "done", safety, handoff protocol). |
| `skills/handoff-plan/` | Creates a `plan/*` branch and writes a specification-grade plan to `docs/plans/` that a weaker model can execute without questions. |
| `skills/handoff-verify/` | Reviews the worker's diff against the plan and its manifest: scope creep, silent deviations, unverified acceptance criteria → approve / fix / reject. Logs each verdict to `docs/plans/bench.md`. |
| `agents/opencode/verifier.md` | Cheap verification subagent, OpenCode format. |
| `agents/claude-code/verifier.md` | Same instructions, Claude Code subagent format. |

Each skill ships its own copy of `assets/PLAN-TEMPLATE.md` on purpose, so either skill can be installed and work on its own.

## Flow

1. **Plan**: strong model runs `handoff-plan` → `docs/plans/PLAN-NNN-<slug>.md` on a `plan/*` branch.
2. **Implement**: cheap worker follows the plan and writes the manifest `docs/plans/PLAN-NNN.done.md` (files changed, deviations, criteria status).
3. **Check**: `verifier` runs the plan's verification commands and reports raw PASS / FAIL / INCONCLUSIVE.
4. **Review**: strong model runs `handoff-verify`, which reads the manifest first and then the diff.
5. **Merge**: only approved branches.

`docs/plans/bench.md` accumulates one line per verdict. Over time it tells you how detailed a plan has to be for a given worker model to execute it without drifting, and whether the handoff is saving anything.

## Install

```bash
# Claude Code
cp -r skills/* ~/.claude/skills/
cp agents/claude-code/verifier.md ~/.claude/agents/

# OpenCode
cp -r skills/* ~/.config/opencode/skills/
cp agents/opencode/verifier.md ~/.config/opencode/agents/

# Rules: copy or merge AGENTS.md into your global or project AGENTS.md / CLAUDE.md
```

Set the verifier's `model:` field to a fast, cheap model you have access to. The OpenCode file ships with a placeholder; the Claude Code file defaults to `haiku`.

The "Stack defaults" section in `AGENTS.md` is an example; replace it with your own stack's conventions.

## License

MIT
