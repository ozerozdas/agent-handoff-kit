# Global engineering rules (all models, all projects)

These apply on top of any project-level AGENTS.md. Project rules win on conflict.

## Working style
- Spec-first: if no plan exists for a non-trivial task, plan before coding.
- "Boring done beautifully": follow existing project patterns; do not introduce new libraries, layers or abstractions unless asked.
- Smallest correct diff. No drive-by refactors, renames or reformatting of untouched code.
- Read before you edit. Never edit a file region you have not read in this session.
- Never fabricate APIs, config keys, CLI flags or package names. Verify by grep, docs or vendor source.

## Verification
- After each logical change, run the narrowest check that proves it (single test, typecheck, analyzer).
- Do not say "should work" or "done" without a passing command to back it.
- Two failed fixes for the same error → stop, summarize attempts, ask.

## Context hygiene
- Delegate broad codebase searches and library/dependency research to your search/research subagent, if your harness has one.
- Don't paste large files or logs into the conversation; quote only relevant lines.
- Keep a todo list for multi-step work and update it as you go.

## Stack defaults (unless project says otherwise)
> Example only: replace these with your own stack's conventions.

- Laravel: Pest tests, Pint formatting, PHPStan; Form Requests for validation; no logic in controllers beyond orchestration.
- React/TS: strict TypeScript, no `any` without a comment explaining why; run `tsc --noEmit`.
- Flutter: `flutter analyze` clean; no business logic in widgets.
- Docker: don't change base images or exposed ports without saying so.

## Safety
- Never run destructive commands (dropping DBs, `rm -rf`, force push, `migrate:fresh` on non-local env) without explicit approval.
- Never commit secrets. Never print `.env` contents.

## Handoff protocol
- Plans live in `docs/plans/PLAN-NNN-<slug>.md`, one per `plan/*` branch (written by the `handoff-plan` skill).
- When implementation is complete, write the manifest `docs/plans/PLAN-NNN.done.md` in the format given in the plan's Manifest section.
- When executing a plan written by another model, do not redesign it; record disagreements under "Deviations" in the manifest and continue with the plan unless it is clearly wrong.
