# Roadmap: MeshDrop v0.18.0 FIPS-Native Discovery and WebRTC Transport

## Overview

This milestone turns the current FIPS signaling-only state into a proven private WebRTC route. It first establishes two real MeshDrop endpoints on the same FIPS mesh, then authorizes private route sessions and credentials, deploys the production per-node FIPS gateway with fail-closed relay policy, and finally proves bidirectional browser bytes with route-specific evidence. The bounded native-host ICE experiment records direct-mode feasibility but cannot delay the per-node gateway path.

## Phases

**Phase Numbering:**
- Integer phases (22–25): planned v0.18.0 milestone work continuing after archived Phase 21
- Decimal phases: urgent insertions only; execute between surrounding integer phases

- [ ] **Phase 22: Two-Node FIPS Endpoint Truth** - Establish mutually verified MeshDrop endpoints and baseline FIPS topology evidence.
- [ ] **Phase 23: Private Route Authorization and Credentials** - Authorize trusted encrypted FIPS sessions and issue bounded local gateway credentials.
- [ ] **Phase 24: Per-Node FIPS Gateway and Relay Policy** - Provide the production FIPS-bound TURN path and force it to fail closed.
- [ ] **Phase 25: Bidirectional FIPS WebRTC Proof and Operations** - Prove browser bytes over approved relays and make the topology operable.

## Phase Details

### Phase 22: Two-Node FIPS Endpoint Truth
**Goal**: Operators can run two named MeshDrop nodes that mutually prove their FIPS identities and MeshDrop endpoints before any route is selectable.
**Depends on**: Nothing (first v0.18.0 phase; follows archived Phase 21)
**Requirements**: FTOP-01, FTOP-02, FTOP-03, FTOP-04, FTOP-05, FGATE-01
**Success Criteria** (what must be TRUE):
  1. An operator can start two independent named MeshDrop/FIPS nodes with distinct identities on one reproducible mesh.
  2. From either node, the remote FIPS IPv6 `/fips/status` and `/.well-known/meshdrop-federation` responses verify matching remote FIPS and MeshDrop identities.
  3. A connected FIPS daemon peer without a verified MeshDrop endpoint stays unselectable, while readiness and baseline FIPS counters are captured event-driven for each named node.
  4. A bounded Linux native-host ICE experiment records whether an actual browser owning the FIPS interface gathers and selects its FIPS IPv6 without candidate fabrication; its result cannot block the production gateway path.
**Plans**: TBD
**Research flag**: Required — confirm current FIPS control/status and federation-verifier seams plus the exact two-node Compose namespace and HTTP proof.

### Phase 23: Private Route Authorization and Credentials
**Goal**: Trusted peers can privately negotiate a verified FIPS route and obtain only short-lived, attempt-bound authority for their local gateway.
**Depends on**: Phase 22
**Requirements**: FDISC-01, FDISC-02, FDISC-03, FDISC-04, FDISC-05, FDISC-06, FGRANT-01, FGRANT-02, FGRANT-03, FGRANT-04, FGRANT-05
**Success Criteria** (what must be TRUE):
  1. Public Nostr presence remains minimal, while a trusted addressed encrypted route response carries only the session-bound, expiring FIPS identity, endpoint, and gateway profile needed by that peer.
  2. Two trusted peers negotiate through the normal WebRTC route request/response flow without a public `fips-federation` event, while user and FIPS identities remain distinct outside that short-lived route session.
  3. Before any private room join or RTC construction, the receiving node verifies its active daemon peer, remote FIPS status, and remote MeshDrop profile; malformed, untrusted, stale, replayed, mismatched, or unreachable descriptors are rejected with no route state.
  4. A verified descriptor creates an in-memory one-use grant bound to its owner, peer, session, digest, gateway, and expiry; it cannot be reused after use, timeout, restart, or a changed binding.
  5. A same-origin request with a valid local grant receives opaque, short-lived Coturn REST credentials for its approved gateway only, while secrets and issued credentials stay absent from public config, descriptors, bundles, images, status, receipts, and normal logs.
**Plans**: TBD

### Phase 24: Per-Node FIPS Gateway and Relay Policy
**Goal**: A selectable FIPS route uses only an approved per-node FIPS-bound TURN/TURNS gateway and fails closed for every unsafe or unavailable alternative.
**Depends on**: Phase 23
**Requirements**: FGATE-02, FGATE-03, FGATE-04, FGATE-05, FGATE-06, FPOL-01, FPOL-02, FPOL-03, FPOL-04, FPOL-05
**Success Criteria** (what must be TRUE):
  1. The production Docker topology runs one digest-pinned Coturn gateway per MeshDrop node, with defined browser ingress and a separate relay allocation address bound to that node's FIPS IPv6.
  2. Each gateway remains in its intended node/FIPS namespace, has bounded ingress, relay ports, quotas, and secret mounts, and cannot egress over Docker bridge, host-public, or another node's FIPS identity.
  3. A gateway preflight proves approved listener reachability, credential allocation, relay address, namespace route, FIPS peer reachability, and observable counters; unsafe topology variants are rejected.
  4. A forced FIPS transfer creates a fresh relay-only `RTCPeerConnection` using only its approved local FIPS TURN/TURNS service, excludes default STUN/public TURN/direct and every alternate route, and reports the exact blocking gate on failure.
  5. Runtime capability advertises FIPS WebRTC only when verification, credential issuance, gateway, and preflight all pass; `fips-http-stream` remains explicitly named and non-FIPS routing stays unchanged when FIPS is not forced.
**Plans**: TBD
**Research flag**: Required — resolve Coturn Compose namespace wiring, TLS test CA/DNS, relay-port reachability, and exact browser ingress in the target Docker runtime.

### Phase 25: Bidirectional FIPS WebRTC Proof and Operations
**Goal**: Operators can reproduce, inspect, and trust a bidirectional browser transfer only when bytes demonstrably crossed the approved FIPS WebRTC path.
**Depends on**: Phase 24
**Requirements**: FPROOF-01, FPROOF-02, FPROOF-03, FPROOF-04, FPROOF-05, FPROOF-06, FOPS-01, FOPS-02, FOPS-03, FOPS-04, FOPS-05
**Success Criteria** (what must be TRUE):
  1. Named Docker Compose commands start, stop, and inspect the isolated two-node, two-gateway topology without changing the default single-node deployment; redacted route, verifier, grant, gateway, allocation, and proof status are available to the operator.
  2. Two browsers transfer distinct files from node A to B and from node B to A, with exact sent/received byte counts and matching SHA-256 hashes for both directions.
  3. Each direction records a fresh `relay`/`relay` selected ICE pair that correlates to approved per-node gateway allocations, plus positive attempt-scoped gateway bytes and positive FIPS counter deltas on both nodes in one bounded measurement window.
  4. Proof rejects success for public candidates, unapproved relays, stale pairs, or any fallback; it emits a redacted receipt binding the route session, descriptor/grant digest, gateway identities, selected pair, bytes, hashes, counters, and verdict, while preserving event-driven failure artifacts.
  5. The corrected existing bridge smoke, focused security/protocol checks, full test suite, Docker proof, browser E2E proof, diff checks, and required AI-slop scans all pass; the operator runbook covers prerequisites, credentials, ports, readiness, blocked reasons, proof, and recovery.
**Plans**: TBD
**Research flag**: Required — map browser smoke/stat APIs and FIPS counter telemetry into deterministic per-attempt proof artifacts; repair the known invalid Pollen fixture before trusting the new runtime proof.

## Progress

**Execution Order:** Phase 22 → Phase 23 → Phase 24 → Phase 25

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 22. Two-Node FIPS Endpoint Truth | 0/TBD | Not started | - |
| 23. Private Route Authorization and Credentials | 0/TBD | Not started | - |
| 24. Per-Node FIPS Gateway and Relay Policy | 0/TBD | Not started | - |
| 25. Bidirectional FIPS WebRTC Proof and Operations | 0/TBD | Not started | - |

---
*Roadmap created: 2026-08-13 for milestone v0.18.0.*
