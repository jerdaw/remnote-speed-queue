# Phase 4 Deterministic Toolchain Repair Plan

**Status:** Complete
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

The process channel later completed several independent commands reliably, so
the documented resume condition was met. The repair then completed without
force or legacy peer flags.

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

## Completion Evidence

| Check | Result |
| --- | --- |
| Runtime | Node 22.13.1, npm 10.9.2 |
| Engine contract | `^20.19.0 || ^22.12.0 || >=24.0.0` |
| Frozen install | `npm ci` passed; 609 packages installed |
| Tests | 2 files, 9 tests passed |
| TypeScript | `npm run check-types` passed |
| Production audit | 0 vulnerabilities after an `underscore@1.13.8` root override |
| Full audit | 29 development-tool findings remain; no broad/forced upgrade applied |
| Legacy build | Passed; webpack reported three existing asset-size warnings |
| Official packaging | Still unverified and external; legacy validation is not authoritative proof |
| Lock review | Direct runtime specs unchanged; 35 packages added, 4 removed, and 27 versions corrected/resolved |

A full `npm audit fix --dry-run` analysis was interrupted by another
`Wsl/Service/E_UNEXPECTED`. It was read-only and produced no usable proposal.
The remaining development-tool findings are therefore recorded rather than
speculatively upgraded in this deterministic-install batch.

The lock expansion is primarily missing optional platform bindings
(`@emnapi/*` and `@esbuild/*`) plus regenerated transitive placements. The only
root development-spec change is `@types/node`; the runtime-spec map is
unchanged. Version changes include the expected current Vite esbuild line,
transitive parser/config packages, Node types, and the patched Underscore.
