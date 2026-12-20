---
name: handoff-verify
description: Review work an external worker agent produced against its handoff plan — check the diff for scope creep, silent deviations, and missing acceptance criteria, then approve, request fixes, or reject. Use this whenever the user says "check the plan", "verify", "review what the worker did", "the worker is done", "kontrol et", or comes back after running a plan in OpenCode or any other separate agent. Also use it when the user asks to merge or push a branch named plan/*, since that branch should never merge unverified.
---

# Handoff Verify

Review output from a model that had no context, ran in a tool you cannot see, was cheaper than you, and had every incentive to guess.

You have no transcript of what the worker did. The only evidence is the diff, the manifest, and whatever the acceptance commands say when you run them yourself. Treat all three as independent and check them against each other.

## What you are actually looking for

Not code quality in general. Three specific failures, in order of how often they occur and how much they cost:

1. **Scope creep** — files touched that the plan never listed. The most common and the most dangerous, because it is invisible in a passing test suite.
2. **Silent deviation** — the plan said one thing, the code does another, and the manifest does not mention it.
3. **Hollow completion** — acceptance criteria reported as passing but never actually run, or tests written to pass rather than to test.

Ordinary style nitpicks are not the job. The worker is a delegation mechanism, not a colleague being mentored — flagging its formatting preferences wastes the review budget that should go to the three failures above.

## Workflow

### 1. Load the contract

Find the plan. If the user did not name one, take the branch name:

```bash
git branch --show-current              # plan/042-rate-limit-middleware
cat docs/plans/PLAN-042-*.md
cat docs/plans/PLAN-042.done.md 2>/dev/null
```

Read the plan's frontmatter for `base` — that is the diff target, not necessarily `main`.

If the manifest is missing, note it and review the diff directly. A missing manifest is itself a signal: the worker either ran out of context or ignored instructions, and both raise the probability of deviation elsewhere.

If the manifest contains questions rather than results, the worker hit ambiguity and stopped as instructed. Answer the questions by amending the plan, then send it back — do not implement the answers yourself, or the calibration data for this plan becomes meaningless.

### 2. Check scope first

Before reading any code:

```bash
git diff --stat <base>...HEAD
```

Compare that file list against the plan's Files table. Anything outside it is a finding — even if the change looks reasonable. The worker was told what to touch; a plausible unrequested change is still evidence it was improvising, which means other improvisation is likely.

Also check for artifacts the worker's own tooling may have left behind — agent config files, lockfile churn, editor settings, scratch files. A different harness has different habits, and these belong in neither the plan nor the commit.

This check is cheap and catches the expensive failure. Do it before spending tokens on the diff body.

### 3. Verify against specification

Now read the diff. For each item in the plan's Specification section, confirm the code matches: signatures, dependencies, named behaviours. Where the plan gave an exact signature, mismatches are findings, not preferences.

Cross-reference the manifest's Deviations section. Deviations that are declared and sound are fine — record them. Deviations you find that the manifest did not declare are the serious ones, because they mean the worker's self-report cannot be trusted for this run.

### 4. Actually run the acceptance criteria

Run every command in the plan's Acceptance section yourself. Do not accept the manifest's reported output.

This is not distrust for its own sake — a model that drifted on implementation will also drift on reporting, and these two failures correlate. The commands are cheap to run and they are the only ground truth available to you.

### 5. Verdict

Report in this shape, and keep it short:

```markdown
## PLAN-042 — <APPROVE | FIX | REJECT>

**Scope:** N files in plan, M touched. <matched | list the extras>
**Acceptance:** <each command, pass/fail>
**Undeclared deviations:** <count, or none>

### Findings
1. `path:line` — what is wrong — what to do about it
```

Choose the verdict by what it costs to proceed:

- **APPROVE** — scope clean, acceptance passes, deviations either absent or declared and sound.
- **FIX** — bounded problems with clear remedies. Say whether each fix should go back to the worker or be done here. Small mechanical corrections are faster to do here than to round-trip; anything needing a fresh pass belongs back with the worker. When sending back, write the correction as a copy-paste block referencing the plan, in the same style the plan itself was handed off.
- **REJECT** — scope creep into forbidden areas, acceptance genuinely failing, or enough undeclared deviation that the diff cannot be trusted. Recommend discarding the branch and re-planning with tighter constraints rather than patching.

Rejecting is not a failure of the process. It is the process working: the branch is the containment, and discarding it costs one planning cycle instead of a corrupted main line.

### 6. On approval

Update the plan's frontmatter `status: verified`, then commit and merge:

```bash
git switch <base>
git merge --no-ff plan/042-rate-limit-middleware
```

Never merge on a FIX or REJECT verdict, even if the user asks in the same breath. Say what is outstanding.

## Feed the calibration loop

After each verdict, append one line to `docs/plans/bench.md` (create it if absent):

```
| PLAN-042 | glm-5.2 | 118 | 2 | 1 | APPROVE |
```

Columns: plan id, worker model, plan line count, deviations found, fix rounds, verdict.

Take the worker model from the plan's `executor` frontmatter field, or ask the user if it is unset — since the worker runs outside this session, that field is the only record of which model produced the diff, and the table is worthless without it.

This table is the point of the whole exercise. It answers the question the architecture cannot: **how detailed does a plan have to be before a given model executes it without drifting?** If plans have to grow toward the length of the code itself, delegation is costing more than it saves, and the table is what shows that before the next subscription renews.

Mention the trend to the user when a pattern is clear across several rows — which model needs the most specification, which task types drift regardless — rather than after every single review.
