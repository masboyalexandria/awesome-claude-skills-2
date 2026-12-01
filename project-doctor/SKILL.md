---
name: project-doctor
description: Diagnose why a project will not start — runtime versions, missing dependencies, .env gaps, port conflicts, stale build artifacts — with the exact fix command for every blocker. Deterministic checks, secret values never printed.
license: MIT
---

# Project Doctor — Why Won't It Start?

"It works on my machine" ends here. Point this skill at a project that
refuses to start and it runs a systematic health check instead of guessing:
runtime versions against the project's own pins, dependency state, `.env`
key parity, port conflicts, build artifacts, and git hygiene. Every blocker
comes with the exact command that fixes it.

## When to Use This Skill

- A project that worked yesterday refuses to start today
- A fresh clone fails on first run and nobody knows which setup step is missing
- Onboarding a new machine or teammate and verifying the environment before debugging code
- CI or a setup script needs a pass/fail environment gate

## What This Skill Does

1. **Runtime check** — compares the installed Node/Python version against `engines.node` / `requires-python` pins
2. **Dependency check** — verifies declared dependencies are actually installed, and that a lockfile exists
3. **`.env` parity check** — diffs `.env` key *names* against `.env.example` (values are never read into output), flags placeholders and git-tracked `.env` files
4. **Port and artifact checks** — probes localhost ports referenced by dev scripts, notes stale build artifacts and dirty git trees
5. **Verdict with fixes** — BLOCKED / DEGRADED / HEALTHY, blockers first, each with the exact command that fixes it

## How to Use

```bash
node scripts/doctor.mjs <project-dir> [--out <dir>]
```

Node 22+, zero dependencies, no network. Exit code 1 when blockers exist
(so it can gate CI or a setup script), 0 otherwise. With `--out` it also
writes `doctor.json` for machine consumption.

If you have no shell access, perform the same checks by reading the files:
compare `engines.node` / `requires-python` with the runtime version, diff
`.env` key *names* against `.env.example` (never read or print values),
check for `node_modules` / `.venv`, look for a lockfile, and test whether
the dev port is already listening.

## The verdicts

- 🔴 **BLOCKED** — at least one blocker: the project cannot start until it
  is fixed (missing `.env`, missing `node_modules`, wrong runtime major,
  `.env` tracked by git).
- 🟡 **DEGRADED** — it may start, but warnings predict pain: no lockfile,
  placeholder env values, port already in use, incomplete installs.
- 🟢 **HEALTHY** — every check passed. If the project still won't start
  after a clean doctor run, the bug is in the code, not the environment —
  say so and switch to debugging the code.

## Example

**User**: "My Next.js app won't start. Can you check what's wrong?"

**Output** (real run, evidence in `examples/predarena/doctor.json`):

```
🔴 BLOCKED — 1 blocker, 0 warnings, 4 pass

Blocker: .env is missing. .env.example declares 2 variables
(PREDARENA_BUILDER_SECRET, NEXT_PUBLIC_SOLANA_RPC_URL).
Fix: cp .env.example .env, then fill in the values.

Passing: runtime satisfies engines, 16/16 declared dependencies
installed, lockfile present, git tree clean.
```

Re-running after the fix is part of the loop: diagnose → fix →
re-diagnose until HEALTHY, or until the remaining failure is provably a
code bug.

## Tips

- Lead with the verdict and counts; do not bury the one missing `.env` under ten passes
- Never print secret values — report "missing: DATABASE_URL", never what any variable contains
- A green verdict means the environment is fine; if it still won't start, debug the code, not the setup

## Honest limits

- It verifies that env keys *exist*, not that their values are valid —
  a wrong API key passes parity and fails at runtime.
- Port probing covers localhost only; it cannot see cloud IAM, VPC, or
  remote database issues.
- Version-range parsing covers common forms; exotic ranges are reported
  as unproven rather than guessed.
- It diagnoses environment and setup. It does not debug application code.

## Common Use Cases

- "Why won't this project start on my machine?"
- Verifying a fresh clone before the first `npm run dev`
- Pre-flight check in onboarding docs or setup scripts
- Separating environment problems from code bugs during debugging

**Credit:** Built by Mas Boy (masboyalexandria) from real "won't start" debugging sessions; example runs are real project diagnoses kept as evidence.
