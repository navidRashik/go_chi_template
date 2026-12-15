# AGENTS.md

## Tests must be parallel

Every test in this repo must be safe to run at the same time as every other test.
CI runs them in parallel, often on a shared self-hosted runner, so a serial or
order-dependent test slows every PR.

- Isolated state: each test, suite or shard gets its own database (unique name per
  process or shard), temp dir and cache keys. No shared globals, no fixed host
  ports (let Docker or the OS pick a free one), no reliance on test order.
- Go: call `t.Parallel()` where state allows; run with `go test -p N -parallel N`.
  Keep expensive setup (password hashing, schema loads, image builds) out of the
  per-test path: do it once per process or use test-only cheap settings.
- BDD/ATDD: every feature or suite must run on its own, so CI can shard features
  across processes or jobs and balance them by measured time.
- JS/Python: the test runner's parallel mode must pass (`vitest`/`jest` workers,
  `pytest -n auto`).
- Deterministic: no sleeps to wait for state, no wall-clock or random data without
  a fixed seed. A test that fails only under parallel load is a bug, not a flake.

CI budget: PR checks finish in 10 minutes or less; a deploy (build, push, roll,
health check) takes 3-5 minutes; 10 minutes is the hard ceiling from merge to
running in production (where a merge deploys; repos without automatic deploys
keep only the PR-check budget). Do not merge a change that breaks this budget unless the
PR records why and how it will be brought back under it.

Run tests locally with the same parallel settings CI uses.

Model use: follow the global rule in ~/.claude/CLAUDE.md 'Model use and cost' (Z.ai Flash first, then Haiku 5.5 for browser/desktop and mechanical work, Sonnet 5.5 decides and verifies in a fresh session, Opus 5.5 for architecture/security/diagnosis after a second failure; Haiku never completes a one-way action alone and stays under 100K-token prompts); the global file wins on conflict.
