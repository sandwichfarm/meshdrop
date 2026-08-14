---
gsd_state_version: '1.0'
milestone: v0.18.0
milestone_name: FIPS-Native Discovery and WebRTC Transport
status: planning
last_updated: '2026-08-13'
last_activity: 2026-08-13
progress:
  total_phases: 4
  completed_phases: 0
  total_plans: 0
  completed_plans: 0
  percent: 0
---

# Project State

## Project Reference

See: `.planning/PROJECT.md` (updated 2026-08-13)

**Core value:** Files must transfer between trusted peers over the route MeshDrop claims it selected, with encrypted bytes, receiver verification, and no silent fallback.
**Current focus:** Phase 22 — Two-Node FIPS Endpoint Truth.

## Current Position

Phase: 22 of 25 (Two-Node FIPS Endpoint Truth)
Plan: Not planned
Status: Ready to plan
Last activity: 2026-08-13 — Created v0.18.0 roadmap with complete requirement traceability.

Progress: [░░░░░░░░░░] 0%

## Performance Metrics

**Velocity:**
- Total plans completed: 0
- Average duration: —
- Total execution time: 0 hours

**By Phase:**

| Phase | Plans | Total | Avg/Plan |
|-------|-------|-------|----------|
| 22. Two-Node FIPS Endpoint Truth | 0 | — | — |
| 23. Private Route Authorization and Credentials | 0 | — | — |
| 24. Per-Node FIPS Gateway and Relay Policy | 0 | — | — |
| 25. Bidirectional FIPS WebRTC Proof and Operations | 0 | — | — |

**Recent Trend:**
- Last 5 plans: —
- Trend: Not established

## Accumulated Context

### Decisions

Decisions are logged in `.planning/PROJECT.md`. Current milestone boundaries:

- Phase 22: Native-host ICE is a bounded Linux/browser-namespace experiment, not a production-path gate.
- Phase 23: FIPS identity and gateway authority remain addressed, encrypted, session-bound metadata; no public federation dependency.
- Phase 24: Production WebRTC uses one FIPS-bound Coturn gateway per node, relay-only, with no fallback.
- Phase 25: A FIPS WebRTC claim requires two browsers, bidirectional hashes, fresh approved `relay`/`relay` pairs, both-node FIPS deltas, and no fallback.

### Pending Todos

None yet.

### Blockers/Concerns

- Current runtime has no two-node browser FIPS WebRTC proof and no configured FIPS TURN/TURNS gateway.
- Existing `test:instance-ice-bridge` has an invalid non-hex Pollen fixture; Phase 25 must correct it before treating bridge proof as trusted.

## Deferred Items

| Category | Item | Status | Deferred At |
|----------|------|--------|-------------|
| Native FIPS ICE optimization | Auto-rank native host ICE only after a real browser-owned FIPS interface proves the direct mode. | Deferred to future requirement FOPT-01/FOPT-02 | 2026-08-13 |
| Overlay generalization | Reuse the verified FIPS gateway/grant/proof contract for Pollen, Tor, I2P, and Loki after this milestone. | Deferred to FOPT-04 | 2026-08-13 |

## Session Continuity

Last session: 2026-08-13
Stopped at: Roadmap created; Phase 22 is ready for planning.
Resume file: None
