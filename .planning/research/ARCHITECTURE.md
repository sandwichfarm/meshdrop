# Architecture Research

**Domain:** FIPS-native Nostr route negotiation and browser WebRTC transport
**Researched:** 2026-08-13
**Confidence:** MEDIUM

## Standard Architecture

### System Overview

```text
                         encrypted, addressed Nostr events
┌──────────────────────────────────────────────────────────────────────────┐
│ Browser A              control plane                  Browser B           │
│ ┌───────────────┐  route request/response  ┌───────────────┐              │
│ │ NostrMesh     │◄────────────────────────►│ NostrMesh     │              │
│ │ descriptor    │                           │ descriptor    │              │
│ │ verifier gate │                           │ verifier gate │              │
│ └──────┬────────┘                           └────────┬──────┘              │
│        │ same-origin verification/credential request  │                    │
│ ┌──────▼────────┐                           ┌────────▼──────┐              │
│ │ RTCPeerConn.  │                           │ RTCPeerConn.  │              │
│ │ relay policy  │                           │ relay policy  │              │
│ └──────┬────────┘                           └────────┬──────┘              │
└────────┼─────────────────────────────────────────────┼─────────────────────┘
         │ local TURN/TURNS ingress                     │
┌────────▼───────────────────────┐   FIPS IPv6   ┌──────▼─────────────────────┐
│ MeshDrop Node A namespace      │◄─────────────►│ MeshDrop Node B namespace  │
│ ┌────────────────────────────┐ │ relay bytes   │ ┌────────────────────────┐ │
│ │ Node/Express               │ │               │ │ Node/Express           │ │
│ │ - FIPS route verifier      │ │               │ │ - FIPS route verifier  │ │
│ │ - short-lived cred issuer  │ │               │ │ - short-lived issuer   │ │
│ │ - route-proof collector    │ │               │ │ - proof collector      │ │
│ └──────────┬─────────────────┘ │               │ └─────────┬──────────────┘ │
│ ┌──────────▼─────────────────┐ │               │ ┌─────────▼──────────────┐ │
│ │ TURN gateway A             │ │               │ │ TURN gateway B         │ │
│ │ browser listener + fips0   │ │               │ │ browser listener+fips0  │ │
│ └──────────┬─────────────────┘ │               │ └─────────┬──────────────┘ │
│ ┌──────────▼─────────────────┐ │               │ ┌─────────▼──────────────┐ │
│ │ FIPS daemon/control, fips0 │ │               │ │ FIPS daemon/control     │ │
│ └────────────────────────────┘ │               │ └────────────────────────┘ │
└────────────────────────────────┘               └────────────────────────────┘
```

This is an integration slice, not a replacement for the existing browser-owned
peer list, route selection, RTC setup, Nostr signaling, or file flow. Nostr
remains the authenticated control plane. FIPS is used to verify the remote
node and to constrain the relay-to-relay leg; it never becomes an excuse to
put a raw FIPS address into SDP or invent ICE candidates.

### Component Responsibilities

| Component | Responsibility | Status / change |
|---|---|---|
| `public/scripts/fips-discovery.js` | Create the local FIPS route offer after FIPS is active; retain pairwise room behavior. | **Modify:** add only signed/verified FIPS route identity and a gateway-profile identifier, never TURN secrets. |
| `public/scripts/nostr-mesh.js` | Decrypt, bind, expire, normalize, and accept route responses. | **Modify:** make FIPS descriptor acceptance asynchronous and block room join / RTC creation until local-node verification succeeds. |
| `public/scripts/network.js` / `RTCPeer` | Choose route, configure `RTCPeerConnection`, relay SDP/ICE, file transfer, UI route status. | **Modify:** obtain credentials only from its own node, construct route-scoped relay RTC config, record selected-pair and transfer proof; retain existing standard signaling. |
| `server/federation.js` + FIPS control client | Existing server-to-server FIPS identity checks: local daemon peer match, remote `GET /fips/status`, matching npub/IPv6, availability. | **Reuse and extract:** shared `FipsRouteVerifier`; do not couple browser WOT route verification to the public federation event. |
| `server/relay-ice-config.js` | Existing static TURN config normalization and `relay` policy. | **Modify:** static config is topology/bootstrap metadata only in production; remove browser-delivered long-lived credentials from the normal route. |
| New `server/fips-route-session.js` | Hold a short-lived, single-peer verified-route grant keyed by local Nostr pubkey, remote Nostr pubkey, session ID, descriptor digest, and expiry. | **New.** In-memory is appropriate: routes are intentionally ephemeral and server restart must fail closed. |
| New `server/fips-turn-credentials.js` + same-origin endpoint or WS request | Verify the browser's signed identity and route grant, mint a local TURN REST credential, rate-limit it, and redact it from logs/proofs. | **New.** Only Node and its attached TURN gateway receive the shared secret. |
| New per-node TURN/TURNS gateway | Give the locally attached browser a reachable TURN listener; bind relay allocation / egress to `fips0`; emit allocation and byte telemetry. | **New Docker service/process, same network namespace as its node.** |
| New `server/fips-route-proof.js` | Join browser RTC stats, file hash, gateway allocation telemetry, and FIPS interface/peer counter deltas into one fail-closed route proof. | **New.** A UI badge must consume this result, not infer success from state changes. |

### Trust Boundaries

| Boundary | Trusted input | Required check | Fail-closed outcome |
|---|---|---|---|
| Nostr event → browser | Addressed encrypted response from followed peer | Existing request nonce, session ID, sender/recipient pubkey, response binding, TTL; then schema validation. | Reject as unsolicited, stale, mismatched, or malformed. Do not join a FIPS room. |
| Browser → local node verifier | Candidate descriptor from already accepted Nostr envelope | Same-origin authenticated browser/session plus route fields; local node checks its daemon peer list and remote FIPS `/fips/status`. | No route grant, no RTC object, exact blocked reason. |
| Descriptor → remote endpoint | `fipsNpub`, normalized FIPS IPv6, endpoint profile/digest | Route npub/IPv6 must match a connected local FIPS peer, the FIPS IPv6 URL host, and remote status identity; remote node must advertise the expected gateway profile. | `fips-peer-unavailable`, `fips-route-identity-mismatch`, or `route-unavailable`; never use a Clearnet endpoint. |
| Browser → TURN credential issuer | Local signed Nostr identity + verified route grant | Grant is owner-, peer-, session-, descriptor-digest-, gateway-id-, and expiry-bound; origin/rate limits apply. | No credential. A room ID alone is not authority. |
| Node → TURN gateway | Short-lived allocation username / opaque route token | Gateway validates HMAC credential expiry and allowed realm; telemetry correlates only opaque token hash. | Allocation denied. Never persist per-user TURN passwords. |
| Browser RTC → proof | Browser `getStats()` and received-file hash | Both selected candidate types are `relay`, expected local gateway profile is used, byte/hash evidence exists, and no disallowed fallback is recorded. | `unproven-fips-webrtc`; label signaling-only/failed, not FIPS WebRTC. |

## Recommended Project Structure

Keep the present flat browser/server layout; this milestone does not justify a
framework migration. Place the integration near its existing owners:

```text
server/
├── federation.js                 # extract reusable FipsRouteVerifier
├── fips-route-session.js         # new, ephemeral verified descriptor grants
├── fips-turn-credentials.js      # new, local TURN REST credential minting
├── fips-route-proof.js           # new, proof aggregation and validation
├── relay-ice-config.js           # existing topology/profile normalization
└── server.js                     # narrow same-origin verification/credential routes

public/scripts/
├── fips-discovery.js             # descriptor creator/join controller
├── nostr-mesh.js                 # encrypted descriptor acceptance gate
└── network.js                    # route-scoped RTC config and browser telemetry

docker/
├── turn/turnserver.conf          # gateway template: auth, TLS, relay interface
└── fips-webrtc/                  # two-node executable topology and probe scripts

scripts/
├── fips-native-host-ice-probe.mjs
├── fips-turn-gateway-preflight.mjs
└── fips-webrtc-two-browser-smoke.mjs
```

The only durable state should be gateway configuration, TLS material, and a
deployment secret. Verified route grants, credentials, allocation correlation,
and proof attempts must expire and disappear after restart.

## Architectural Patterns

### Pattern 1: Encrypted descriptor, local verification, then capability grant

**What:** An addressed Nostr route response conveys a minimal, session-bound
FIPS descriptor. The receiving browser asks its own MeshDrop node to verify it
over the local node's FIPS interface. Only a successful result creates an
ephemeral capability grant usable for local TURN credentials.

**When to use:** Every `routeType: "fips"` route response before `_joinPrivateRoute`
or any `RTCPeerConnection` construction.

**Trade-offs:** It adds one same-origin round trip and requires both browsers
to be attached to a backend-capable node. It prevents browser reachability
assumptions, public topology disclosure, and an attacker-selected TURN URL
from becoming a connection attempt.

**Recommended descriptor shape:**

```typescript
type FipsRouteDescriptor = {
  routeType: "fips";
  rooms: string[];                   // existing pairwise/public room rules
  peerPubkey: string;                // responder's user Nostr pubkey
  sessionId: string;                 // equals encrypted response session
  expiresAt: number;                 // short TTL; existing envelope also checks it
  fips: {
    npub: string;                    // transport identity, distinct from peerPubkey
    ipv6: string;                    // normalized FIPS address, never an ICE candidate
    endpointProfile: string;         // remote gateway profile/certificate digest ID
  };
  gateway: {
    profile: string;                 // expected overlay/gateway topology, not secret
    credentialAudience: "local-node";
  };
};
```

Do **not** include a FIPS base URL if it is derivable as `http://[ipv6]:3000`,
TURN `username`, TURN `credential`, raw topology counters, a user↔FIPS
identity mapping, or a candidate string. The local verifier derives the FIPS
endpoint, verifies it with the same identity checks already used by
`_verifyFipsRoute`, and returns only a bounded result such as:

```typescript
type VerifiedFipsRoute = {
  grantId: string;                   // opaque, one use or short TTL
  expiresAt: number;
  localGateway: { profile: string; urls: string[]; tlsFingerprint: string };
  rtcPolicy: "relay";
};
```

`grantId` is not transferable authorization: the issuer binds it to the local
authenticated browser's user pubkey, remote pubkey, session ID, descriptor
digest, and local gateway profile.

### Pattern 2: Per-node FIPS TURN gateway with local credential issuance

**What:** Each MeshDrop node hosts the TURN gateway used by browsers attached
to that node. The browser accesses a configured local `turns:` listener; the
gateway's relayed allocation and gateway-to-gateway egress use the node's
`fips0` namespace. The remote relayed address is therefore reachable between
gateways over FIPS, not advertised as a browser host candidate.

**When to use:** The production route. This is the only recommended path to
the milestone's required relay-only candidate pair in the current Docker
topology.

**Credential flow:**

```text
1. Browser accepts encrypted Nostr response syntactically.
2. Local Node verifies remote FIPS peer + remote status + gateway profile.
3. Browser asks its local Node for credentials using verified grantId.
4. Node creates expiry:opaqueRouteId and HMAC(shared TURN secret, username).
5. Browser receives { urls, username, credential } for its *local* gateway.
6. RTCPeerConnection({ iceServers, iceTransportPolicy: "relay" }) gathers normally.
7. Gateway records allocation keyed by hash(opaqueRouteId), expiry, bytes, peer relay.
```

Use a coturn-compatible shared-secret REST credential deployment for the
gateway: a timestamp-bearing username and HMAC-derived credential. The
credential should expire before the descriptor expiry (for example, 5 minutes
inside a 10-minute descriptor) and be invalidated in-memory when the route is
aborted. The static `FIPS_RELAY_ICE_*` credentials currently accepted by
`relay-ice-config.js` remain suitable for a hermetic smoke only; they are not
acceptable production browser credentials.

**Docker namespace rule:** A sidecar must use `network_mode: service:node-a`
(and likewise for node-b), or an equally strong explicit network-namespace
attachment. It must bind allocations/relay egress to `fips0` and expose only
the browser listener ports deliberately required for the local test surface.
Running TURN in Docker's default bridge namespace would route its relay
traffic outside the FIPS interface and makes a relay label untrustworthy.
Mount the shared TURN secret as a Docker secret/read-only file only into the
Node issuer and its own TURN gateway. Do not put it in `/config`, a Nostr
descriptor, image layer, browser bundle, or logs.

The browser-to-attached-gateway leg needs an explicit deployment definition.
For the proof harness it should be loopback or a named same-node private test
network. It is ingress to the FIPS gateway, not permission to fall back to a
remote Clearnet data route. A deployment that exposes TURN on a public/LAN
interface must document and prove that access leg separately; it cannot claim
an end-to-end no-Clearnet property merely because gateway egress is FIPS.

### Pattern 3: Standard ICE gathering, post-selection enforcement

**What:** Let the browser gather candidates from the temporary local TURN
configuration and exchange them through existing signed/session-checked Nostr
signaling. Set `iceTransportPolicy: "relay"`; do not inject FIPS IPv6, manually
rewrite candidate strings, or treat Nostr descriptor metadata as a candidate.

**When to use:** Every forced-FIPS or Clearnet-excluded route attempt.

**Trade-offs:** Relay increases latency and gateway cost, but the policy makes
privacy and routing inspectable. RFC 8445 treats host candidates as addresses
on interfaces local to the ICE agent and relayed candidates as TURN
allocations; a FIPS address only inside a server container is neither for a
host browser candidate nor a safe thing to paste into signaling.

At connection completion, retrieve the `transport.selectedCandidatePairId` (or
selected candidate-pair fallback) from `getStats()`. Both browser reports must
have succeeded candidate pairs where `local.candidateType === "relay"` and
`remote.candidateType === "relay"`; each must match the expected gateway
profile. Keep the current session/ufrag validation on incoming ICE messages.
Relay-only config constrains which candidates the browser uses, while these
post-selection checks prove that the constraint was actually realized.

### Native Host-Interface ICE vs TURN Gateway

| Criterion | Native host-interface ICE | Per-node FIPS TURN gateway |
|---|---|---|
| Preconditions | `fips0` is owned and routable by the actual browser host. | FIPS exists in the node namespace; browser can reach its attached gateway. |
| ICE result | FIPS IPv6 can appear as a standard **host** candidate. | Browser gathers standard **relay** candidates from TURN. |
| Current topology | Not viable: macOS browser has no `fips0`; it exists only in the MeshDrop container. | Viable architecture if TURN shares node namespace and relay egress binds to `fips0`. |
| Meets milestone `relay/relay` acceptance | No. A successful native path is host/host (or host/relay), not relay/relay. | Yes, when both selected pairs are relay and gateway/FIPS counters increase. |
| Privacy/ops | Reveals FIPS host address to the peer; ties browser host networking to daemon lifecycle. | Hides endpoint host addresses from peer ICE; credentials and access can be short-lived; costs a relay hop. |
| Product recommendation | Time-boxed executable feasibility probe only. Never fall back to it silently. | **Recommended production path.** |

Native host-interface ICE should be tested first because it is cheap and
settles the platform fact: create a host-visible FIPS interface on both actual
browser hosts, verify IPv6 routing, gather candidates, and observe a FIPS
prefix host candidate. Stop the experiment after recording the result. Even a
pass cannot satisfy this milestone's relay-only acceptance and must not delay
gateway work.

## Data Flow

### FIPS Route Establishment

```text
Browser A                 Node A/FIPS A      Nostr       Browser B / Node B/FIPS B
    │ route request ───────────────────────────►│
    │◄── encrypted response: session + FIPS identity + profile ─────────────│
    │ same-origin verify(descriptor) ─►│
    │                                  │ local peer identity matches Fips A
    │                                  │ GET http://[Fips B]:3000/fips/status
    │                                  │ remote npub/IPv6/profile match
    │◄── grant or exact refusal ───────│
    │ local credential(grant) ────────►│
    │◄── local turns URL + short credential ─│
    │ create RTC relay-only; normal Nostr SDP/ICE signaling ───────────────►│
```

Each node independently verifies the descriptor it receives. Neither a
connected daemon peer, public federation event, Nostr event delivery, nor an
ICE `connected` state is enough to skip that verification.

### Relay Byte and Proof Flow

```text
Browser A → local TURN gateway A ⇄ fips0 A ⇄ FIPS mesh ⇄ fips0 B ⇄ local TURN gateway B ← Browser B
       │                 │                                  │                        │
       └──── RTC stats ──┴──── allocation + interface deltas ┴──── file hash/bytes ┘
                                      ↓
                              FIPS route proof = verified / rejected
```

The two gateways need not expose an unauthenticated public federation API.
They communicate as normal TURN relay endpoints using FIPS-routed addresses.
Only the local Node mints a credential for its attached browser. Candidate
pair selection remains an ICE operation; gateway topology evidence is proof,
not an instruction to force a candidate.

### Proof Telemetry Contract

Record one redacted proof per attempted transfer. Route statuses remain useful
diagnostics but do not constitute proof.

| Signal | Producer | Required assertion |
|---|---|---|
| `descriptorDigest`, local/remote user pubkey hashes, FIPS npub/IPv6 hashes, session/expiry | route verifier | Descriptor was encrypted-route bound and verified before RTC creation. Never log raw IDs in normal mode. |
| `gatewayProfile`, TLS fingerprint, allocated route-token hash, credential expiry | local gateway / issuer | Both allocations used the expected node gateway and a live short credential. |
| `iceTransportPolicy`, selected local/remote candidate types, candidate-pair state, protocol | each browser `getStats()` | Policy is `relay`; pair succeeded; both candidate types are `relay`; endpoint/profile maps to the accepted gateway. |
| data channel and file bytes, SHA-256 sender/receiver | browser transfer flow | Bidirectional transfer occurred and each received payload hash matched. |
| allocation sent/received bytes, peer relayed address class | both gateways | Traffic correlates to the opaque route token and remote relay falls in the verified FIPS topology. |
| pre/post `fips0` RX/TX or daemon per-peer counters | both node namespaces | Counters increase during the transfer window; collect baseline after allocation and before file bytes to reduce noise. |
| fallback decision + blocked reason | route manager | `fallbackUsed === false`; forced FIPS never switches to direct, STUN, WebSocket, HTTP stream, or another route. |

The present `scripts/turn-relay-smoke-browser.mjs` already locates selected
candidate pairs and checks `relay` on both sides. Extend that mechanism; do
not substitute a mocked candidate report. Add FIPS topology observations and
bidirectional payload/hash evidence around it.

## Scaling Considerations

| Scale | Architecture adjustments |
|---|---|
| Two-node proof | One gateway per node, in-memory grants, file-mounted secret, interface counter snapshots, deterministic ports and names. |
| 1k users | Keep credential issuer stateless except a bounded TTL/revocation cache; per-node gateway quotas and allocation telemetry; aggregate redacted route proofs. |
| 100k+ users | Separate credential/proof telemetry ingestion from the Node signaling process, rotate secrets through a secret manager, shard gateway pools by node/region while retaining route-profile binding. Do not centralize FIPS identity or weaken local verification. |

First bottleneck is TURN bandwidth/allocation quota, not Nostr descriptors.
Second is high-cardinality proof telemetry; keep raw RTC stats and raw IPs out
of general logs, retaining only the small evidence set required to audit a
route claim.

## Anti-Patterns

### Advertising a container FIPS IPv6 as browser ICE

**What people do:** Add `fipsIpv6` from a route descriptor to SDP or a custom
candidate list.

**Why it's wrong:** ICE host candidates belong to local browser interfaces.
The current browser host cannot route the container-only `fips0`; candidate
injection would also bypass ICE's normal gathering and security/session checks.

**Do this instead:** Verify FIPS IPv6 server-to-server and use it as gateway
relay egress. Let `RTCPeerConnection` gather TURN candidates normally.

### Shipping static TURN credentials in `/config` or encrypted descriptors

**What people do:** Reuse `FIPS_RELAY_ICE_USERNAME/CREDENTIAL` for every
browser or send the credentials inside the Nostr route response.

**Why it's wrong:** Addressing/encryption does not make a long-lived bearer
credential safe; it leaks through browser memory, logs, replay, or copied
descriptors and defeats per-route accounting.

**Do this instead:** Have each local Node mint a short, route-bound TURN REST
credential after its own verifier grants access. Send only a gateway profile
through Nostr.

### Treating relay selection as FIPS proof

**What people do:** Claim success from `relay/relay`, an open channel, or a
configured `turn:` URL.

**Why it's wrong:** A public TURN server also produces relay candidates. None
proves the gateway-to-gateway leg used FIPS or that file bytes traversed it.

**Do this instead:** Require selected-pair stats, gateway allocation bytes,
FIPS interface/per-peer counter deltas, bidirectional file hashes, and no
fallback in the same proof window.

### Merging user npub, FIPS npub, and gateway identity

**What people do:** Store or announce a stable user-to-FIPS mapping.

**Why it's wrong:** It exposes persistent transport topology and expands a
compromise of one identity into authority over another.

**Do this instead:** Bind the distinct identities only inside the short-lived,
addressed session descriptor; log digests rather than IDs.

### Depending on the public `fips-federation` event

**What people do:** Make browser WebRTC depend on server federation discovery
or relax private-WOT scope so a public event becomes available.

**Why it's wrong:** Current federation discovery has separate WOT scope gates
and is not the normal browser negotiation path. It leaks more topology and
does not solve browser ICE reachability.

**Do this instead:** Reuse server-side verification code behind the normal
encrypted Nostr route acceptance flow. Keep public/server federation optional
and independently verified.

## Integration Points

### External Services

| Service | Integration pattern | Notes |
|---|---|---|
| Nostr relay | Existing encrypted addressed request/response and SDP/ICE exchange. | Nostr carries control only. Reject unsolicited/stale/mismatched descriptors before route join. |
| FIPS daemon | Existing control status/peer list plus FIPS IPv6 HTTP status verification. | A daemon peer is only a route candidate; it becomes a MeshDrop route after identity and endpoint checks. |
| TURN/TURNS implementation (coturn-compatible) | Per-node gateway using shared-secret REST credentials, TLS, quota, allocation telemetry, FIPS-bound relay egress. | Browser must be able to reach its own gateway. `turn:` alone is insufficient; prefer `turns:` where browser/TLS deployment supports it. |
| Docker / Playwright harness | Two independent FIPS MeshDrop nodes, two gateway processes/namespaces, two browsers, FIPS counter probes. | Test actual namespace routes; a unit test cannot prove the data path. |

### Internal Boundaries

| Boundary | Communication | Notes |
|---|---|---|
| `FipsDiscoveryController` ↔ `NostrMeshProtocol` | Descriptor creation/normalization | Extend schema with FIPS identity/profile; do not duplicate generic event checks. |
| `NostrMeshProtocol` ↔ local route verifier | Async same-origin API / WS request | It must be a hard acceptance gate before `_joinPrivateRoute`; preserve exact refusal reason. |
| verifier ↔ `MeshFederation` FIPS logic | Shared pure verifier/service | Reuse `_verifyFipsRoute` checks, but do not invoke public federation announcement/subscription as a dependency. |
| browser route manager ↔ credential issuer | One short-lived, owner-bound grant | Browser receives local gateway RTC credentials only after verification. |
| credential issuer ↔ TURN gateway | File/secret-backed shared secret plus allocation audit stream | Never expose the secret through `/config`; redact credentials from logs. |
| RTCPeer ↔ route proof collector | Browser event/proof post after transfer; gateway and FIPS snapshots | Only a completed proof promotes route state to verified. |

## Dependency-Aware Build Order

1. **Make two real nodes a deterministic FIPS topology.**
   Build Node A and Node B with distinct FIPS identities, both real MeshDrop
   HTTP servers. From each node namespace prove remote `/fips/status` and
   `/.well-known/meshdrop-federation`, exact FIPS identity match, and baseline
   `fips0` counter collection. This eliminates the present false premise that
   arbitrary public daemon peers are MeshDrop nodes.

2. **Extract and test the shared FIPS endpoint verifier.**
   Factor the existing `_verifyFipsRoute` rules into a reusable pure/service
   boundary. Pin accepted and refused cases: missing/malformed identity,
   absent daemon peer, base-host mismatch, remote status mismatch, unavailable
   remote, expiry, and profile mismatch. Do not change browser route selection
   yet.

3. **Run the native host-interface experiment, then decide it explicitly.**
   On the actual two browser hosts—not inside Node containers—make `fips0`
   visible and routable, gather candidates, and compare host candidates with
   expected FIPS IPv6. Record pass/fail and privacy behavior. The current
   container-only topology should fail this precondition. A pass is evidence
   for a future direct mode only; it does not replace the required relay-only
   implementation.

4. **Build the two per-node gateway topology before UI integration.**
   Add the TURN service to each Node's network namespace, route allocations
   through `fips0`, create the local browser ingress, enable short-secret
   auth/TLS, and produce a gateway preflight: valid allocation from each
   browser side, gateway peer address in FIPS topology, and counter deltas.
   Keep a deliberately invalid/non-FIPS configuration test that is rejected.

5. **Implement route schema, server verification grants, and credential minting.**
   Extend only the private encrypted FIPS route descriptor. The receiving
   `NostrMesh` must await verification before joining rooms or constructing
   `RTCPeer`; then it asks its own node for a local expiring credential. Update
   capability output to describe availability/profile without credentials.
   Regressions must show no static secret in `/config`, event content, or
   route-status logs.

6. **Constrain and prove browser ICE.**
   Use the minted local config with `iceTransportPolicy: "relay"`; retain
   normal ICE event exchange and existing session guards. Extend the existing
   relay smoke's real `getStats()` selected-pair inspection with expected
   gateway profile, both browser data-channel byte stats, and no-fallback
   behavior. Fix the known invalid Pollen smoke fixture before treating the
   aggregate bridge suite as green.

7. **End with the full two-browser acceptance run.**
   Two independent browsers attached to Node A/B send distinct files in both
   directions. The run passes only if both hashes match, both sides report
   selected `relay/relay` candidates, each gateway reports correlated relay
   bytes, FIPS `fips0`/peer counters increase during each transfer, and route
   proof records `fallbackUsed: false`. Publish the exact Docker topology,
   commands, redacted diagnostics, and operator runbook. Otherwise report the
   precise blocked reason and leave FIPS labeled signaling-only/unsupported.

## Sources

- [W3C WebRTC Recommendation — RTCConfiguration and relay ICE policy](https://www.w3.org/TR/webrtc/#dom-rtcconfiguration-icetransportpolicy) — MEDIUM confidence from the research confidence seam; primary specification cross-check.
- [RFC 8445 — ICE candidate gathering](https://www.rfc-editor.org/rfc/rfc8445#section-5.1.1) — MEDIUM confidence from the research confidence seam; primary standards source.
- [coturn TURN server documentation — REST shared-secret credentials](https://github.com/coturn/coturn/blob/master/README.turnserver) — MEDIUM confidence from the research confidence seam; upstream implementation documentation.
- [MeshDrop WebRTC overlay transport requirements](../../docs/webrtc-overlay-transport-requirements.md) — current project contract.
- [MeshDrop route adapter contract](../../docs/adr/0001-route-adapter-contract.md) — current project contract.
- [FIPS connection diagnosis](../debug/fips-connection-never-works.md) — current runtime evidence.

---
*Architecture research for: FIPS-native Nostr route negotiation and browser WebRTC transport*
*Researched: 2026-08-13*
