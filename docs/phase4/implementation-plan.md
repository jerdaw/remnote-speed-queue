# Phase 4 Implementation Plan

**Status:** Product decision and official RemNote toolchain gated
**Date:** 2026-07-10

## Gates

Phase 4 runtime implementation starts only after approval of the consolidated
[Phase 4 decision contract](decision-contract.md), which preserves the three
separate design packets in this directory. The deterministic local install is
now repaired:

- `.nvmrc` targets installed Node 22.13.1 and the manifest declares the
  Vitest/Vite-compatible Node families;
- the lockfile includes the required optional/transitive packages and
  `npm ci`, tests, TypeScript, and the legacy local build pass;
- a narrow `underscore@1.13.8` override clears the production audit finding;
- remaining audit findings are development-tooling only and are not force-fixed;
- the official current RemNote packaging contract remains an external gate and
  must not be inferred from the legacy local `remnote-plugin validate` command.

## Batch 1: Repair Deterministic Local Tooling

Detailed execution record: [toolchain-repair-plan.md](toolchain-repair-plan.md).

1. [x] Use the installed Node 22.13.1 runtime, declare
   `^20.19.0 || ^22.12.0 || >=24.0.0`, and align `@types/node` to Node 22.
2. [x] Update `.nvmrc`, README, `package.json`, and regenerate
   `package-lock.json`.
3. [x] Prove `npm ci`, `npm test`, and `npm run check-types` from a clean
   worktree.
4. [x] Run the legacy local build only as legacy evidence; separately verify
   the official RemNote packaging command when authoritative tooling becomes
   available.
5. [x] Commit the toolchain repair separately.

## Batch 2: Pure Timing State

1. Add failing tests for adaptive history/reducer semantics and temporary speed
   composition.
2. Implement pure utilities with no SDK or React dependency.
3. Add settings keys/defaults with fail-closed sanitizers.
4. Run focused tests and commit.

## Batch 3: Session Integration

1. Add failing tests for one-time deadline recalculation and reset boundaries.
2. Integrate session state with card tracking and the stable scalar scheduler.
3. Keep tag overrides, fixed delay, and automation behavior explicit.
4. Verify no unstable object/function enters the scheduling effect.
5. Run the full local test/type gate and commit.

## Batch 4: Bundled Alarm Registry

1. Add registry/fallback tests before assets or hook changes.
2. Add the approved bundled, redistributable tone files and dropdown.
3. Route the selected asset through the existing shared Web Audio buffer.
4. Preserve visual-first fallback and current volume semantics.
5. Inspect package contents, run the full local gate, and commit.

## Batch 5: RemNote Command Integration

1. Verify the command/hotkey API against the authoritative SDK/toolchain.
2. Add failing registration and unavailable-API tests.
3. Register approved user-assignable commands without default hard-coded keys.
4. Run full local verification and prepare the manual session checklist.
5. Do not publish, tag, or upload the plugin without explicit authorization.

## Manual Session

One RemNote session should validate the three selected tones, audio fallback,
adaptive warmup/change/reset, assigned speed commands, current/next-card
behavior, queue-exit reset, and absence of alarm bursts. Record the RemNote
version, runtime mode, plugin artifact identifier, assigned shortcuts, and any
blocked audio behavior.
