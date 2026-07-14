# Roadmap - Enhanced Speed Queue

Strategic goals and planned technical improvements for the RemNote Speed Queue plugin.

*Phases 1, 2, and 3 have been completed and fully realized in the v0.2.x series. See CHANGELOG.md for details of those milestones.*

## Phase 4: Adaptive Intelligence (Planned)

Decision packets, the test-first implementation plan, and the repaired
deterministic local toolchain are ready under `docs/phase4/`. Remaining work is
deliberately gated so product semantics are not invented in code:

- [ ] **Approve Adaptive Learning**: choose the recommended opt-in,
      session-local pacing coach or another option from
      `docs/phase4/adaptive-learning-design.md`.
- [ ] **Approve Multi-Sound Library**: choose the recommended bundled
      `Chime / Bell / Soft Click` set or another option from
      `docs/phase4/alarm-library-design.md`.
- [ ] **Approve Hotkey Overrides**: choose the recommended user-assignable
      RemNote commands with 10% session steps or another option from
      `docs/phase4/hotkey-overrides-design.md`.
- [ ] **Implement Approved Phase 4 Batches**: follow
      `docs/phase4/implementation-plan.md`; keep official RemNote packaging and
      native/manual validation as explicit external gates.

---

*Last Updated: 2026-07-13*
