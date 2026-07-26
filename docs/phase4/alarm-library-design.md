# Phase 4 Alarm Library Design

## Decision

Choose the supported alarm source and selection surface while preserving the
accepted visual-first runtime policy.

## Options

1. **Existing chime only.** No product change.
2. **Three bundled tones (recommended).** Add a dropdown for `Chime`, `Bell`,
   and `Soft Click`; all files ship with the plugin.
3. **Custom file or URL.** Adds file selection, validation, decode failures,
   privacy/security questions, and platform-specific storage behavior. Defer.

## Recommended Behavior

- New setting key: `alarmTone`.
- Values: `chime`, `bell`, `soft-click`.
- Default and missing-value migration: `chime`, mapped to the current
  `ding.mp3`, so existing behavior does not change.
- Tone files are repository-owned/generated or have documented redistribution
  rights, are short, and remain small enough for the plugin package.
- Resolve the selected tone through a closed registry; never fetch an arbitrary
  URL or local path.
- Preload only the selected tone and invalidate the shared decoded buffer when
  selection changes.
- Volume behavior remains `Off / Low / Medium / High`.
- The top-bar pulse and optional screen-border flash remain the reliable alarm;
  every tone remains best effort under sandbox/autoplay restrictions.
- No settings-page preview button in this batch because the current standard
  RemNote dropdown registration has no proven custom preview control. Validate
  tone distinction in the native/manual session instead.

## Reversibility And Migration

The current audio path remains the default. Removing the new selector later can
fall back to `chime` without touching any other setting. Unknown stored values
must sanitize to `chime`.

## Acceptance Criteria

- Registry tests cover all allowed values, fallback from unknown/blank values,
  stable default mapping, and distinct asset paths.
- Audio-hook tests or extracted pure helper tests cover selected-source changes
  without changing volume/fallback results.
- Build/package inspection proves every registry asset is present exactly once.
- Manual RemNote validation records audible distinction where audio is allowed
  and visual fallback where it is not.

## Approval

Approve the recommended bundled `Chime / Bell / Soft Click` library, or select
option 1/3 and state the desired tone set.
