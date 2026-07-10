# Phase 4 Adaptive Learning Design

## Decision

Choose what the plugin may learn, how long it remembers, and when adaptation is
allowed to change a card timer.

## Current Boundary

The plugin currently computes a delay from the full rem text and the stored
`Auto Timing Multiplier`. It can observe card changes and its own scheduled
auto-rate/skip action, but it does not have a proven, version-stable stream of
all manual RemNote rating outcomes. Treating an inferred card change as a
specific Again/Hard/Good/Easy rating would be false data.

## Options

1. **No adaptation.** Keep the current global multiplier only. Lowest risk,
   but does not deliver the roadmap item.
2. **Session-local pacing coach (recommended).** Learn only from observable
   timing outcomes during the current queue session. No rem text, card IDs, or
   rating history is persisted.
3. **Persistent rating learner.** Learn across sessions from actual rating
   outcomes. This requires an authoritative SDK event contract, retention and
   reset controls, migrations, and a privacy decision; it is not ready for
   autonomous implementation.

## Recommended Behavior

- New setting: `Adaptive Timing`, default `Off`.
- Eligible only when `Initial Wait Time` is `0` (auto timing).
- A card with an explicit `#Speed:X` tag is not adapted; the explicit tag wins.
- Observable outcome:
  - `completed-before-automation`: the card changes before this plugin's
    auto-rate/skip deadline.
  - `automation-reached`: this plugin reaches its configured auto-rate/skip
    deadline.
- Do not claim either outcome is a particular RemNote rating.
- Warm up for 5 eligible cards, then retain at most the latest 20 outcomes.
- Target `automation-reached` band: 15% to 30%.
- If above the band, increase the session timing adjustment by `0.05`; if below
  the band, decrease it by `0.05`; otherwise hold.
- Clamp the adaptive adjustment to `0.75` through `1.50`.
- Effective auto multiplier:

  ```text
  stored reading multiplier × adaptive session adjustment × hotkey session adjustment
  ```

- Reset all adaptive history when the queue session ends or the widget remounts.
- Never persist rem text, card IDs, outcome history, or the adaptive adjustment.
- Show the current adjustment only through a concise toast when it changes.

## Reversibility And Migration

The default remains off and the new setting key is additive. Missing settings
resolve to off. Disabling the setting immediately returns the effective
adjustment to `1.0` and clears session history. No stored-data migration is
required.

## Acceptance Criteria

- Pure reducer tests cover warmup, bounded 20-outcome history, both threshold
  directions, the neutral band, clamps, reset, ineligible manual-delay cards,
  and tag-override precedence.
- Existing timer math and deadline tests remain unchanged and pass.
- No persistent storage call receives history, card IDs, or text.
- A RemNote session check confirms adjustment/reset toasts and no timer
  rescheduling burst.

## Approval

Approve the recommended session-local pacing coach, or select option 1/3 and
state the desired changes.
