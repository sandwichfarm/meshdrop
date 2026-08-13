# Pitfalls Research

**Domain:** Private FIPS-native discovery and browser WebRTC relay transport
**Researched:** 2026-08-13
**Confidence:** HIGH for MeshDrop-specific failure modes observed in the diagnosis; MEDIUM for ICE, TURN, browser-stats, Coturn, and Docker standards claims.

## Critical Pitfalls

### Pitfall 1: Treating a FIPS daemon peer as a verified MeshDrop node

**What goes wrong:** A daemon's connected-peer count, a bootstrap peer, or an open FIPS TCP/UDP port is presented as discovery success. Route selection then targets an endpoint that has no MeshDrop HTTP service, has a different FIPS identity, or is unreachable over the advertised IPv6 address. The current diagnosis observed exactly this: one active peer refused port 3000 and another timed out.

**Why it happens:** Overlay reachability and application endpoint identity are different layers. The existing `discoverPeerAddress` correctly sees daemon peers but does not make them MeshDrop federation endpoints.

**How to avoid:** Require an encrypted, trusted, session-bound descriptor; match its FIPS npub and normalized IPv6 against a locally active daemon peer; fetch the remote FIPS status and MeshDrop federation endpoint over that IPv6; require identity, endpoint profile, and gateway capability equality. A generic daemon peer stays unselectable.

**Warning signs:** `peerCount > 0` with `remoteServers = 0`; `ECONNREFUSED`/timeout on `http://[fips-ipv6]:3000/fips/status`; status identity differs from descriptor; operator calls the two nodes "connected" without a bidirectional HTTP/status readback.

**Executable check:** In the two-node topology, run the status and well-known request from *each node namespace*, assert the returned FIPS npub/IPv6/profile equal the descriptor, and capture a positive `fips0` counter delta during the request. Include a daemon-only bootstrap peer negative fixture.

**Recovery:** **HIGH.** Revoke the route grant, remove the candidate from selectable routes, fix node provisioning or descriptor generation, and repeat both directions; never recover by promoting the daemon peer or substituting its Clearnet address.

**Phase to address:** Phase 1 — two-node FIPS topology and endpoint-verification contract.

---

### Pitfall 2: Collapsing user, FIPS, and session identities or leaking them in presence

**What goes wrong:** A public Nostr presence event, endpoint URL, room, log, or UI receipt links a user's npub to a FIPS npub/IPv6, or a descriptor received for one peer/session is reused for another. That exposes private topology and turns a transport identity into a durable person alias.

**Why it happens:** The same human-visible peer is involved in both the Nostr and FIPS layers, so it is tempting to persist a simple mapping or make debugging data public.

**How to avoid:** Send FIPS identity, endpoint profile, and opaque route reference only in an addressed, encrypted, expiry-bound response. Bind local/remote user pubkey, request nonce/session ID, descriptor digest, FIPS identity, and gateway profile in the local one-use grant. Public presence may advertise a non-secret capability hint only; it must not contain FIPS IPv6, endpoint URL, credential, raw counters, or linkage.

**Warning signs:** FIPS address/npub appears in relay-visible events, analytics, `/config`, screenshots, browser storage, or normal logs; the same descriptor succeeds after a session/recipient change; a route can be joined before its local verifier returns a grant.

**Executable check:** Serialize public presence, encrypted route response, config, browser local/session storage, and redacted logs from an end-to-end run. Assert secrets/topology are absent from the first, while a changed recipient, nonce, session, expiry, or descriptor digest makes verification fail before room join or `RTCPeerConnection` construction.

**Recovery:** **HIGH.** Treat exposed transport identity or a reusable grant as a privacy incident: disable the route profile, expire/revoke all grants and TURN credentials, rotate any exposed gateway secret, remove retained telemetry, and re-establish fresh route descriptors. Do not merely hide the UI field.

**Phase to address:** Phase 2 — private route descriptor, verifier, and route-session grant.

---

### Pitfall 3: Browser-visible static TURN credentials and stale route authority

**What goes wrong:** `FIPS_RELAY_ICE_*` or a common username/password reaches `/config`, an encrypted descriptor, an image layer, or logs. It continues allocating after the descriptor/session expires, permits relay abuse, and makes telemetry unactionable. A valid but stale credential may make a demo work while violating the route's trust decision.

**Why it happens:** Static credentials are easy for a hermetic smoke and the WebRTC API needs credentials in browser memory. Encryption of signaling is incorrectly treated as sufficient protection for a bearer secret.

**How to avoid:** Keep the TURN shared secret in a read-only Docker secret available only to each node issuer and its local gateway. After local FIPS verification, mint a timestamped `expiry:opaque-route-id` REST username and HMAC credential; credential TTL must be shorter than descriptor TTL and the issuer must bind it to grant owner, peer, session, descriptor digest, gateway ID, and origin. Keep revocation/used-grant state in memory so restart fails closed.

**Warning signs:** A credential is present in `/config`, Nostr payload fixtures, browser bundle, image history, or unredacted logs; a credential from node A works at node B; allocation succeeds after descriptor expiry; repeated retries show one username or route token.

**Executable check:** Unit-test mint/validate boundaries: wrong owner, peer, session, digest, gateway, origin, expiry, or second use are denied. Container test reads rendered config and image inputs to prove secret absence. Gateway preflight proves a current credential allocates and expired/altered credentials return an auth failure.

**Recovery:** **HIGH.** Disable issuance, rotate the shared secret in both paired issuer/gateway services, invalidate grants/allocations, redeploy secrets without browser/config exposure, and preserve only redacted allocation-token hashes for incident correlation.

**Phase to address:** Phase 2 — local credential issuer and secret boundary; Phase 3 — gateway auth preflight.

---

### Pitfall 4: Calling any relay candidate a FIPS WebRTC path

**What goes wrong:** A public TURN server, public STUN fallback, or a direct candidate produces a connected data channel and is labelled FIPS because signaling or discovery used FIPS/Nostr. `relay/relay` only proves TURN-style relaying; it does not prove gateway-to-gateway egress used `fips0`.

**Why it happens:** ICE state and candidate type are immediately visible, while the underlying relay route is not. TURN's rendezvous is outside TURN itself, and a normal public relay satisfies the same browser API.

**How to avoid:** For forced FIPS/Clearnet exclusion, construct a fresh route-scoped RTC config with only the verified local gateway, short-lived credential, and `iceTransportPolicy: "relay"`; retain no default STUN/TURN list. Fail with an exact blocked reason if the bridge is unavailable. At completion require both ends' selected candidate pair to be succeeded and relay/relay, their local relay server URL/profile to match the accepted gateway, per-pair payload-byte deltas, and matching gateway/FIPS counter evidence.

**Warning signs:** Route passes with the FIPS bridge unset; stats URL points at public TURN; `srflx`, `host`, or `prflx` appears in a selected pair; public STUN remains in `iceServers`; direct WebRTC succeeds when FIPS gateway is intentionally disabled.

**Executable check:** Browser negative matrix: absent bridge, public-STUN-only config, public TURN URL, direct candidate, wrong gateway profile, and failed relay allocation must all end in `overlay-bridge-unavailable` or a specific bridge failure with `fallbackUsed === false`. Positive test samples the selected transport's `selectedCandidatePairId`, local/remote candidate types, local relay URL, and candidate-pair bytes on both browsers.

**Recovery:** **HIGH.** Mark all affected receipts `unproven-fips-webrtc`, remove the route claim/badge, disable forced-FIPS selection until the scoped gateway passes, and investigate relay egress rather than accepting the completed transfer as evidence.

**Phase to address:** Phase 3 — per-node FIPS TURN/TURNS gateway and fail-closed ICE policy.

---

### Pitfall 5: Confusing browser-to-gateway ingress with FIPS relay egress

**What goes wrong:** The browser reaches a local/public TURN listener, so an allocation works; the gateway then reaches the other relay over Docker bridge, host NAT, or Clearnet rather than FIPS. The route appears private from browser stats but its required network leg is wrong.

**Why it happens:** TURN has two independent legs. Listener reachability and `turns:` certificate validity say nothing about the relay socket's source interface, address family, routing table, or remote relay address.

**How to avoid:** Document the browser-to-attached-gateway leg as a separate local ingress surface. Put each gateway in the same network namespace as its MeshDrop/FIPS node (`network_mode: service:node-a` or equivalently proven attachment), configure explicit verified FIPS `relay-ip`, constrained relay port range, and route-specific peer network. Do not depend on Coturn's default relay address selection or `--relay-device` as the proof.

**Warning signs:** `ip addr`/`ip route get` differs between node and gateway; gateway is on Docker's default bridge; allocation relay address is a bridge/public address; `fips0` is absent where `turnserver` runs; FIPS counters remain flat while gateway bytes rise.

**Executable check:** From the actual TURN process namespace, assert `fips0` owns the configured relay IPv6 and `ip -6 route get <remote-relay-ip>` chooses it. Capture `ss -lnp`, Coturn listener/relay configuration, allocation relay addresses, and namespace identifiers. During each direction, require correlated gateway allocation bytes and FIPS RX/TX (or per-peer forwarded) delta.

**Recovery:** **HIGH.** Stop route availability, move/reconfigure the gateway to the node namespace, bind relay IP explicitly, rebuild the two-node Compose topology, and rerun the browser proof. Publishing more host ports or using Docker host mode on Desktop is not a repair.

**Phase to address:** Phase 3 — gateway deployment, namespace preflight, and IPv6 routing proof.

---

### Pitfall 6: IPv6 and certificate mismatch hidden by an IPv4 or TLS fallback

**What goes wrong:** The node verifies FIPS IPv6 but the browser negotiates `turn:` over another family, DNS selects a Clearnet/IPv4 endpoint, or `turns:` fails certificate validation and the test silently switches configuration. A green daemon status and published port hide an unusable browser route.

**Why it happens:** Docker Desktop, host browsers, and container FIPS interfaces do not share a single network namespace. TLS listener hostnames, SANs, DNS, IPv6 brackets, and routing are commonly tested in isolation rather than in the browser process.

**How to avoid:** Define one explicit browser-facing hostname and protocol for each gateway; require SAN/certificate chain validation in the test browsers; separately verify the node's bracketed FIPS IPv6 endpoint and gateway's FIPS relay IPv6. Native host ICE is an isolated Linux-only experiment: it may run only when the browser process itself owns/routs `fips0`, and it cannot satisfy the required relay/relay acceptance.

**Warning signs:** Browser network log contains a different TURN URL/family than route metadata; certificate errors are ignored; test CA is not installed in both contexts; macOS host lacks `fips0`; raw `[fips-ipv6]` appears in candidates; IPv4 succeeds after IPv6 fails.

**Executable check:** Run a preflight from each browser context that validates the exact `turns:` URL and certificate, then assert the selected local relay `url` equals that URL. Run `ip -6 addr/route` within each node/gateway namespace and assert browser native-host experiment is blocked unless its own namespace exposes the FIPS interface. Deliberately break SAN, IPv6 route, and DNS mapping; each must fail closed without fallback.

**Recovery:** **MEDIUM.** Correct the gateway hostname/SAN/DNS or the FIPS interface route, rebuild test certificates, and rerun preflight. If host visibility cannot be made true, retain only the gateway architecture; do not advertise native FIPS host ICE.

**Phase to address:** Phase 3 — listener/certificate/IPv6 preflight; Phase 4 — browser environment matrix.

---

### Pitfall 7: Producing false counter proof

**What goes wrong:** Global daemon/interface counters increase because of discovery traffic, allocation keepalives, a concurrent transfer, or a previous attempt; a test then attributes the delta to the selected file transfer. Conversely, a valid transfer is reported unproven because counters were sampled from the host rather than the gateway/node namespace.

**Why it happens:** RTC candidate-pair byte counters and FIPS counters are asynchronous, cumulative, and measured by different principals. ICE restarts can replace a candidate pair, so an earlier selected pair no longer represents the payload.

**How to avoid:** Create a transfer attempt ID and opaque route-token hash before allocation. After relay allocation and immediately before file bytes, capture per-node gateway allocation counters and `fips0`/per-peer counters; capture them again after receiver hash verification. Link browser selected-pair IDs, route token hash, expected gateway profile, and timestamp window. Keep raw identifiers out of routine logs; make receipts reject missing or ambiguous correlation.

**Warning signs:** Counter delta exists before the file starts; total interface counter is used without allocation correlation; selected pair changes after the sample; only one browser provides stats; a tiny test payload is indistinguishable from keepalive/control traffic; hashes pass but RTC bytes are zero.

**Executable check:** Send unique, sufficiently sized deterministic payloads in both directions after a quiescence/baseline check. Assert pair `bytesSent/bytesReceived` increases by a defensible lower bound, the receiver SHA-256 matches, each matching allocation's bytes increase, and both node FIPS counters increase during the same bounded window. Negative fixture sends control traffic/no file and must be rejected as unproven.

**Recovery:** **MEDIUM.** Preserve redacted artifacts and mark the attempt `unproven-fips-webrtc`; do not retry until telemetry correlation or sampling location is corrected. Repeated ambiguity is a Phase 4 contract defect, not a user retry problem.

**Phase to address:** Phase 4 — bidirectional receipt, telemetry correlation, and operator diagnostics.

---

### Pitfall 8: Passing a two-browser smoke through timing luck or a hidden fallback

**What goes wrong:** Fixed sleeps wait long enough on one machine for signaling, TURN allocation, ICE selection, or counters, but a faster/slower run proves the wrong pair or times out. A broad `waitForTimeout` masks a missing readiness signal, and test cleanup/retry silently uses a previously established direct/relay route.

**Why it happens:** Browser ICE and Docker/FIPS startup are asynchronous. A happy-path test often checks only a rendered UI label or one final hash rather than the causal sequence.

**How to avoid:** Replace sleeps with bounded event-driven readiness: node health plus FIPS identity verification, gateway listener/TLS credential allocation, encrypted route acceptance, relay-only candidate gathering, selected pair stabilization, transfer completion, hash verification, and counter sampling. Give every run fresh session IDs, browser contexts, route tokens, payloads, and artifacts. Test negative gates first and assert no fallback decision.

**Warning signs:** `sleep(1000)`/`waitForTimeout` around ICE; test passes only with retries; stale browser local storage or open data channel; output lacks exact selected pair and per-step timestamps; failure is only "timed out"; rerun changes the candidate URL without configuration change.

**Executable check:** The smoke must wait on named events with per-gate deadlines and dump redacted diagnostics on failure. Run it repeatedly from a clean Compose project and prove each run uses fresh route/payload IDs; intentionally delay gateway readiness and assert a stable blocked reason rather than a fallback or flaky pass.

**Recovery:** **MEDIUM.** Quarantine flaky runtime proof as non-evidence, retain failure artifacts, replace the sleep with the missing readiness contract, and rerun the same evidence bundle from clean state before promoting the path.

**Phase to address:** Phase 4 — deterministic two-browser runtime proof and runbook.

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|---|---|---|---|
| Static TURN credentials in runtime config | Fast local smoke | Browser-visible reusable relay secret; no route accounting or revocation | Hermetic, non-production smoke only |
| Gateway in default Docker bridge | Easy Compose service | Working allocation may egress outside FIPS; route claim cannot be audited | Never for a FIPS route |
| `relay/relay` as the only proof | Simple browser assertion | Public TURN masquerades as FIPS; no byte/topology causality | Never |
| Public FIPS descriptor/presence | Easy debugging/discovery | Permanent user-topology linkage and unsolicited route surface | Never |
| Global counter snapshots | Little instrumentation | Cannot distinguish file bytes from control/concurrent traffic | Only a temporary preflight, never final proof |
| Fixed sleeps/retries | Quick green test | Flaky and can observe a stale pair or fallback | Never in the acceptance smoke |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|---|---|---|
| Nostr route response | Treat encrypted delivery as sufficient authorization | Recheck trust, recipient, request/session binding, expiry, schema, local FIPS peer, and remote endpoint before RTC state. |
| Coturn REST auth | Put `static-auth-secret` or derived credential in browser config/logs | Mount secret only to issuer/gateway; mint short, grant-bound credentials locally and redact all values. |
| Coturn networking | Omit `relay-ip` and infer path from the listener URL | Explicitly bind the verified FIPS relay IPv6 and inspect route/interface in the running gateway namespace. |
| Docker Compose | Publish TURN ports and assume namespace/routing correctness | Use per-node shared namespace, inspect it at runtime, and restrict listener/relay port exposure. |
| Browser WebRTC | Preserve default STUN/TURN entries while adding a FIPS gateway | Replace the RTC config for forced FIPS; `relay` policy plus expected selected endpoint verification. |
| Test CA/DNS | Use a self-signed/incorrect `turns:` certificate or let browser pick another host | Install a trusted test CA in each launched context and assert exact selected relay URL. |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|---|---|---|---|
| Unbounded TURN allocations/relay ports | Port exhaustion, orphan allocations, noisy counters | Fixed relay range, per-user/total quotas, short credential and allocation lifetimes, cleanup telemetry | As soon as retries or concurrent transfers occur |
| High-cardinality raw proof telemetry | Logs expose private topology; diagnostics overload Node | Store redacted receipt fields and short-lived correlated artifacts only | Tens/hundreds of concurrent transfers |
| Full stats polling in UI | UI jitter and misleading stale selected pairs | Sample on selection and transfer proof boundaries; retain selected IDs | Multiple active connections per browser |

## Security Mistakes

| Mistake | Risk | Prevention |
|---|---|---|
| Reusable descriptor/grant/credential | Replay, allocation abuse, cross-peer route escalation | Bind to owner/peer/session/digest/gateway; short expiry, single-use, in-memory revocation. |
| Public transport identity/endpoint | User-topology deanonymization and unsolicited probing | Encrypt/address descriptor; redact receipts/logs; never put route identity in public presence. |
| Wrong relay namespace or IP | Clearnet transport mislabeled private | Explicit FIPS relay IP, namespace/route preflight, allocation and FIPS counter correlation. |
| Silent direct/STUN/HTTP fallback | Privacy promise is false despite transfer success | Route-specific `relay` policy, no alternate adapter when forced, explicit blocked reason and receipt. |
| Trusting stats supplied by one browser | One-sided route evidence can be forged/misleading | Require independent A and B selected-pair/byte reports plus gateway and FIPS evidence. |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---|---|---|
| One generic "FIPS failed" state | Operator cannot distinguish no node, identity mismatch, auth, listener, or route proof failure | Stable blocked codes at discovery, verifier, credential, ICE, byte, hash, and topology gates. |
| "Connected" shown after Nostr/ICE | User assumes FIPS file transfer occurred | Show signaling/ICE separately; reserve completed FIPS label for receipt with bytes, hash, relay pair, and counters. |
| Auto fallback after a forced FIPS attempt | User believes privacy selection was honored | Fail closed; offer a separately named alternate route only after explicit user choice. |

## "Looks Done But Isn't" Checklist

- [ ] **Two-node discovery:** Both daemon peers are actual MeshDrop HTTP endpoints — verify reciprocal FIPS IPv6 status/well-known readback and identity/profile equality.
- [ ] **Private descriptor:** Public presence/config/logs contain no FIPS IPv6, FIPS npub, URL, grant, TURN credential, or raw counter — verify serialized artifacts.
- [ ] **Route grant:** Changed recipient, session, nonce, digest, profile, expiry, or second use fails before room join/RTC construction.
- [ ] **Gateway:** TURN process shares the node FIPS namespace — verify `fips0`, relay IP, and IPv6 route from that process namespace.
- [ ] **Credential:** Current local credential allocates; expired/cross-node/replayed credential is denied; shared secret is absent from image/config/browser output.
- [ ] **ICE:** Forced FIPS has only approved gateway configuration and `iceTransportPolicy: "relay"`; selected pair is succeeded `relay/relay` at both browsers.
- [ ] **No Clearnet masquerade:** Selected local relay URL/profile and allocation remote relay address match the verified FIPS gateway topology; public STUN/TURN fixture fails closed.
- [ ] **Bytes:** For A→B and B→A, selected-pair bytes, matching allocation bytes, receiver hash, and same-window FIPS counter deltas all increase.
- [ ] **Browser proof:** Certificate/DNS/IPv6 failures and delayed readiness produce named blocked reasons, not sleep-based retries or a fallback.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---|---|---|
| Daemon peer mistaken for MeshDrop node | HIGH | Disable selection; reprovision/verify endpoint; issue fresh encrypted descriptor; repeat reciprocal status proof. |
| Identity leak or reusable grant | HIGH | Disable profile; revoke grants; rotate exposed TURN secret; scrub retained diagnostics; reissue sessions. |
| Static or stale TURN credentials | HIGH | Stop issuer; rotate secret on issuer/gateway; invalidate allocations; prove config/image/log absence. |
| Public TURN or fallback accepted | HIGH | Downgrade prior receipts to unproven; remove route claim; rebuild scoped relay-only configuration and topology proof. |
| Wrong Docker namespace/IPv6 egress | HIGH | Reattach gateway to node namespace; bind FIPS relay IP; inspect route; rerun full two-node browser proof. |
| Ambiguous counters or flaky smoke | MEDIUM | Preserve artifacts; fix correlation/readiness contract; reproduce from clean topology with unique identifiers. |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---|---|---|
| Daemon peer ≠ MeshDrop node | Phase 1: two-node FIPS topology | Reciprocal FIPS IPv6 HTTP/status and identity/profile checks; daemon-only negative fixture. |
| User/FIPS/session identity confusion and leakage | Phase 2: encrypted descriptor and verifier | Capture public artifacts; mutation/replay tests reject before room/RTC. |
| Static, stale, or cross-node credential | Phase 2: route grant and issuer; Phase 3: gateway | Unit owner/session/TTL/single-use matrix; gateway current-versus-expired auth preflight. |
| Public TURN masquerades as FIPS / silent fallback | Phase 3: scoped relay policy | Browser negative matrix; no STUN/default server; selected-pair and `fallbackUsed === false` assertions. |
| Browser ingress mistaken for FIPS egress | Phase 3: gateway namespace and IPv6 route | Namespace, `relay-ip`, `ip -6 route`, allocation, and `fips0` delta evidence. |
| IPv6, DNS, or certificate fallback | Phase 3: listener preflight; Phase 4: browser matrix | Exact `turns:` TLS/SAN/DNS assertion and fail-closed broken fixtures. |
| False counter proof | Phase 4: proof receipt | Per-attempt baseline/post samples correlate selected pair, allocation token, hash, and FIPS deltas. |
| Sleep-driven/stale browser smoke | Phase 4: deterministic runtime proof | Named event gates, fresh identifiers, clean repeated runs, delayed-readiness negative test. |

## Sources

- Internal evidence: [project requirements](../PROJECT.md) and [live FIPS connection diagnosis](../debug/fips-connection-never-works.md) — **HIGH** confidence for MeshDrop's current topology and failure gates.
- [RFC 8445: ICE](https://www.rfc-editor.org/rfc/rfc8445.html) — **MEDIUM** confidence: host candidates are local host/interface addresses; relayed candidates come from TURN.
- [RFC 8656: TURN](https://www.rfc-editor.org/rfc/rfc8656.html) — **MEDIUM** confidence: allocations, relay addresses, permissions, authentication state, expiry, and the separation of relay from rendezvous.
- [W3C WebRTC](https://www.w3.org/TR/webrtc/) and [WebRTC Stats](https://www.w3.org/TR/webrtc-stats/) — **MEDIUM** confidence: relay-only policy, selected candidate pair, candidate type/URL, and payload-byte metrics.
- [Coturn turnserver reference](https://github.com/coturn/coturn/blob/master/README.turnserver) — **MEDIUM** confidence: REST-secret credentials, listener/relay address distinction, and relay-device warning.
- [Docker bridge networking](https://docs.docker.com/engine/network/drivers/bridge/) and [Docker IPv6 networking](https://docs.docker.com/engine/daemon/ipv6/) — **MEDIUM** confidence: bridge/port publishing and network-environment limits.

---
*Pitfalls research for: MeshDrop v0.18.0 FIPS-Native Discovery and WebRTC Transport*
*Researched: 2026-08-13*
