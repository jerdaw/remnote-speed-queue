# Phase 4 Temporary Hotkey Overrides Design

## Decision

Choose the scope and registration mechanism for temporary speed changes.

## Options

1. **Hard-coded DOM keyboard listeners.** Easy to prototype but unreliable in a
   sandboxed widget, conflict-prone, and inappropriate for RemNote-wide keys.
2. **User-assignable RemNote commands (recommended).** Register Faster, Slower,
   and Reset commands and let RemNote own shortcut assignment/conflicts.
3. **Visible widget controls only.** Reliable but not the requested hands-free
   workflow and adds persistent queue chrome.

## Recommended Behavior

- Register three commands only after the authoritative SDK/toolchain in use
  proves the command registration API:
  - `Speed Queue: Faster` multiplies the session override by `0.90`.
  - `Speed Queue: Slower` multiplies it by `1.10`.
  - `Speed Queue: Reset Temporary Speed` returns it to `1.0`.
- Do not ship hard-coded keys. The user assigns shortcuts in RemNote.
- Clamp the session hotkey adjustment to `0.50` through `2.00`.
- Apply the adjustment to the final computed alarm delay, so it behaves
  consistently in auto and fixed-delay modes.
- A hotkey change affects the current and following cards in this queue session.
  Recompute the current card deadline once from elapsed time; if the new
  deadline is already past, trigger once and never create a rescheduling burst.
- Reset when the queue session ends or the widget remounts.
- Never persist the temporary adjustment.
- Show a concise toast such as `Temporary speed: 90%` after each command.
- Composition order for auto mode is stored multiplier, adaptive adjustment,
  then hotkey adjustment. Explicit tag override replaces the stored multiplier
  but still accepts the temporary hotkey adjustment.

## Reversibility And Migration

There is no setting migration and no persisted state. Removing the registered
commands removes the feature completely. The runtime default is always `1.0`.

## Acceptance Criteria

- Pure tests cover faster/slower/reset, clamps, tag/adaptive composition,
  manual-delay composition, current-card deadline recalculation, and the
  already-past single-trigger rule.
- Registration tests fail closed when the supported command API is unavailable.
- Existing scheduler stability tests remain green.
- Manual RemNote validation assigns non-conflicting keys, verifies current and
  next-card behavior, and confirms reset on queue exit.

## Approval

Approve user-assignable RemNote commands with 10% steps and session scope, or
select option 1/3 and state different step/scope rules.
