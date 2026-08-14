# Project Research Summary

**Project:** MeshDrop v0.18.0 FIPS-Native Discovery and WebRTC Transport
**Domain:** Private Nostr-authorized overlay discovery with browser WebRTC relay transport
**Researched:** 2026-08-13
**Confidence:** MEDIUM — implementation direction is well supported; the required FIPS-specific two-browser runtime proof does not yet exist.

## Executive Summary

MeshDrop must treat FIPS as a private, verified route adapter: Nostr supplies trusted, addressed, encrypted discovery and normal SDP/ICE signaling; browser WebRTC carries the file bytes. A FIPS daemon peer, encrypted signaling event, connected ICE state, or a `relay/relay` candidate pair alone is not a completed FIPS transfer. The route is complete only when each node has verified the other's MeshDrop endpoint over FIPS IPv6 and a bidirectional browser transfer supplies matching hashes, selected-pair evidence, gateway bytes, and same-window FIPS counter deltas with no fallback.

The v0.18.0 production architecture is **one FIPS-bound Coturn gateway per MeshDrop node**, not native browser host ICE. Each gateway has two separate surfaces: a browser-reachable local TURN/TURNS listener (defined ingress) and a relay allocation address explicitly bound to that node's verified `fips0` IPv6 (defined FIPS egress). The browser-to-gateway leg is only local/bootstrap ingress and must be documented and separately tested; the FIPS claim rests on gateway-to-gateway relay traffic and correlated counters. `relay/relay` proves TURN was selected, not that the relay egress used FIPS, so it is necessary but insufficient.

Native FIPS host ICE remains a time-boxed Linux-only experiment: it is eligible only when the actual browser process owns and routes the FIPS interface, gathers the expected FIPS IPv6 as an ordinary host candidate, and two browsers prove a selected host pair plus FIPS byte movement. It is not viable for the current container-only `fips0`, Docker Desktop VM namespace, or an IPv6 copied into Nostr metadata. Announcing FIPS IPv6 is discovery/identity metadata; it must never inject, rewrite, or fabricate a browser ICE candidate.

## Key Findings

### Recommended Stack

Use the existing Express, browser WebRTC, Nostr signaling, Playwright, and Node runtime. Add a digest-pinned `coturn/coturn:4.17.2-r0` gateway per node and no new npm package: Node `crypto.createHmac('sha1', secret)` mints Coturn REST credentials. Extend the existing ICE configuration only with non-secret gateway/profile metadata; production FIPS credentials must not pass through `/config`, browser bundles, route descriptors, image layers, or normal logs.

**Core technologies:**

- **Coturn 4.17.2**: local TURN/TURNS listener plus fixed FIPS `relay-ip` — separates browser ingress from FIPS relay allocation, with TLS, REST auth, quotas, and a bounded port range.
- **Browser WebRTC 1.0 and stats**: route-scoped `iceTransportPolicy: "relay"` and selected-pair/byte evidence — preserves standard ICE gathering and existing encrypted Nostr candidate signaling.
- **Node `crypto`**: short-lived REST credentials — server-only HMAC credentials avoid a durable browser-visible relay secret.
- **Linux Docker/Compose, existing Playwright 1.61.1, FIPS control/status and `iproute2`**: reproducible topology and executable proof — required to observe namespaces, selected pairs, and interface/forwarded-byte deltas.

### Expected Features

**Must have (v0.18.0):**

- Trusted encrypted, expiry-bound FIPS descriptor and local verifier; no public FIPS identity, IPv6, endpoint, or credential leakage.
- Reciprocal two-node FIPS endpoint verification: daemon peer, FIPS IPv6 HTTP/status, MeshDrop identity/profile, and gateway capability must agree before selection.
- Route-scoped FIPS capability states and exact refusal codes, including `signaling-only` / `overlay-bridge-unavailable` when a usable bridge cannot be proven.
- Per-node gateway, grant-bound temporary credentials, relay-only RTC policy, and no direct/STUN/HTTP-stream/alternate-route fallback when FIPS is forced or Clearnet excluded.
- Bidirectional two-browser file proof, redacted receipt, and operator runbook.

**Should have after the forced route is proven:** native host-interface ICE as an explicitly separate direct optimization; auto-route ranking; redacted support-proof export. Generalizing this relay/receipt contract to Pollen, Tor, I2P, and Loki is v0.19+ work.

### Architecture Approach

The normal encrypted Nostr route response carries only minimal FIPS discovery and authorization facts: distinct FIPS npub/normalized IPv6, endpoint/gateway profile, route session binding, expiry, and opaque reference. The receiving browser submits it to its own same-origin backend. That backend reuses extracted FIPS endpoint verification, confirms active peer/status/profile, and creates an in-memory, owner/peer/session/descriptor-digest/gateway-bound one-use grant. Only then may the browser request its own node's local gateway credential and create an `RTCPeerConnection`. The descriptor IPv6 is verified remotely and used to bind gateway relay egress; it is not an ICE candidate.

**Major components:**

1. **FIPS route verifier and route-session grant** — validates private descriptor facts before room join or RTC construction; restart expires authority and fails closed.
2. **Local credential issuer** — mints `expiry:opaque-route-id` plus Base64 HMAC-SHA1 credential for the attached gateway only, with shorter credential TTL than descriptor TTL.
3. **Per-node Coturn gateway** — shares the node FIPS namespace (for example `network_mode: service:node-a`), exposes an explicitly defined browser ingress, and uses the verified FIPS IPv6 as `relay-ip` for relay egress.
4. **Browser route manager** — replaces default ICE config for forced FIPS, uses relay-only policy, retains existing Nostr SDP/ICE exchange, and reports selected-pair/file evidence.
5. **Route-proof collector** — joins descriptor/grant digest, gateway allocation correlation, browser stats, hashes, and FIPS counter samples into a redacted verified-or-rejected receipt.

### Critical Pitfalls

1. **Daemon peer mistaken for a MeshDrop node** — require reciprocal FIPS IPv6 status and well-known endpoint checks with identity/profile equality; daemon-only peers remain unselectable.
2. **Private identity or authority leakage** — keep transport identities, endpoint details, grants, and credentials in addressed encrypted sessions; bind grants to owner, peer, session, digest, gateway, and TTL, then redact receipts/logs.
3. **Static or stale TURN credentials** — mount the shared secret only to issuer/gateway as a read-only secret; use short-lived, local, single-use route credentials and test expiry/cross-node/replay rejection.
4. **Public TURN or fallback relabeled as FIPS** — remove default STUN/TURN config on forced FIPS, require route-approved endpoint plus `relay/relay`, and fail closed rather than silently use direct WebRTC, WebSocket, or FIPS HTTP stream.
5. **Ingress confused with egress or false counter proof** — inspect the actual TURN namespace and explicit `relay-ip`; correlate fresh attempt IDs, allocation bytes, selected-pair bytes, hashes, and per-node FIPS deltas in one bounded window.

## Implications for Roadmap

### Phase 1: Deterministic two-node FIPS endpoint contract

**Rationale:** Every later trust or transport decision depends on proving that each FIPS daemon peer is an actual MeshDrop endpoint, not a bootstrap contact.
**Delivers:** Two named MeshDrop/FIPS nodes; reciprocal FIPS IPv6 `/fips/status` and well-known verification; identity/profile equality; daemon-only negative fixture; baseline counter collection.
**Addresses:** verified two-node discovery and truthful availability.
**Avoids:** peer-count-as-discovery and Clearnet endpoint substitution.

### Phase 2: Private route authorization and credential boundary

**Rationale:** A browser must have a verified, local, bounded authority before it joins rooms, constructs RTC state, or receives gateway credentials.
**Delivers:** shared FIPS verifier extraction; encrypted descriptor schema and async acceptance gate; in-memory one-use grants; same-origin credential endpoint; secret redaction; stable blocked codes and mutation/replay tests.
**Addresses:** trusted descriptor, capability negotiation, privacy-preserving negotiation, actionable diagnostics.
**Avoids:** user/FIPS identity collapse, public presence leakage, static credentials, and stale/replayed authority.

### Phase 3: Per-node FIPS gateway and relay-only policy

**Rationale:** This resolves the native-ICE-versus-gateway decision for the current topology: browser reachability and FIPS egress are different legs and must be deployed as such.
**Delivers:** digest-pinned two-Coturn topology; shared node/FIPS namespaces; exact local browser ingress definition; trusted TLS hostname/CA; explicit FIPS `relay-ip`; bounded relay ports/quotas; local REST credentials; preflight plus negative configuration matrix; fresh relay-only RTC configuration.
**Addresses:** FIPS-backed TURN/TURNS and fail-closed route selection.
**Avoids:** default Docker bridge egress, `--relay-device` as proof, incorrect DNS/SAN/IPv4 fallback, and preserved public STUN/TURN entries.

### Phase 4: Bidirectional proof receipt, smoke, and runbook

**Rationale:** Browser state alone cannot prove the data path; acceptance must bind bytes to the route and make failures actionable.
**Delivers:** Linux Docker two-browser smoke for A→B and B→A; redacted per-attempt receipt; selected pair and gateway checks; hash/counter correlation; event-driven readiness; failure artifacts; operator runbook and capability/status UX.
**Addresses:** bidirectional runtime proof, proof-carrying receipt, hostile-topology test kit, and operator diagnostics.
**Avoids:** global-counter attribution, stale candidate pairs, sleep/retry flakiness, and hidden fallback.

### Phase Ordering Rationale

- Endpoint truth precedes private authorization; private authorization precedes credential issuance; credential issuance and topology preflight precede browser ICE; browser evidence and FIPS counters close the route claim.
- The production dependency is the per-node gateway. The native-host probe may run early as a bounded evidence task, but a success is P2 direct-mode evidence only: it cannot satisfy v0.18.0's relay/relay acceptance or delay Phases 3–4.
- FIPS discovery/signaling and FIPS HTTP stream may remain separately named capabilities when the bridge is unavailable. They cannot be counted as FIPS WebRTC success.

### Research Flags

Phases likely needing deeper research during planning:

- **Phase 1:** inspect current FIPS control/status and federation verifier seams; exact two-node Compose namespace and HTTP proof need repository/runtime confirmation.
- **Phase 3:** research-phase required for Coturn Compose/network namespace, TLS test CA/DNS, relay-port reachability, and the exact browser ingress surface; these are deployment-specific, not established runtime evidence.
- **Phase 4:** research-phase required to map current browser smoke/stat APIs and counter telemetry to deterministic per-attempt artifacts; the aggregate suite includes a known invalid Pollen fixture and cannot yet prove this path.

Phases with standard patterns:

- **Phase 2:** no external standards research required beyond the cited primary sources; focus implementation research on existing MeshDrop authorization and route-signaling code.
- **Native host ICE probe:** standards behavior is clear; execute it only as a Linux/browser-namespace experiment and record result, rather than designing a production branch around an assumption.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | Primary specifications and upstream Coturn/Docker documentation support the design; gateway behavior in the target namespace is unproven. |
| Features | HIGH | Milestone requirements and inspected MeshDrop diagnosis give high confidence in needed behavior; standards portions remain MEDIUM. |
| Architecture | MEDIUM | Boundaries align with existing MeshDrop patterns and standards, but routes, credentials, and two-browser topology are not yet implemented/proven. |
| Pitfalls | HIGH / MEDIUM | HIGH for observed MeshDrop failure modes; MEDIUM for browser, Coturn, Docker, and standards behavior in target runtime. |

**Overall confidence:** MEDIUM.

### Gaps to Address

- **Runtime feasibility is unproven:** no current two-browser FIPS-backed relay transfer proves selected pairs, exact gateway endpoints, hashes, allocation bytes, and FIPS counter movement. Until it passes on Linux Docker, label capability `signaling-only`, `unsupported`, or a precise blocked reason—not available.
- **Browser ingress policy needs an explicit deployment contract:** proof harness ingress should be loopback or named same-node private network. Any LAN/public listener must prove its access leg separately and cannot alone support an end-to-end no-Clearnet claim.
- **Native host ICE result is unknown:** only a browser process sharing a real Linux FIPS interface can test it; macOS/Docker Desktop and container-only interfaces are not evidence.
- **Credential TTL detail differs in research examples (60–120 seconds versus a longer descriptor-bound window):** choose a documented short TTL strictly less than descriptor TTL and test expiration; do not treat an example duration as a settled security requirement.
- **Secrets, certificate provisioning, and counter correlation must be exercised in the actual Compose namespace:** source review and an allocation preflight do not substitute for the acceptance smoke.

## Sources

### Primary sources

- [RFC 8445 — ICE candidate gathering](https://www.rfc-editor.org/rfc/rfc8445.html#section-5.1.1) — host versus relayed candidate boundary.
- [RFC 8656 — TURN](https://www.rfc-editor.org/rfc/rfc8656.html) — relay allocation and rendezvous separation.
- [RFC 8489 — STUN](https://www.rfc-editor.org/rfc/rfc8489.html#section-2) — application-issued temporary credentials.
- [W3C WebRTC](https://www.w3.org/TR/webrtc/) and [WebRTC Stats](https://www.w3.org/TR/webrtc-stats/) — relay policy, configured servers, selected-pair and byte observations.
- [Coturn turnserver reference](https://github.com/coturn/coturn/blob/master/README.turnserver) and [Coturn releases](https://github.com/coturn/coturn/releases) — listener/relay address separation, REST auth, TLS, and image version.
- [Docker bridge networking](https://docs.docker.com/engine/network/drivers/bridge/) and [Docker IPv6 networking](https://docs.docker.com/engine/daemon/ipv6/) — namespace and Linux-host networking constraints.

### Project evidence

- [PROJECT.md](../PROJECT.md) — milestone goal, constraints, and existing route contract.
- [STACK.md](STACK.md), [FEATURES.md](FEATURES.md), [ARCHITECTURE.md](ARCHITECTURE.md), and [PITFALLS.md](PITFALLS.md) — synthesized research inputs and confidence seams.

---
*Research completed: 2026-08-13*
*Ready for roadmap: yes — with runtime proof explicitly pending.*
