# Requirements: MeshDrop v0.18.0 FIPS-Native Discovery and WebRTC Transport

**Defined:** 2026-08-13
**Core Value:** Files must transfer between trusted peers over the route MeshDrop claims it selected, with encrypted bytes, receiver verification, and no silent fallback.

## v0.18.0 Requirements

Requirements for this milestone. Each requirement maps to exactly one roadmap phase.

### Two-Node FIPS Topology

- [ ] **FTOP-01**: Operator can start two independent MeshDrop nodes with distinct MeshDrop and FIPS identities on one reproducible FIPS mesh.
- [ ] **FTOP-02**: Each node can reach the other node's `/fips/status` over the remote FIPS IPv6 address and verify the returned FIPS npub and IPv6 identity.
- [ ] **FTOP-03**: Each node can reach the other node's `/.well-known/meshdrop-federation` endpoint over FIPS and verify that its MeshDrop profile agrees with `/fips/status`.
- [ ] **FTOP-04**: MeshDrop keeps a connected FIPS daemon peer unselectable when it does not expose a verified MeshDrop endpoint.
- [ ] **FTOP-05**: Topology readiness and baseline FIPS counters are captured deterministically for each named node without fixed sleeps.

### Private FIPS Route Discovery

- [ ] **FDISC-01**: Public Nostr presence advertises only the existing minimal MeshDrop WebRTC capability and does not expose FIPS npub, IPv6, endpoints, grants, or credentials.
- [ ] **FDISC-02**: A trusted peer can receive FIPS npub, normalized FIPS IPv6, MeshDrop endpoint, gateway profile, route-session binding, and expiry through the normal signed, addressed, encrypted Nostr route response.
- [ ] **FDISC-03**: Two trusted peers can negotiate a FIPS route through normal WebRTC route request/response handling without publishing or consuming a separate public `fips-federation` discovery event.
- [ ] **FDISC-04**: User Nostr identity and FIPS transport identity remain distinct and are cryptographically associated only for the addressed, short-lived route session.
- [ ] **FDISC-05**: The receiving node verifies the advertised FIPS identity against its active daemon peer state, the remote FIPS status response, and the remote MeshDrop profile before authorizing the route.
- [ ] **FDISC-06**: MeshDrop rejects missing, malformed, unsolicited, untrusted, expired, replayed, identity-mismatched, endpoint-mismatched, or unreachable FIPS route descriptors before joining a private route or creating RTC state.

### Route Grants and Credentials

- [ ] **FGRANT-01**: Successful FIPS descriptor verification creates an in-memory one-use grant bound to owner, peer, route session, descriptor digest, gateway, and expiry.
- [ ] **FGRANT-02**: Route grants expire on use, timeout, or server restart and cannot authorize another peer, session, descriptor, node, or gateway.
- [ ] **FGRANT-03**: A same-origin credential endpoint issues credentials only for a valid local route grant and rejects missing, expired, replayed, cross-peer, and cross-node requests.
- [ ] **FGRANT-04**: MeshDrop mints short-lived coturn REST credentials whose TTL is shorter than the route descriptor TTL and whose username is opaque and attempt-bound.
- [ ] **FGRANT-05**: Shared TURN secrets and issued credentials never appear in public runtime config, Nostr descriptors, browser bundles, image layers, status responses, proof receipts, or normal logs.

### FIPS ICE Gateway

- [ ] **FGATE-01**: A bounded native-host ICE experiment records whether an actual browser sharing a Linux FIPS interface gathers and selects the FIPS IPv6 without fabricated or rewritten candidates.
- [ ] **FGATE-02**: The production Docker topology runs one digest-pinned coturn gateway per MeshDrop node with a defined browser-reachable listener and a separate relay allocation address bound to that node's FIPS IPv6.
- [ ] **FGATE-03**: Each gateway shares the intended node/FIPS network namespace and cannot relay through the default Docker bridge, host public interface, or another node's FIPS identity.
- [ ] **FGATE-04**: Gateway configuration defines trusted browser ingress, TLS or explicitly bounded test ingress, limited relay ports, quotas, and secret mounts without publishing relay authority broadly.
- [ ] **FGATE-05**: A gateway preflight proves listener reachability, credential allocation, selected relay address, namespace routing, FIPS peer reachability, and counter observability, and rejects negative configuration variants.
- [ ] **FGATE-06**: Runtime capabilities advertise FIPS WebRTC support only when the local route verifier, credential issuer, gateway, and topology preflight are all available.

### Fail-Closed Route Policy

- [ ] **FPOL-01**: Selecting a forced FIPS route creates a fresh `RTCPeerConnection` configuration containing only the approved local FIPS TURN/TURNS service with `iceTransportPolicy: "relay"`.
- [ ] **FPOL-02**: Forced FIPS routing excludes default STUN, public TURN, host, server-reflexive, peer-reflexive, direct Clearnet, WebSocket, Pollen, and alternate-route fallback.
- [ ] **FPOL-03**: Discovery, identity, authorization, credential, gateway, allocation, ICE, and proof failures surface stable exact blocked reasons without optimistic availability.
- [ ] **FPOL-04**: The encrypted `fips-http-stream` path remains a separately named explicit route and is never an invisible fallback for failed FIPS WebRTC.
- [ ] **FPOL-05**: Existing non-FIPS routes retain their current behavior when the user has not forced FIPS or excluded their transport.

### Bidirectional Runtime Proof

- [ ] **FPROOF-01**: An automated two-browser runtime smoke transfers a unique file from node A to node B and from node B to node A with exact sent/received byte counts and matching SHA-256 hashes.
- [ ] **FPROOF-02**: Each transfer records a fresh selected ICE candidate pair with local and remote candidate types `relay` and correlates both candidates to the approved per-node gateway allocations.
- [ ] **FPROOF-03**: Each transfer records positive attempt-scoped gateway allocation bytes and positive FIPS interface or daemon forwarding counter deltas on both nodes in the same bounded measurement window.
- [ ] **FPROOF-04**: Each transfer proves fallback is false and rejects success when a public candidate, unapproved relay, stale selected pair, or non-FIPS path carried the bytes.
- [ ] **FPROOF-05**: Each transfer emits a redacted proof receipt binding route session, descriptor/grant digest, gateway identities, selected pair, bytes, hashes, counters, and final verdict without private credentials.
- [ ] **FPROOF-06**: Runtime readiness and completion are event-driven and preserve logs, browser stats, counter snapshots, and topology details on failure without timeout sleeps standing in for readiness.

### Validation and Operations

- [ ] **FOPS-01**: Operator can start, stop, and inspect the exact two-node, two-gateway FIPS topology through named Docker Compose configuration without modifying the default single-node deployment.
- [ ] **FOPS-02**: Operator can inspect redacted route, verifier, grant, gateway, allocation, and proof status without exposing FIPS private route identity or credential material.
- [ ] **FOPS-03**: Operator runbook explains topology prerequisites, certificates, credentials, ports, readiness checks, normal logs, exact blocked reasons, runtime proof, and recovery steps.
- [ ] **FOPS-04**: The invalid non-hex Pollen identity in `scripts/instance-ice-bridge-smoke.mjs` is corrected and the existing bridge smoke passes before the new FIPS proof is trusted.
- [ ] **FOPS-05**: Focused descriptor, identity, expiry, replay, credential, gateway, policy, and proof tests pass together with `npm test`, Docker proof, browser E2E proof, diff checks, and required AI-slop scans.

## Future Requirements

Deferred beyond v0.18.0. These do not map to the current roadmap.

### FIPS Transport Optimization

- **FOPT-01**: A supported native-host FIPS ICE mode may replace TURN for runtimes where the actual browser owns and routes a FIPS interface and runtime proof validates a selected FIPS host pair.
- **FOPT-02**: Automatic route ranking may prefer proven native FIPS ICE over the FIPS TURN gateway without weakening forced-route or fail-closed policy.
- **FOPT-03**: Operator may export a redacted support bundle for a failed FIPS route attempt.
- **FOPT-04**: The verified gateway, grant, and proof contract may be generalized to Pollen, Tor, I2P, and Loki after FIPS runtime proof is complete.

## Out of Scope

| Feature | Reason |
|---------|--------|
| Promote arbitrary FIPS daemon peers into MeshDrop peers | Daemon connectivity does not authenticate or prove a MeshDrop endpoint. |
| Publish FIPS identity in unauthenticated public presence | FIPS identity and endpoints are private route metadata for trusted addressed peers. |
| Inject advertised FIPS IPv6 as a manual browser ICE candidate | ICE candidates must be gathered from actual interfaces or TURN allocations. |
| Relabel ordinary public STUN or TURN traffic as FIPS | Relay selection alone does not prove FIPS relay egress. |
| Silent fallback to Clearnet, HTTP stream, Pollen, WebSocket, or another route | Forced private routing must fail closed and report the blocking gate. |
| Success based only on signaling, connection state, daemon peer count, or global counters | Completion requires attempt-scoped browser bytes, hashes, selected-pair evidence, gateway bytes, and FIPS deltas. |
| Generalize this implementation to every overlay | FIPS must establish the reusable proof contract before other overlays adopt it. |

## Traceability

Roadmap creation maps every v0.18.0 requirement to exactly one phase.

| Requirement | Phase | Status |
|-------------|-------|--------|
| FTOP-01 | Phase 22 | Pending |
| FTOP-02 | Phase 22 | Pending |
| FTOP-03 | Phase 22 | Pending |
| FTOP-04 | Phase 22 | Pending |
| FTOP-05 | Phase 22 | Pending |
| FGATE-01 | Phase 22 | Pending |
| FDISC-01 | Phase 23 | Pending |
| FDISC-02 | Phase 23 | Pending |
| FDISC-03 | Phase 23 | Pending |
| FDISC-04 | Phase 23 | Pending |
| FDISC-05 | Phase 23 | Pending |
| FDISC-06 | Phase 23 | Pending |
| FGRANT-01 | Phase 23 | Pending |
| FGRANT-02 | Phase 23 | Pending |
| FGRANT-03 | Phase 23 | Pending |
| FGRANT-04 | Phase 23 | Pending |
| FGRANT-05 | Phase 23 | Pending |
| FGATE-02 | Phase 24 | Pending |
| FGATE-03 | Phase 24 | Pending |
| FGATE-04 | Phase 24 | Pending |
| FGATE-05 | Phase 24 | Pending |
| FGATE-06 | Phase 24 | Pending |
| FPOL-01 | Phase 24 | Pending |
| FPOL-02 | Phase 24 | Pending |
| FPOL-03 | Phase 24 | Pending |
| FPOL-04 | Phase 24 | Pending |
| FPOL-05 | Phase 24 | Pending |
| FPROOF-01 | Phase 25 | Pending |
| FPROOF-02 | Phase 25 | Pending |
| FPROOF-03 | Phase 25 | Pending |
| FPROOF-04 | Phase 25 | Pending |
| FPROOF-05 | Phase 25 | Pending |
| FPROOF-06 | Phase 25 | Pending |
| FOPS-01 | Phase 25 | Pending |
| FOPS-02 | Phase 25 | Pending |
| FOPS-03 | Phase 25 | Pending |
| FOPS-04 | Phase 25 | Pending |
| FOPS-05 | Phase 25 | Pending |

**Coverage:**
- v0.18.0 requirements: 38 total
- Mapped to phases: 38
- Unmapped: 0

---
*Requirements defined: 2026-08-13*
*Last updated: 2026-08-13 after milestone research*
