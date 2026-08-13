# Feature Research

**Domain:** Private FIPS-native Nostr discovery and browser WebRTC file transfer
**Researched:** 2026-08-13
**Confidence:** HIGH for milestone-specific behavior from the inspected runtime diagnosis; MEDIUM for standards claims obtained through verified web search.

## Feature Landscape

### Table Stakes (Users and Operators Must Have These)

| Feature | Why Expected | Complexity | Depends on existing behavior | Executable acceptance surface | Confidence |
|---|---|---:|---|---|---|
| Trusted encrypted FIPS route descriptor | A trusted contact must be able to offer a FIPS route without exposing the transport identity to every presence observer. Descriptor carries a short-lived `fipsNpub`, FIPS IPv6/verified endpoint reference, ICE-bridge metadata, expiry, and route/session binding only after the existing signed, addressed, encrypted Nostr route request is authorized. | HIGH | Follow-derived trusted Nostr peers; encrypted route request/response; route-attempt status; existing FIPS status/control client. | Unit: reject unsolicited, untrusted, stale, malformed, or identity-mismatched descriptor. Integration: trusted node A sends a descriptor and node B decrypts it; public presence contains none of `fipsNpub`, FIPS IPv6, TURN credentials, or endpoint URL. | HIGH / MEDIUM privacy pattern |
| Verified two-node MeshDrop FIPS discovery | FIPS daemon peers are not automatically MeshDrop peers. Before a route is selectable, each node must prove the other is a MeshDrop endpoint, reachable via FIPS IPv6, with matching FIPS identity/status and the advertised capability. | HIGH | FIPS daemon/status; FIPS HTTP endpoint/status; federation descriptor validation; no generic daemon-peer promotion. | Docker: two named MeshDrop containers on one FIPS mesh. From each container, fetch peer `/fips/status` and `/.well-known/meshdrop-federation`, verify identity equality, then show a positive FIPS interface/relay byte-counter delta. A generic bootstrap daemon peer must remain unselectable. | HIGH |
| Route-scoped FIPS ICE capability negotiation | The UI and selector need an honest answer: FIPS is `available`, `signaling-only`, or blocked with an exact reason. A relay is usable only with TURN/TURNS config plus a FIPS topology attestation; STUN-only config is not relay support. | MEDIUM | Existing `/config` capability negotiation; optional `iceBridge` route metadata; browser route policy and attempt statuses. | Unit: no bridge/config, STUN-only config, expired credential, or endpoint/identity mismatch each yields a distinct blocked code. UI/e2e: FIPS says “signaling only” when bridge is absent. | HIGH / MEDIUM standards |
| Relay-only no-fallback transfer policy | When FIPS is forced or Clearnet is excluded, transfer setup must use `iceTransportPolicy: "relay"`; host, srflx, prflx, ordinary direct routes, and alternate transports cannot become a hidden success path. Auto mode may select only a proven allowed route. | HIGH | Existing independent network exclusions; route adapter selector; direct WebRTC path; relay-only route policy; route-attempt status. | Unit: excluded Clearnet retains Nostr discovery/signaling but rejects direct candidate routes. Browser: FIPS bridge unavailable/fails; assert transfer fails with `overlay-bridge-unavailable`/bridge-specific reason and no host/srflx selected pair. | HIGH / MEDIUM standards |
| Separate discovery/signaling proof from byte-transport proof | “Peer found,” encrypted SDP exchanged, `connected`, or daemon peer count is not a file-transfer result. Operator diagnostics must show these gates separately, and UI must not promote earlier gates to a completed FIPS transfer. | MEDIUM | Existing encrypted signaling, WebRTC events, transfer hash proof, route-attempt status. | E2E event log contains `discoveryVerified`, `signalingVerified`, `icePairVerified`, `byteTransportVerified`, and `hashVerified` as separate fields. Tests demonstrate that first three without bytes/hash are not success. | HIGH / MEDIUM standards |
| Bidirectional FIPS WebRTC runtime proof | The product claim needs actual browser bytes each way, receiver-side hash equality, selected relay/relay candidate pair, byte movement on that pair, route-bound relay endpoint, and FIPS topology counter increase. | HIGH | Two-node topology; trusted descriptor; FIPS TURN/TURNS bridge; relay policy; transfer hash proof; browser stats collection. | Two-browser Docker/runtime smoke: send deterministic payload A→B and B→A. For both, assert received SHA-256, selected local and remote candidates are `relay`, candidate server URL/endpoint matches the negotiated FIPS bridge, candidate-pair bytes increase during transfer, FIPS interface/relay counters increase, and no allowed-fallback exception occurred. | HIGH / MEDIUM standards |
| Actionable failure states and operator diagnostics | The operator must be able to distinguish missing second node, rejected identity, unavailable bridge, failed TURN auth, wrong candidate pair, and hash mismatch; otherwise “FIPS never works” remains unactionable. | MEDIUM | Existing FIPS status, route-attempt status, configuration capability, transfer proof. | Contract tests for stable blocked reasons. Runbook starts each proof with per-node identity/reachability, bridge config, relay allocation, selected-pair stats, transfer hashes, and counters. Logs redact descriptor secrets and private identities. | HIGH |

### Differentiators (Competitive Advantage)

| Feature | Value Proposition | Complexity | Depends on existing behavior | Executable acceptance surface | Confidence |
|---|---|---:|---|---|---|
| Proof-carrying route receipt | One compact result joins trust authorization, route descriptor digest, selected pair types/endpoint, sender and receiver hashes, byte counts, counter deltas, and failure reason. It makes “over FIPS” independently auditable instead of a badge. | HIGH | Route attempts; transfer hash proof; RTC stats; FIPS diagnostics. | E2E stores a redacted receipt for each direction; negative fixture with direct pair or unchanged counters is labelled unproven, not complete. | HIGH / MEDIUM standards |
| Fail-closed privacy-preserving negotiation | FIPS transport identity and TURN credentials exist only in an encrypted, addressed, short-lived, trusted session exchange; public Nostr presence remains a capability hint at most. This combines usable WOT discovery with overlay privacy. | HIGH | Nostr trust and encrypted route negotiation; independent FIPS/user identities. | Relay capture/public-presence regression proves no secret/identity leakage. Expired/replayed descriptor cannot create RTC state. | HIGH / MEDIUM privacy pattern |
| Topology-aware feasibility UX | Before a transfer starts, MeshDrop tells the user whether native browser FIPS host ICE is proven on this host or a FIPS TURN/TURNS gateway is required. It avoids optimistic controls on a browser that cannot see the container-only `fips0`. | MEDIUM | Runtime capabilities; FIPS status; bridge config; SPA capability gating. | Host-vs-container test: browser without host-visible FIPS interface reports bridge required; a bridge-capable environment reports relay-ready only after config validation. | HIGH |
| Bidirectional, hostile-topology test kit | A reproducible two-node Docker topology that proves both directions catches asymmetric NAT, listener, credential, and counter bugs that a one-way mock cannot see. | HIGH | Docker test harness; FIPS daemon; browser e2e; hashing and diagnostics. | One command provisions named nodes, runbook verifies network assumptions, and e2e emits named artifacts for both directions. Failure retains artifacts, not a generic timeout. | HIGH |

### Anti-Features (Explicitly Reject)

| Feature | Why Requested | Why Problematic | Alternative |
|---|---|---|---|
| Promote every connected FIPS daemon peer into a MeshDrop contact | Daemon `peerCount` looks like discovery. | Bootstrap peers may not run MeshDrop HTTP, may be unreachable on application ports, and have not authenticated the endpoint/identity. The inspected runtime already has two such unusable peers. | Require trusted encrypted descriptor plus FIPS HTTP/status identity and reachability verification before route selection. |
| Put `fipsNpub`, IPv6, endpoint URL, or bridge credentials in public presence | It makes discovery easy to inspect and debug. | It links transport and user identities, leaks private topology/credentials, and allows unsolicited route attempts. | Keep public presence minimal; send route identity/bridge details only in authenticated, encrypted, expiring route negotiation. |
| Relabel ordinary STUN/TURN or a relay candidate as FIPS | A connected RTC session is tempting to call success. | STUN gives server-reflexive candidates, ordinary TURN may traverse Clearnet, and candidate type alone does not prove FIPS topology. | Require route-bound FIPS TURN/TURNS endpoint plus `relay/relay` selected pair, candidate-pair byte delta, and FIPS interface/relay counter delta. |
| Success from signaling, ICE state, peer count, or one hash alone | These are cheap, fast checks. | They prove at most control-plane progress or receiver integrity, not route-constrained byte movement in both directions. | Keep discovery, signaling, ICE, byte, hash, and topology evidence as separate gates; mark only the complete evidence bundle successful. |
| Silent fallback to direct Clearnet or FIPS HTTP stream when FIPS WebRTC is forced | A transfer that completes feels friendlier than an error. | It violates the selected route and trains users/operators to trust false labels. An HTTP stream can remain valid but is a distinct transport. | Fail closed with exact reason. In auto mode choose only allowed routes; label FIPS HTTP stream separately from WebRTC-over-FIPS. |
| Broad port scanning of FIPS address space | It appears to solve missing peer discovery. | It is noisy, unsafe, does not establish trust, and conflicts with the npub-network discovery model. | Use trusted Nostr route descriptors, configured peers, authenticated status responses, and explicit diagnostics. |

## Feature Dependencies

```
Trusted Nostr follow set + encrypted addressed route exchange
    └──requires──> short-lived FIPS identity / ICE descriptor
                           └──requires──> remote FIPS HTTP identity + reachability verification
                                                  └──requires──> selectable verified FIPS route

Browser-reachable FIPS TURN/TURNS bridge + short-lived credentials
    └──requires──> relay-only ICE policy
                           └──requires──> selected relay/relay pair + route-bound endpoint evidence
                                                  └──requires──> bidirectional file bytes + receiver hashes
                                                                 └──requires──> FIPS counter deltas + proof receipt

Public presence ──conflicts──> private FIPS identity / endpoint / credential publication
Forced FIPS or excluded Clearnet ──conflicts──> direct candidate or alternate-route fallback
```

### Dependency Notes

- **Trusted descriptor requires existing WOT authorization:** authenticate the human/session peer before decrypting and validating FIPS transport facts. FIPS npubs do not become permanent aliases for user npubs.
- **Route selection requires endpoint verification:** verify freshness, expected FIPS identity, endpoint reachability, and capability before rooms are joined or an `RTCPeerConnection` is created.
- **Relay-only proof requires a deployable bridge:** a container-only `fips0` is not a browser interface. Native host ICE is feasible only if an experiment proves the browser host sees and routes that interface; otherwise v0.18 uses browser-reachable FIPS-backed TURN/TURNS.
- **Byte proof requires both WebRTC and topology evidence:** WebRTC stats establish selected pair and payload bytes; the FIPS relay/interface counter establishes the claimed underlying topology. Neither replaces receiver hash verification.

## MVP Definition

### Launch With (v0.18.0)

- [ ] Trusted encrypted FIPS route descriptor — short-lived identity and bridge metadata; no public identity leakage.
- [ ] Reproducible two-node MeshDrop FIPS topology — each actual MeshDrop HTTP endpoint verifies the other over FIPS IPv6.
- [ ] Route-scoped FIPS TURN/TURNS capability — short-lived credentials, exact blocked reasons, and FIPS topology binding.
- [ ] Relay-only selector — force FIPS/exclude Clearnet fails closed rather than use direct Clearnet or another transfer adapter.
- [ ] Bidirectional two-browser proof — matching hashes, relay/relay selected pair, RTC byte counters, and FIPS counter deltas for A→B and B→A.
- [ ] Operator evidence/runbook — redacted diagnostics clearly separate discovery/signaling from byte transport and hash/topology proof.

### Add After Validation (v0.18.x)

- [ ] Native browser FIPS host-candidate mode — add only if a host-visible FIPS tunnel experiment proves browser routing and retains the same byte/topology receipt.
- [ ] Auto-route performance ranking — add after the fail-closed forced-FIPS path is stable; ranking must never weaken exclusions or proof requirements.
- [ ] Redacted proof export — add when operators need support bundles; scrub FIPS IPv6, credentials, raw Nostr events, and private identities.

### Future Consideration (v0.19+)

- [ ] Generalize the receipt and relay adapter contract to Pollen/Tor/I2P/Loki — defer until FIPS proves the common contract under runtime conditions.
- [ ] Multi-party overlay routing — defer because group authorization, credential scope, and topology proof multiply the threat model.

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---|---|---|---|
| Encrypted trusted FIPS descriptor and verifier | HIGH | HIGH | P1 |
| Two-node FIPS MeshDrop topology and endpoint verification | HIGH | HIGH | P1 |
| FIPS-backed TURN/TURNS bridge and relay-only policy | HIGH | HIGH | P1 |
| Bidirectional browser proof and diagnostics receipt | HIGH | HIGH | P1 |
| Exact blocked reasons / signaling-only UX | HIGH | MEDIUM | P1 |
| Native host-visible FIPS ICE experiment | MEDIUM | HIGH | P2 |
| Auto-route ranking / proof export | MEDIUM | MEDIUM | P2 |

## Sources

- Internal milestone definition and runtime diagnosis: [PROJECT.md](../PROJECT.md) and [FIPS connection diagnosis](../debug/fips-connection-never-works.md) — HIGH for current MeshDrop behavior and topology gaps.
- Internal route contract: [WebRTC overlay transport requirements](../../docs/webrtc-overlay-transport-requirements.md) — HIGH for stated product requirements.
- [W3C WebRTC](https://www.w3.org/TR/webrtc/) and [WebRTC Stats](https://www.w3.org/TR/webrtc-stats/) — MEDIUM (verified web search): relay policy, candidate types, selected-pair linkage, and payload byte counters.
- [RFC 8445 ICE](https://www.rfc-editor.org/rfc/rfc8445) — MEDIUM (verified web search): TURN creates relayed candidates; STUN does not.
- [NIP-17](https://github.com/nostr-protocol/nips/blob/master/17.md) — MEDIUM (verified web search): encrypted gift-wrap privacy pattern for addressed route metadata.

---
*Feature research for: MeshDrop v0.18.0 FIPS-Native Discovery and WebRTC Transport*
*Researched: 2026-08-13*
