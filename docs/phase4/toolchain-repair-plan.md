# Phase 4 Deterministic Toolchain Repair Plan

**Status:** Blocked before lockfile regeneration; no technical edits retained
**Prepared:** 2026-07-10
**Scope:** Local Node/npm determinism only

## Goal

Restore a clean `npm ci` and align the declared Node contract with Vitest 4
without changing plugin runtime behavior or treating the legacy local build as
proof of the current official RemNote packaging contract.

## Baseline Evidence

Under installed Node `22.13.1` and npm `10.9.2`, the existing lockfile fails
`npm ci` with `ERESOLVE`: the root `@types/node@18` declaration conflicts with
Vitest 4.1.2 and Vite 8 peer ranges. Their compatible engine intersection is:

```text
^20.19.0 || ^22.12.0 || >=24.0.0
```

The baseline failure is reproducible and occurs before tests: `npm ci` reports
`ERESOLVE` because `@types/node@18` cannot satisfy the Vitest/Vite peers.

## Current Blocker

The first regeneration command (`npm install --package-lock-only
--ignore-scripts`) did not start. WSL returned
`Wsl/Service/E_UNEXPECTED` before npm emitted output while several other
repositories had active Linux jobs. Inspection confirmed `package-lock.json`
was unchanged, and the proposed `.nvmrc`/manifest edits were reverted.

Resume only after a fresh WSL process succeeds reliably. Then apply the
changes below and run the entire validation sequence once; do not use
`--force`, `--legacy-peer-deps`, or repeated retries.

## Changes

1. Set `.nvmrc` to the installed Node `22.13.1` reproducibility target.
2. Add the exact compatible Node-family range to `package.json#engines`.
3. Move `@types/node` to the Node 22 line.
4. Update the README prerequisite to Node 22 recommended and the supported
   engine families explicit.
5. Regenerate `package-lock.json` with npm 10.9.2; do not use `--force` or
   `--legacy-peer-deps`.

## Validation

1. Remove only generated `node_modules` through `npm ci`'s normal clean install.
2. Prove `npm ci` succeeds from the regenerated lock.
3. Run `npm test` and `npm run check-types`.
4. Run the existing local build only as legacy evidence and label it honestly.
5. Run `npm audit`, `git diff --check`, and inspect dependency/lockfile changes.
6. Keep the product decision, runtime implementation, SDK command API, native
   RemNote session, release, and publication outside this technical commit.

## Stop Conditions

Stop and document rather than force resolution if the compatible Node types
require a broad TypeScript/bundler migration, tests or type-checking regress,
or the lockfile changes unrelated direct dependency policy.
