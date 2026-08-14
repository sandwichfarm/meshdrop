# Stack Research

**Domain:** FIPS-native discovery and FIPS-backed browser WebRTC transport
**Researched:** 2026-08-13
**Confidence:** MEDIUM — all external claims use primary specifications or upstream-maintained Coturn/Docker documentation; the required FIPS-specific two-browser runtime proof is not yet available.

## Recommendation

Adopt **one Coturn gateway per MeshDrop FIPS node** as the v0.18.0 implementation path. Each gateway has two deliberately separate surfaces:

1. a **browser-facing TURN/TURNS listener**, reachable by that node's browser; and
2. a **FIPS-bound allocation/relay address**, bound to that node's `fips0` IPv6 so gateway-to-gateway relay traffic is carried by FIPS.

This is the only robust path for the current topology. RFC 8445 gathers host candidates from IP addresses visible to the browser's own ICE agent; the observed `fips0` only exists in the MeshDrop container, while the test browser runs on macOS. Announcing that container IPv6 in Nostr may authenticate discovery, but cannot make it a host candidate or make the macOS browser route to it. [RFC 8445 §5.1.1](https://www.rfc-editor.org/rfc/rfc8445.html#section-5.1.1)

Keep **native FIPS host ICE** as a first experiment, not the production dependency. It can qualify only on a Linux host where the actual browser process owns a live FIPS interface, can gather the expected host IPv6 itself, and a two-browser transfer proves that selected host pair plus FIPS counter increase. It is invalid for a Docker-only `fips0`, Docker Desktop's VM namespace, or an address merely copied into Nostr metadata.

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| [Coturn Docker image](https://github.com/coturn/coturn/releases) | `coturn/coturn:4.17.2-r0`, then pin the resolved digest | Per-node TURN/TURNS listener and FIPS-bound relay allocation | Official upstream Docker release `4.17.2-r0` is the image build of Coturn 4.17.2. Coturn supports separate listener and relay addresses, TURN REST shared-secret authentication, TLS certificates, quotas, and bounded relay ports. It fits MeshDrop's existing generic Coturn relay smoke without a new browser or Node TURN implementation. |
| [WebRTC 1.0](https://www.w3.org/TR/webrtc/) browser API | Browser-provided | Relay-only connection construction and selected-pair evidence | Existing `RTCPeerConnection` already accepts `iceServers` and `iceTransportPolicy: "relay"`; that policy constrains candidates used for checks to relays. Browser stats identify `relay` candidates and their ICE-server URL, so the product can prove the selected endpoint rather than trust a label. |
| [Node.js `node:crypto`](https://nodejs.org/api/crypto.html) | Existing runtime; no package | Mint temporary Coturn REST credentials | Use `createHmac("sha1", turnSecret)` to issue Coturn's documented `timestamp:opaque-session` username and Base64 HMAC credential. The secret remains server-only; no `npm` dependency, database, OAuth provider, or long-lived browser password is needed for this milestone. |
| [RFC 8445 ICE](https://www.rfc-editor.org/rfc/rfc8445.html), [RFC 8656 TURN](https://www.rfc-editor.org/rfc/rfc8656.html), [RFC 8489 STUN](https://www.rfc-editor.org/rfc/rfc8489.html) | Standards | Correct boundary between discovery, ICE, relay allocation, and credential lifetime | RFC 8656 is the current TURN specification (it obsoletes RFCs 5766 and 6156) and describes the relayed address as the data-plane address exchanged through the existing rendezvous protocol. RFC 8489 distinguishes temporary credentials issued by an antecedent application protocol from pre-provisioned long-term credentials. |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| MeshDrop `server/relay-ice-config.js` | Existing | Normalizes per-route `turn:`/`turns:` config and forces relay-only policy | Extend it to carry non-secret gateway metadata only. Do **not** use its static `USERNAME`/`CREDENTIAL` environment plumbing for production FIPS; that would disclose a long-lived secret through `/config`. |
| MeshDrop `public/scripts/fips-discovery.js` and `public/scripts/nostr-mesh.js` | Existing | Encrypted, addressed FIPS route descriptor exchange | Extend the normal route descriptor with verified FIPS identity and a short-lived gateway/session reference. It is discovery/authorization metadata, not an ICE candidate injection mechanism. |
| MeshDrop `scripts/turn-relay-smoke-browser.mjs` + Playwright `1.61.1` | Existing | Two-browser transfer and `getStats()` selected-pair inspection | Copy its real browser transfer shape for the new two-node FIPS smoke. Require both selected candidate types to be `relay`, both expected gateway URLs, matching payload hash, no fallback, and FIPS byte counters before/after. |
| `iproute2` `ip -s link` and existing FIPS control/status API | Host/FIPS-runtime supplied | Gateway namespace and FIPS byte evidence | Use in the Docker smoke/runbook to assert the FIPS IPv6 is assigned where Coturn runs and to capture `fips0`/forwarded-byte deltas. This is runtime proof, not a shipped JavaScript dependency. |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| Linux Docker Engine + Compose | Reproducible two-node FIPS and two-gateway integration topology | Docker documents IPv6 bridge networking as Linux-host-only. Use explicit user-defined networks and do not infer FIPS reachability from Docker IPv6. Docker Desktop/macOS must exercise the gateway path, not native host ICE. [Docker IPv6 docs](https://docs.docker.com/engine/daemon/ipv6/) |
| Coturn `turnutils_uclient` | Diagnose listener, certificate, REST credential, allocation, and relay-port failure separately from MeshDrop | Run it only as a gateway bring-up check. It cannot replace the browser transfer proof because it does not exercise browser ICE selection, encrypted Nostr negotiation, or MeshDrop file verification. |

## Integration Contract

### 1. Gateway deployment and address separation

Run one Coturn container/process **in the same Linux network namespace as that node's FIPS interface**, or give the gateway a dedicated namespace with a verified route and source binding through that interface. Configure each node conceptually as:

```text
Browser A -- TURN/TURNS listener A -- Coturn A relay socket on fips0 -- FIPS mesh -- Coturn B relay socket on fips0 -- TURN/TURNS listener B -- Browser B
```

`--listening-ip` is the browser-reachable listener address; `--relay-ip=<node FIPS IPv6>` is the allocation address/source used toward the peer. Coturn documents those as different controls and explicitly notes that the relay IP is used to relay packets to the peer. Do not rely on default relay-address selection: it normally derives the relay address from the client-socket family, which makes the FIPS topology ambiguous. [Coturn reference](https://raw.githubusercontent.com/coturn/coturn/master/README.turnserver)

Use a node-local hostname for the browser-facing `turns:` listener and publish only necessary ports:

```text
turns:turn-a.example.test:5349?transport=tcp
turn:turn-a.example.test:3478?transport=udp   # optional only after explicit UDP proof
relay UDP range: a small fixed range, reachable between the two FIPS relay IPv6 addresses
```

Set Coturn `realm`, `lt-cred-mech`, `use-auth-secret`, `static-auth-secret`, `fingerprint`, `min-port`, `max-port`, `no-cli`, `no-multicast-peers`, `no-software-attribute`, per-user/total quotas, and a fixed `relay-ip`. Add `external-ip` only where listener/relay NAT mapping is real and one-to-one; Coturn requires the advertised relay port mapping to stay stable. Never configure the Docker bridge IPv6 or a public listener IPv6 as `relay-ip` and call it FIPS.

The browser-facing connection to a local gateway is a bootstrap leg. It is **not** proof that FIPS carried bytes. The FIPS claim depends on the allocation-to-allocation gateway leg using the FIPS IPv6 interface and producing the required topology counter deltas. This distinction preserves the existing route contract: `relay/relay` is necessary but is not sufficient.

### 2. Certificates and listener reachability

For `turns:` mount a certificate and private key into Coturn. The certificate SAN must match the exact hostname present in the browser's `turns:` URL and chain to a trust anchor of the two test browsers. Coturn supports a PEM certificate and private key on its TLS listener. Certificates authenticate/encrypt the browser-to-listener hop; they neither establish nor replace FIPS identity.

Do not use a raw FIPS IPv6 URL as the public `turns:` hostname unless both browser DNS/certificate validation and actual browser routing prove it. Do not use self-signed certificates in the final browser proof. For the deterministic Docker test, install a test CA in the launched browser contexts; for deployment, use an operator-provisioned certificate. Certificate material and `static-auth-secret` belong in Docker secrets/read-only mounts, never route descriptors, checked-in `.env`, `RTC_CONFIG`, or `/config`.

### 3. Short-lived credentials

Add a small server-owned FIPS ICE credential issuer beside `server/relay-ice-config.js`; use built-in `node:crypto`, not a new package. It should:

1. accept only an already verified, addressed Nostr FIPS session route;
2. mint `username = "<unix-expiry>:<opaque-session-id>"` for a 60–120 second TTL;
3. mint `credential = base64(HMAC-SHA1(username, TURN_REST_SECRET))`, the exact Coturn `--use-auth-secret` format;
4. return `{ urls, username, credential, credentialType: "password", expiresAt, gatewayId, relayEndpoint }` only to that browser's local, verified route session; and
5. reject expired route/session, untrusted Nostr peer, inactive/mismatched FIPS identity, unavailable gateway, and Clearnet-excluded route without a FIPS topology binding.

Coturn's own reference specifies the timestamped username and Base64 HMAC-secret password; RFC 8489 also defines temporary username/password credentials as application-issued and time-limited. [Coturn auth-secret reference](https://raw.githubusercontent.com/coturn/coturn/master/README.turnserver) [RFC 8489 §2](https://www.rfc-editor.org/rfc/rfc8489.html#section-2)

Do not use `credentialType: "oauth"` in v0.18.0. It needs a proper third-party authorization system with access-token lifecycle and key distribution; RFC 7635 makes those additional responsibilities explicit. Coturn's secret-based temporary credentials provide the exact, bounded authority needed here without adding an identity system. [RFC 7635](https://www.rfc-editor.org/rfc/rfc7635.html)

### 4. Discovery versus ICE

Extend `FipsDiscoveryController.routeDescriptorFor()` and normal encrypted `NostrMesh` route-response validation to carry:

```text
fipsNpub, fipsIpv6, gatewayId, relayEndpoint, routeSessionId, expiresAt, topologyEvidence
```

Keep that envelope encrypted, addressed, short-lived, and bound to the Nostr peer pubkey. Before accepting it, verify the FIPS npub/IPv6 against local daemon peer state and remote FIPS status, verify the remote MeshDrop endpoint identity, and verify that `relayEndpoint` matches the gateway capability for that node. The existing federation verifier already demonstrates these identity comparisons; reuse the same validation rules rather than adding a second trust model.

Those fields are **route discovery and authorization facts only**. Do not construct, rewrite, or insert an ICE host candidate from `fipsIpv6`. Standard ICE gathers the candidate and signals it through SDP/`onicecandidate`; TURN returns the relayed address, which the existing encrypted Nostr signaling already transports. RFC 8656 deliberately leaves that rendezvous/candidate exchange outside TURN itself. [RFC 8656 §1](https://www.rfc-editor.org/rfc/rfc8656.html#section-1)

The descriptor must not contain the shared TURN secret or a reusable static password. It may contain the temporary credential only if it is recipient-scoped, expires with the route, and cannot be fetched by `/config`; preferred design is each browser retrieves its own local-gateway credential from the verified local backend using the route-session capability.

### 5. Native-host ICE comparison

| Variant | Eligibility | Required experiment | Decision |
|---------|-------------|---------------------|----------|
| Native FIPS host ICE | Linux only; browser process and FIPS daemon share the namespace; browser gathers the exact FIPS host IPv6 | Assert `ip addr` from the browser namespace, inspect gathered host candidates, transfer bytes between two real browser processes, and prove selected host/host pair plus both FIPS counter deltas | Keep as an optional direct optimization only if all proof succeeds. No Coturn credential/certificate stack needed. |
| Per-node FIPS-backed Coturn | Current Docker/macOS case and all hosts where browser cannot own `fips0` | Run two gateways as above; issue short-lived credentials; force `iceTransportPolicy: "relay"`; require `relay/relay`, expected endpoint URLs, payload hash, no fallback, and FIPS byte counters | Required v0.18.0 path. Robust against browser/container namespace separation. |

Do not attempt to solve namespace separation by publishing the container's raw FIPS IPv6, adding it to Nostr, or configuring Docker bridge IPv6. Docker bridge networking gives containers their own bridge addresses and publishes ports through host addresses; it is distinct from the FIPS TUN and does not expose container-only interfaces to host browsers. [Docker bridge networking](https://docs.docker.com/engine/network/drivers/bridge/)

## Installation

No npm installation is recommended. Keep the existing Express, browser WebRTC, Playwright, and Node crypto stack.

```bash
# Pin after resolving this official upstream tag to an immutable image digest.
docker pull coturn/coturn:4.17.2-r0

# Existing MeshDrop generic proof; preserve it as the baseline.
npm run test:turn-relay

# New v0.18.0 target (to add): two nodes, two browsers, two FIPS gateways.
npm run test:fips-webrtc-relay
```

The new smoke should run on Linux Docker. It must bring up two MeshDrop/FIPS nodes, two Coturn gateways, a bounded UDP relay range, trusted certificate fixtures, and two browser contexts. Capture `fips0` and daemon forwarded-byte counters before/after **each transfer direction**. Assert:

- the normal encrypted Nostr route response carries a verified FIPS identity and short-lived route-session reference;
- both browsers use `iceTransportPolicy: "relay"` with no default public STUN server retained;
- selected local and remote candidates are both `relay`, and their stats URL/endpoint equals the route-approved gateway;
- the transferred file hashes match in A→B and B→A;
- `fallback === false`; direct host/srflx/prflx candidates cannot complete the transfer; and
- FIPS endpoint and, where applicable, transit counters increase for the exact attempt.

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Per-node Coturn gateways with FIPS `relay-ip` | Native host ICE | Only after the browser and FIPS interface demonstrably share a Linux namespace and runtime proof selects the FIPS host pair. It does not apply to the current container-only `fips0`. |
| Coturn REST secret + Node `crypto` | Coturn static `user=username:password` | Local throwaway generic TURN smoke only. It is unacceptable for a browser-visible FIPS route because it creates a reusable credential. |
| Coturn REST secret + Node `crypto` | OAuth TURN (`credentialType: "oauth"`) | A future central authorization product that truly needs third-party delegated TURN access, issuer keys, token validation, rotation, and revocation. Not needed for two trusted MeshDrop nodes. |
| Separate browser listener and FIPS relay allocation | One public/default Coturn listener+relay address | Only generic Clearnet TURN proof. A public relay candidate without FIPS-bound allocation and counters cannot be labeled FIPS. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Static `FIPS_RELAY_ICE_USERNAME` / `FIPS_RELAY_ICE_CREDENTIAL` in runtime config | `/config` and the encrypted route descriptor currently serialize ICE server fields; a static credential becomes a durable relay-abuse secret. | Server-minted Coturn REST credentials, short TTL, route/session scope. |
| Public STUN/TURN mixed with FIPS route config | A `relay` candidate proves only TURN; it does not prove FIPS, and a default STUN entry allows an accidental direct path unless relay policy replaces the config. | Route-specific gateway config, `iceTransportPolicy: "relay"`, and endpoint/counter evidence. |
| `--relay-device=fips0` as the topology guarantee | Coturn's own reference marks this Linux-only option “NOT RECOMMENDED”; it does not replace explicit relay IP, route validation, or byte evidence. | Explicit `--relay-ip=<verified FIPS IPv6>`, namespace inspection, and topology counters. |
| Nostr-announced FIPS IPv6 as a manually injected ICE candidate | It bypasses normal browser gathering and confuses discovery identity with routability. It cannot make a container-only interface visible to a host browser. | Encrypted descriptor validation, then normal browser TURN allocation and ICE signaling. |
| Docker `--network host` as a blanket fix | It changes the Linux test process namespace only; it does not make Docker Desktop's VM FIPS interface part of the macOS browser namespace and weakens container isolation. | Explicit per-node gateway path; native ICE only under its strict Linux test. |
| New NPM TURN/STUN server, `wrtc`, Redis, or a custom FIPS TURN protocol | Duplicates Coturn/standards capability and expands attack surface. Redis becomes useful only if multi-instance secret rotation/revocation is actually required. | Coturn plus Node built-in crypto and existing WebRTC/Nostr code. |

## Stack Patterns by Variant

**If the Linux browser owns `fips0`:**

- Run the native-host ICE experiment first with a no-TURN config and candidate evidence.
- Because RFC 8445 only permits host candidates gathered by that browser's ICE agent; success would remove relay cost but must still be transfer/counter-proven.

**If the browser and FIPS daemon differ by Docker/VM/host namespace:**

- Use the per-node Coturn gateway immediately; mount the node FIPS interface into the gateway namespace or run it alongside the daemon.
- Because a container-only address cannot be a browser host candidate; the gateway provides browser reachability while holding FIPS-bound relay state.

**If `turns:` is the only browser-reachable transport:**

- Publish TCP 5349 with a SAN-correct certificate and set `turns:<hostname>:5349?transport=tcp`.
- Because TLS secures listener access; it does not alter the requirement that relay allocations and gateway-to-gateway packets use FIPS.

**If the FIPS gateway cannot allocate on its verified FIPS IPv6 or counters do not move:**

- Mark FIPS WebRTC `unsupported` / `overlay-bridge-unavailable` and retain FIPS discovery/signaling or FIPS HTTP stream as separately named capabilities.
- Because fail-closed is correct; direct WebRTC, server federation, or a green Coturn allocation is not an alternate proof of FIPS WebRTC bytes.

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| `coturn/coturn:4.17.2-r0` | Browser WebRTC `RTCIceServer` password credentials | Use `turn:`/`turns:` URL, username, and credential as specified by W3C WebRTC. Pin the image digest when implementing; tag freshness is not reproducibility. |
| Coturn auth secret | Node built-in `crypto.createHmac("sha1", secret)` | Coturn documents `base64(HMAC(timestamp:username, shared-secret))`. Generate only server-side and use an expiry close to route TTL. |
| Coturn relay address | FIPS daemon `0.4.0` address in gateway namespace | Requires a real IPv6 route/interface and relay port reachability between nodes. A Docker bridge IPv6 subnet is not substitute evidence. |
| Existing Playwright `1.61.1` | Chromium launched by existing relay smoke | Reuse `getStats()` selected candidate pair extraction; add actual endpoint URL/relay protocol and FIPS counter assertions. |

## Sources

- [Coturn 4.17.2 Docker release](https://github.com/coturn/coturn/releases) — current image tag, **MEDIUM** confidence via verified primary upstream release.
- [Coturn upstream turnserver reference](https://raw.githubusercontent.com/coturn/coturn/master/README.turnserver) — listener/relay IP, TLS, NAT mapping, REST-secret format, **MEDIUM** confidence via verified primary upstream documentation.
- [W3C WebRTC specification](https://www.w3.org/TR/webrtc/) — `RTCIceServer`, relay-only candidate policy, candidate type and URL visibility, **MEDIUM** confidence via verified primary specification.
- [RFC 8445](https://www.rfc-editor.org/rfc/rfc8445.html), [RFC 8656](https://www.rfc-editor.org/rfc/rfc8656.html), [RFC 8489](https://www.rfc-editor.org/rfc/rfc8489.html), [RFC 7635](https://www.rfc-editor.org/rfc/rfc7635.html) — ICE, TURN, STUN temporary credentials, OAuth scope, **MEDIUM** confidence via verified primary standards.
- [Docker bridge networking](https://docs.docker.com/engine/network/drivers/bridge/) and [Docker IPv6 networking](https://docs.docker.com/engine/daemon/ipv6/) — namespace/bridge and Linux IPv6 constraints, **MEDIUM** confidence via verified primary Docker documentation.

---
*Stack research for: MeshDrop v0.18.0 FIPS-Native Discovery and WebRTC Transport*
*Researched: 2026-08-13*
