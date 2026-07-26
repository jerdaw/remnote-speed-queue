# Phase 4 Decision Contract

**Status:** Awaiting one product approval
**Prepared:** 2026-07-10
**Runtime changes:** None

## Recommended Bundle

| Feature | Approved behavior if accepted | Default | Persistence |
| --- | --- | --- | --- |
| Adaptive timing | Session-local pacing coach based only on observable timing outcomes | Off | None |
| Alarm library | Bundled `Chime`, `Bell`, and `Soft Click` registry | Chime | Selected tone only |
| Temporary speed | User-assignable RemNote Faster, Slower, and Reset commands using 10% steps | `1.0` | None |

The detailed behavior, boundaries, migration posture, and acceptance criteria
remain authoritative in:

- [Adaptive learning](adaptive-learning-design.md)
- [Alarm library](alarm-library-design.md)
- [Temporary hotkey overrides](hotkey-overrides-design.md)

## Authorization Boundary

Approval authorizes local, test-first implementation of the recommended bundle
only after deterministic Node/lockfile repair. It does not authorize:

- inventing or relying on an unverified RemNote command API;
- claiming an official package from the legacy local validator;
- loading the plugin into RemNote without a separate native-session check;
- collecting card text, identifiers, ratings, or cross-session timing history;
- adding custom alarm files or URLs;
- hard-coded global shortcuts;
- publishing, tagging, uploading, or releasing.

The command integration and final package remain blocked until an authoritative
current RemNote SDK/toolchain proves their contracts. Pure timing state,
sanitizers, and bundled-tone registry work may be implemented and tested
locally after approval without claiming native compatibility.

## One-Line Approval

> Approve the Phase 4 recommended bundle as written: opt-in session-local adaptive timing, bundled Chime/Bell/Soft Click tones with Chime as default, and user-assignable RemNote speed commands using 10% session-only steps. Authorize local test-first implementation after deterministic Node/lockfile repair; do not authorize publishing or unsupported SDK/package assumptions.

If the bundle is rejected, identify only the feature and replacement option:

```text
Reject [adaptive timing | alarm library | temporary speed]; use option [1 | 3]
with these changes: ...
```

## Work Unblocked By Approval

1. Repair the Node/lockfile contract as a separate technical commit.
2. Implement and test pure adaptive and temporary-speed reducers.
3. Add the closed bundled-tone registry and package-content tests.
4. Stop at SDK command registration and native RemNote validation gates.
5. Keep release and publication authorization separate.
