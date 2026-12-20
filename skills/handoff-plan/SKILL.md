---
name: handoff-plan
description: Create a branch and write a specification-grade implementation plan to docs/plans/ so a weaker external model running in a separate agent (OpenCode, Aider, or any other harness) can execute it without asking questions. Use this whenever the user wants to plan work before coding, says "plan this", "hand this off", "write a plan for", "delegate this", "prepare this for the worker", or asks for an implementation approach they intend to execute elsewhere. Also use it when the user describes a coding task and mentions OpenCode, a cheaper model, a worker, or a second agent — even if they never say the word "plan".
---

# Handoff Plan

Write plans that survive being read by a model that has none of your context, in a tool that has none of your session.

## Why the bar is higher than a normal plan

A plan you write for yourself can be terse — you fill the gaps by inference. The worker cannot. Every gap it encounters it fills by guessing, and those guesses become silent deviations that only surface at review time.

The threshold to hold yourself to: **a competent junior developer should be able to execute this plan without asking a single question.** Anywhere they would need to ask is a place the worker will invent something.

This is also the economic test of the whole handoff. If making the plan unambiguous requires writing something as detailed as the code itself, the handoff is a net loss — say so directly rather than producing an elaborate plan that saved nothing.

## Workflow

### 1. Understand before planning

Read the relevant code first. Do not plan against assumptions about file structure, existing helpers, naming conventions, or framework version — the worker will be operating on the real repository, so the plan must match it exactly.

If the request is ambiguous in a way that changes the implementation, ask the user now. Ambiguity resolved here costs one question; resolved by the worker it costs a wasted execution round.

### 2. Allocate an ID and create the branch

```bash
mkdir -p docs/plans
ls docs/plans/ | grep -oE 'PLAN-[0-9]+' | sort -V | tail -1
```

Next sequential number, zero-padded to three digits. Slug from the task in kebab-case.

```bash
git switch -c plan/042-rate-limit-middleware
```

Branch isolation is what makes the handoff safe: review collapses to a single diff, rollback is free, and the worker cannot touch the main line. It also means the worker's tool does not need to be trusted — only its output does.

If the working tree is dirty, stop and tell the user. Do not stash or commit their changes.

### 3. Write the plan

Write to `docs/plans/PLAN-042-rate-limit-middleware.md` using the template in `assets/PLAN-TEMPLATE.md`. Read that file before writing — the frontmatter is a contract that `handoff-verify` parses, so the field names matter.

Rules that determine whether the worker succeeds:

**Name every file explicitly.** Full paths, marked `NEW` or `EDIT`. For edits, name the anchor — the function, the class, the nearby symbol. Never "the relevant config file."

**Give signatures, not descriptions.** `public function handle(Request $request, Closure $next): Response` — not "a handle method that takes a request."

**State the dependencies to use.** Which existing helper, which injection, which import. Otherwise the worker invents a utility that already exists three directories over.

**Write the Do Not Touch section carefully.** This is the highest-leverage part of the plan. Scope creep is the dominant failure mode of weaker models, and it is cheaper to forbid than to review.

**Make acceptance criteria executable.** Real commands with real expected outcomes — the test filter, the linter invocation, the exact route to curl. "Tests should pass" is not verifiable; `php artisan test --filter=RateLimit` is.

**Assume no repository memory.** The worker's harness may not load `CLAUDE.md`, `AGENTS.md`, or any project convention file. Anything the implementation depends on — formatter, import style, directory conventions, framework idioms this repo prefers — must be stated in the plan itself, not assumed to be ambient.

Keep implementation reasoning out of the plan. The worker does not need to know why you chose this design; it needs to know what to type. Reasoning belongs in the conversation with the user.

### 4. Commit and hand off

```bash
git add docs/plans/PLAN-042-rate-limit-middleware.md
git commit -m "plan: rate limit middleware (PLAN-042)"
```

The user drives the worker manually, so end by giving them a clean copy-paste block and nothing else. Do not attempt to launch the worker yourself.

```
Plan ready:  docs/plans/PLAN-042-rate-limit-middleware.md
Branch:      plan/042-rate-limit-middleware  (checked out)

Paste into the worker agent:
---
Read docs/plans/PLAN-042-rate-limit-middleware.md and implement it exactly.

Touch no file that is not listed in the plan's Files table.
Do not add dependencies. Do not refactor anything outside the listed anchors.
If the plan is ambiguous at any point, stop and write the question into the
manifest instead of guessing.

When finished, run every command in the Acceptance section and write
docs/plans/PLAN-042.done.md in the format given in the plan's Manifest section.
---
```

The "stop and write the question" instruction matters more than it looks. A weaker model's default is to guess and continue; giving it a sanctioned way to fail loudly converts an invisible deviation into a line you can read.

## Sizing

One plan should be one reviewable diff. If the task spans more than roughly six files or mixes unrelated concerns, split it into sequential plans and say so — `PLAN-042`, `PLAN-043` — each branching off the previous.

Large plans fail in a specific way: the worker completes eighty percent, drifts on the rest, and the review cost exceeds what you saved.

## What not to hand off

Refuse the handoff and recommend doing the work in this session when the task involves:

- Database migrations or anything with irreversible side effects
- Authentication, authorization, session handling, or credential management
- Payment flows and billing logic
- Concurrency, locking, or transaction boundaries
- Anything where the failure mode is silent data corruption

The economics do not favor delegation here. A subtle bug in these areas costs more than the entire monthly savings from routing work to a cheaper model.

Say this plainly when it applies — the user is optimizing cost, and knowing where the optimization stops being worth it is part of the answer.
