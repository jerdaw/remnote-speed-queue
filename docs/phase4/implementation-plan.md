# Phase 4 Implementation Plan

**Status:** Decision and toolchain gated
**Date:** 2026-07-10

## Gates

Implementation starts only after the three design approvals in this directory.
It also requires a deterministic local install:

- current `npm ci` fails because the lockfile omits required `@emnapi/*`
  packages;
- lock regeneration then exposes the real policy mismatch: Vitest 4 requires
  Node 20+ while `.nvmrc`, README, and `@types/node` still declare Node 16/18;
- WSL returned `Wsl/Service/E_UNEXPECTED` twice during lock maintenance, so the
  unverified toolchain edits were reverted rather than forced or committed;
- the official current RemNote packaging contract remains an external gate and
  must not be inferred from the legacy local `remnote-plugin validate` command.

## Batch 1: Repair Deterministic Local Tooling

1. Confirm a supported Node line for Vitest 4 (recommended: Node 22 runtime,
   `engines.node >=20`, and compatible `@types/node`).
2. Update `.nvmrc`, README, `package.json`, and regenerate `package-lock.json`.
3. Prove `npm ci`, `npm test`, and `npm run check-types` from a clean worktree.
4. Run the legacy local build only as legacy evidence; separately verify the
   official RemNote packaging command when authoritative tooling becomes
   available.
5. Commit the toolchain repair separately.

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
