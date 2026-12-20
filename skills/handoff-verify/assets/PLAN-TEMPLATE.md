---
id: PLAN-042
title: Rate limit middleware
branch: plan/042-rate-limit-middleware
base: main
status: ready          # ready | executing | done | verified | rejected
executor: unassigned   # which model actually ran it: glm-5.2, kimi-k2.7-code, qwen3.5, ...
created: 2026-08-02
---

# PLAN-042: Rate limit middleware

## Context

Three sentences. What problem this solves, what constraint shapes the solution,
and what must not break. Enough for the worker to make a sane call at the one
decision the plan inevitably fails to cover — no more.

## Repo conventions

State anything the worker's harness will not know because it does not load this
project's config files. Only what this task actually depends on:

- Formatter: `./vendor/bin/pint` — run before finishing
- Imports: fully-qualified `use` statements at top, no aliasing
- Tests live in `tests/Feature/`, one class per middleware

## Files

| Path | Action | Anchor |
|---|---|---|
| `app/Http/Middleware/RateLimit.php` | NEW | — |
| `app/Providers/AppServiceProvider.php` | EDIT | inside `register()`, after the cache binding |
| `tests/Feature/RateLimitTest.php` | NEW | — |

## Specification

### app/Http/Middleware/RateLimit.php

Signature:
```php
public function handle(Request $request, Closure $next): Response
```

Dependencies: inject `Illuminate\Cache\RateLimiter` via constructor. Do not
instantiate it directly and do not add a facade import.

Behaviour:
1. Key is `sha1($request->ip() . '|' . $request->route()->getName())`
2. Limit 60 per minute; on exceed return 429 with a `Retry-After` header
3. When `config('ratelimit.enabled')` is false, return `$next($request)` immediately

### app/Providers/AppServiceProvider.php

Register the middleware alias `ratelimit` in `register()`. Do not modify the
existing middleware stack ordering.

### tests/Feature/RateLimitTest.php

Three cases: under limit passes, over limit returns 429 with the header present,
disabled config bypasses entirely.

## Do not touch

- The existing `throttle` middleware — this is additive, not a replacement
- `composer.json` — no new packages
- Any migration or database schema
- `.env` or any config file other than the new `config/ratelimit.php`

## Acceptance

```bash
php artisan test --filter=RateLimit    # 3 passed
./vendor/bin/pint --test               # no violations
php artisan route:list | grep -c ratelimit   # >= 1
```

## Manifest

When implementation is complete, write `docs/plans/PLAN-042.done.md` containing:

```markdown
## Changed
- path — one line on what changed

## Deviations
- Anything done differently from this plan, and why.
  Write "none" if there were none.

## Not done
- Anything in the plan left unimplemented, and what blocked it.

## Acceptance results
- Each command above, with its actual output.
```

The manifest is what makes review cheap — the reviewer reads it first and only
then looks at the parts of the diff it flags. Write it honestly; an unreported
deviation costs far more than a reported one.
