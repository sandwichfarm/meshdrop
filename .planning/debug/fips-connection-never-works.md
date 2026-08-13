---
status: diagnosed
trigger: "Find causes behind why I can never get a FIPS connection to work. The docker image is runnig now. Use logs, look through business logic, exhaust all execution paths and gather all potential causes, and produce an action plan."
created: 2026-08-13T17:51:25Z
updated: 2026-08-13T18:34:00Z
---

## Current Focus
<!-- OVERWRITE on each update - reflects NOW -->

hypothesis: Confirmed: the active overlay peers are not reachable MeshDrop FIPS HTTP servers; server-federation Nostr announcement/subscription is suppressed by its private-WOT configuration; the normal client Nostr route has no FIPS IPv6 identity; and no FIPS ICE bridge is configured. These independent gates fully explain why the current deployment cannot produce the requested two-node FIPS connection or WebRTC-over-FIPS proof.
test: Completed live Docker/log/HTTP/runtime-config inspection, complete FIPS/Nostr/ICE path tracing, direct host-versus-container route checks, focused test execution, and standards review.
expecting: Diagnosis only; no production mutation is authorized.
next_action: Provision two real MeshDrop FIPS nodes, decide whether normal Nostr route descriptors must carry verified FIPS identity, deploy a FIPS-reachable TURN/TURNS bridge, then run the two-browser route proof in the action plan.

## Symptoms
<!-- Written during gathering, then IMMUTABLE -->

expected: A usable FIPS connection should be established through the running Docker deployment when FIPS is enabled and selected.
actual: The operator reports that a FIPS connection has never worked.
errors: No error text supplied; inspect current Docker, server, FIPS daemon, and client-facing logs.
reproduction: Use the currently running Docker image and exercise the available FIPS status, discovery, negotiation, and transfer paths.
started: Reported as never having worked; exact first version and last-known-good state are unknown.

## Eliminated
<!-- APPEND only - prevents re-investigating -->

- hypothesis: The FIPS daemon is disabled, unhealthy, or its control socket is unavailable.
  evidence: Container is healthy; startup logs show FIPS 0.4.0 running with UDP, TCP, TUN, and control socket; GET /fips/status reports available=true with two connected peers.
  timestamp: 2026-08-13T18:03:23Z

- hypothesis: The Docker image differs from the inspected source and is hiding a stale-runtime defect.
  evidence: SHA-256 hashes for relevant FIPS federation, control, stream, Nostr, and browser route files match the running image and task worktree.
  timestamp: 2026-08-13T18:03:23Z

## Evidence
<!-- APPEND only - facts discovered -->

- timestamp: 2026-08-13T18:00:00Z
  checked: Debug knowledge-base semantic recall
  found: MemPalace CLI is unavailable and .planning/debug/knowledge-base.md does not exist, so there is no prior-resolution candidate.
  implication: Investigation proceeds from live runtime evidence; keyword fallback has no corpus to query.

- timestamp: 2026-08-13T18:00:00Z
  checked: Initial Docker topology
  found: Container meshdrop (3bc2373ad8fb) is healthy and publishes web 3000/tcp, signaling 60611/udp, FIPS UDP 12121->2121, and FIPS TCP 18443->8443.
  implication: The runtime exposes FIPS ports, but a published port alone does not prove a daemon is listening or that a peer exists.

- timestamp: 2026-08-13T18:00:00Z
  checked: SBFL precondition
  found: No concrete failing FIPS test has been identified yet, so no passing/failing per-test coverage spectrum exists.
  implication: SBFL is skipped pending a deterministic failing test; live observability is the first route.

- timestamp: 2026-08-13T18:01:00Z
  checked: Running FIPS daemon and HTTP status route
  found: Container logs show FIPS 0.4.0 running with UDP 0.0.0.0:2121, TCP 0.0.0.0:8443, and control socket /run/fips/control.sock; GET /fips/status returns enabled=true, available=true, streamTransfer.available=true, and two connected outbound UDP peers.
  implication: The claim that no FIPS connection can ever work is refuted at the daemon/overlay level for this runtime. The remaining symptom must concern MeshDrop discovery, peer selection, or application transfer behavior.

- timestamp: 2026-08-13T18:01:00Z
  checked: Live federation configuration and startup logs
  found: FIPS is enabled but room and publicUrl are empty. Nostr has a relay but trusted recipient pubkeys are empty and discoveryMode is wot; logs state "fips nostr announce skipped no-client-trusted-or-public-discovery" and "nostr discovery subscription skipped no-client-trusted-or-public-discovery".
  implication: This runtime cannot announce or subscribe for remote MeshDrop FIPS servers through its configured Nostr path unless another configuration path supplies trusted peers or public discovery.

- timestamp: 2026-08-13T18:01:00Z
  checked: Runtime topology and published ports
  found: The only running MeshDrop container mounts fips.yaml read-only, is healthy, and maps host UDP 12121 to container 2121 plus host TCP 18443 to container 8443. The FIPS daemon itself has active external UDP peers.
  implication: Port publication and daemon startup are not sufficient proof of the application workflow, but no listener absence or single-container-only failure is established.

- timestamp: 2026-08-13T18:03:00Z
  checked: FIPS server-side execution path via code graph
  found: FederationFipsTransport derives the local FIPS base URL and logs each daemon peer as a route candidate; its discoverPeerAddress implementation does not promote that peer to a MeshDrop HTTP server. _discoverHttpServer and _receiveFipsNostrFederationEvents are the paths that require _verifyFipsRoute. Verification requires advertised npub and FIPS IPv6, identical base URL host, a locally active daemon peer matching the route, successful remote GET /fips/status, matching remote identity, and available remote stream transfer.
  implication: A connected daemon peer is not MeshDrop server discovery. Current server-to-server discovery depends on a verified FIPS federation descriptor; all subsequent gates fail closed.

- timestamp: 2026-08-13T18:04:00Z
  checked: Additional operator context (treated as scope evidence)
  found: Desired behavior is two MeshDrop nodes attached to FIPS, with FIPS addresses carried by normal WebRTC announcements and WebRTC over FIPS considered only if technically feasible. Current code graph contains a separate _receiveFipsNostrFederationEvents path and FederationFipsTransport.
  implication: The investigation must compare normal signaling events with the dedicated FIPS event before deciding whether the implementation matches the desired discovery design; a two-MeshDrop-node runtime proof is still absent.

- timestamp: 2026-08-13T18:05:00Z
  checked: Existing FIPS mesh and stream proofs plus route-reachability design note
  found: The repository's mesh smoke creates multiple FIPS-enabled MeshDrop containers and proves HTTP FIPS stream bytes between their FIPS IPv6 addresses; it explicitly reports webrtc=false and instanceRelay=true. The documented route guard was introduced because raw FIPS base URLs are not browser-routable by default; recipient download is proxied through the local backend.
  implication: Existing proof establishes server-to-server HTTP over FIPS, not WebRTC-over-FIPS. It also demonstrates that two FIPS mesh peers must be actual MeshDrop HTTP endpoints, not merely daemon mesh neighbors.

- timestamp: 2026-08-13T18:09:00Z
  checked: Read-only FIPS IPv6 HTTP probes from inside the running container
  found: Connected peer two (fda2:3598:d91f:ceab:9591:1890:3acd:4507) refuses TCP/3000 for both /fips/status and /.well-known/meshdrop-federation; connected peer one (fd68:9863:d40b:c5ec:4756:339f:39c0:aa1c) times out on both within 3 seconds.
  implication: Neither active overlay peer is a currently usable MeshDrop FIPS server route. The required second FIPS-attached MeshDrop endpoint is absent from the observable deployment.

- timestamp: 2026-08-13T18:09:00Z
  checked: Live image/source provenance
  found: SHA-256 values match for FIPS federation, Nostr federation, FIPS stream, server entry, and browser FIPS/Nostr/network files between meshdrop:local and task worktree commit 24c26b4c8e08e677c8728ae563deff0111c0b99f.
  implication: The diagnosis is not confounded by a stale running image.

- timestamp: 2026-08-13T18:10:00Z
  checked: Live runtime FIPS relay-ICE capability
  found: Startup/config logs expose fips.relayIce.supported=false with unavailableReason=fips-relay-ice-not-configured. The code blocks overlay route selection with overlay-bridge-unavailable when direct Clearnet is excluded and no FIPS ICE bridge descriptor exists.
  implication: Direct browser WebRTC cannot be truthfully treated as FIPS byte transport in this deployment; it needs a route-scoped TURN/TURNS bridge reachable through FIPS, or must remain signaling-only/fail closed.

- timestamp: 2026-08-13T18:12:00Z
  checked: Normal Nostr WOT route descriptor path versus dedicated FIPS federation path
  found: FipsDiscoveryController.routeDescriptorFor returns only routeType=fips, Nostr pairwise/public rooms, peerPubkey, and optional iceBridge. NostrMesh encrypts that descriptor in route-response and then joins its rooms. By contrast, FederationNostrDiscovery.announceFips emits the separate federation event carrying baseUrl, fipsNpub, and fipsIpv6; MeshFederation verifies that identity before accepting the server.
  implication: The current code does not embed FIPS IPv6 in the normal WebRTC/Nostr announcement requested by the operator. It has two distinct mechanisms: client WOT signaling route metadata and server-to-server FIPS HTTP federation identity.

- timestamp: 2026-08-13T18:13:00Z
  checked: ICE bridge smoke and focused protocol tests
  found: npm run test:instance-ice-bridge proves its FIPS fixture creates a relay-only RTC config using an instance TURN URL, then fails in the Pollen fixture because its test identity uses non-hex p characters and is rejected as anonymous. The first focused run also stopped when the fresh task worktree had no installed dependencies.
  implication: The FIPS bridge configuration logic is exercised up to RTC creation, but the smoke suite is not green and cannot be used as complete regression proof. The Pollen harness defect does not change the live FIPS diagnosis.

- timestamp: 2026-08-13T18:31:00Z
  checked: Focused tests after npm ci
  found: 79 FIPS control/discovery/stream, Nostr identity/discovery/route, relay ICE config, and runtime capability tests pass. npm run test:instance-ice-bridge still fails at the Pollen fixture with `missing-nostr-identity` because its peer id is 64 non-hex `p` characters; its preceding FIPS fixture selects `instance-ice-bridge` and creates the RTC offer.
  implication: Missing task dependencies are eliminated as a test blocker. The remaining smoke failure is a deterministic fixture bug, while the focused business-logic suite is green.

- timestamp: 2026-08-13T18:34:00Z
  checked: Secondary live log and configuration gates
  found: FIPS peer `three` repeatedly times out on TCP `66.92.204.38:8443`, while peers `one` and `two` remain connected over UDP. The server-side Nostr relay socket logged a close for `wss://bucket.coracle.social`. `/config` reports admin disabled and `serverSettings.actions.fipsPeers=false`; the container reads peers from the bind-mounted `/etc/fips/fips.yaml`.
  implication: A node configured only with the failing TCP peer could never join, relay closure can independently block announcement delivery after discovery scope is repaired, and this deployment cannot repair peer configuration through the signed admin UI. None explains away the primary result that the two currently connected daemon peers are not MeshDrop endpoints.

- timestamp: 2026-08-13T18:03:00Z
  checked: Host/browser-network surface versus container FIPS interface
  found: macOS has no fips0 interface. The FIPS IPv6 prefix is routed through host utun0, while fips0 and its traffic counters exist only inside the Docker container. Docker runtime has no FIPS_RELAY_ICE_*, FIPS_INSTANCE_ICE_BRIDGE_*, FIPS_INSTANCE_RELAY_ICE_*, or TURN_* setting.
  implication: A browser on the host cannot be assumed to reach the container FIPS mesh simply because the daemon can. Raw FIPS IPv6 host candidates would use the host's unrelated fd00::/8 route, so the missing relay/bridge is an active topology gap.

- timestamp: 2026-08-13T18:03:00Z
  checked: WebRTC/ICE standards and project route contract
  found: W3C WebRTC specifies that relay policy uses only TURN-style relay candidates; ICE host candidates are taken from the agent's own interfaces, not a container-only TUN device. Project documentation requires a FIPS-backed TURN/TURNS bridge plus selected-pair and FIPS-topology byte proof before calling a route WebRTC over FIPS.
  implication: Nostr/FIPS discovery or signaling cannot prove an FIPS WebRTC data path. The deployment needs a browser-reachable FIPS bridge endpoint, not merely an advertised FIPS IPv6 address.

## Resolution
<!-- OVERWRITE as understanding evolves -->

root_cause: >
  The running deployment is not provisioned for the requested connection: its two live FIPS daemon peers are not reachable MeshDrop HTTP nodes (one refuses port 3000; one times out), and MeshDrop has zero registered remote FIPS servers. Server-side Nostr FIPS federation is also suppressed because this WOT configuration has no trusted client recipient or public-discovery scope. Separately, normal browser Nostr route responses do not carry FIPS npub/IPv6 identity (only routeType, rooms, peerPubkey, and optional iceBridge), while the FIPS identity lives in a dedicated server-federation event. Finally, no FIPS TURN/TURNS ICE bridge is configured; with Clearnet excluded, the client correctly fails closed with overlay-bridge-unavailable, and with Clearnet allowed any RTC path would use ordinary STUN/direct candidates rather than prove FIPS bytes.
fix: >
  Diagnosis only. Follow the prioritized action plan below; do not treat FIPS daemon peerCount as MeshDrop peer discovery or FIPS WebRTC proof.
verification: >
  Live daemon status: enabled/available with two overlay peers; live FIPS IPv6 GET probes: peer two ECONNREFUSED on 3000 and peer one timeout; logs: fips Nostr announcement and subscription skipped for no-client-trusted-or-public-discovery; runtime FIPS relay ICE: unsupported/fips-relay-ice-not-configured; host has no fips0 while the container does; live image hashes equal source. After npm ci, 79 focused FIPS/Nostr/relay/runtime tests pass. npm run test:instance-ice-bridge exercises FIPS relay-only setup then fails in its invalid non-hex Pollen fixture.
files_changed: [".planning/debug/fips-connection-never-works.md"]

## FIPS Execution Paths and Failure Gates

| Path | Gates | Current state |
| --- | --- | --- |
| FIPS daemon/control | Container must expose TUN/NET_ADMIN, daemon must start, control socket must answer, and peer must be active. | **Pass.** FIPS runs, control status is available, and two UDP peers are connected. |
| FIPS bootstrap/configuration | At least one configured transport/address must be reachable; configuration must be editable through the mounted file or enabled signed admin route. | **Partial.** UDP peers `one` and `two` connect, but TCP peer `three` times out. Signed peer administration is disabled, so changes require the mounted `fips.yaml` and restart. |
| Bootstrap peer -> MeshDrop server federation | Connected daemon peer must separately advertise a MeshDrop HTTP FIPS descriptor; its `/fips/status` identity and stream capability must match; a verified FIPS federation descriptor must register it. | **Fail.** Peer two refuses 3000; peer one times out; `remoteServers` is empty. `discoverPeerAddress` only logs candidates, so daemon peers are not auto-promoted. |
| Server-side FIPS Nostr federation | Local FIPS identity/base URL; Nostr scope from trusted client recipient or opt-in public discovery; remote FIPS-federation event with base URL, npub, and IPv6; all route checks must pass. | **Fail.** Logs show announcement/subscription skipped for `no-client-trusted-or-public-discovery`; no remote server is discovered. |
| Nostr relay delivery | Configured relay must stay connected, accept the signed event, and replay it to the matching subscription. | **Unproven/unstable.** The server-side `bucket.coracle.social` socket logged a close. No publish acceptance or second-node readback exists. |
| Browser private-WOT FIPS signaling | Both browsers need Nostr identities/trust, FIPS controls active/available, encrypted route request/response, matching private room joins, and authenticated peer identity. | **Not exercised live.** The descriptor carries route metadata, not FIPS IPv6 identity. This is independent from server federation. |
| Browser RTC with Clearnet allowed | Normal signaling plus successful ICE candidate pair. Default runtime config is public STUN. | **Potential only.** It can form ordinary WebRTC but is not FIPS-byte proof. |
| Browser RTC with Clearnet excluded / FIPS selected | Prior browser-WOT gates plus route-scoped or global FIPS TURN/TURNS bridge, relay-only RTC config, and a FIPS-constrained selected candidate pair. | **Fail.** No bridge config is present; client produces `overlay-bridge-unavailable`. |
| FIPS stream / instance relay | Sender and recipient MeshDrop FIPS endpoints, live FIPS status, encrypted descriptor, valid id/token/hash/TTL, and local backend proxy to the remote FIPS IPv6 endpoint. | **Not runnable against current peers.** Unit/Docker topology proof exists, but current FIPS peers are not MeshDrop HTTP nodes. |

## WebRTC-over-FIPS Feasibility Verdict

**Technically possible, but not in the current Docker/browser topology.** ICE can gather a host candidate from a logical VPN/tunnel interface when that interface is visible to the browser host. Here, `fips0` exists only inside the MeshDrop container, so the macOS browser cannot gather the container's FIPS IPv6 as its own host candidate. Advertising that IPv6 through Nostr would solve identity/discovery, but would not make the address routable or turn it into an ICE candidate.

The alternative is TURN/TURNS. The browser can use a relay candidate supplied by a FIPS-aware bridge, but MeshDrop may call the result WebRTC-over-FIPS only when runtime proof shows the selected relay path traverses FIPS. A normal public TURN service, or a successful WebRTC session using the default public STUN configuration, is Clearnet transport regardless of how signaling or peer discovery happened. See [RFC 8445 candidate gathering](https://www.rfc-editor.org/rfc/rfc8445.html#section-5.1.1) and the [WebRTC `iceTransportPolicy` contract](https://www.w3.org/TR/webrtc/#dom-rtcicetransportpolicy).

## Prioritized Action Plan

1. **Provision a second real MeshDrop FIPS node.** Give both nodes stable FIPS identities, attach them to the same FIPS mesh, and prove from each container: remote `/fips/status`, `/.well-known/meshdrop-federation`, identity equality, and `fips0` byte-counter increase. Do not use generic public FIPS bootstrap peers as MeshDrop endpoints.
2. **Choose and implement the discovery contract.** The stated requirement is the normal Nostr/WebRTC announcement flow carrying FIPS identity. Extend the encrypted WOT FIPS route descriptor with `fipsNpub` and `fipsIpv6`, validate it against local daemon peer state and remote status, and add a regression that proves this normal-route path works without relying on the separate `fips-federation` event. Keep the public presence event minimal; do not leak FIPS identity before the trusted, encrypted route exchange. If the two mechanisms intentionally remain separate, document that distinction and remove the expectation that normal announcements carry addresses.
3. **Make FIPS server discovery usable.** Supply trusted WOT recipients through signed-in test clients or explicitly opt into public discovery for a controlled test. Verify the log changes from the current skip reason to publish/subscribe, confirm the relay socket remains open and accepts the event, read the event back on the second node, then assert a nonzero `remoteServers` entry only after all FIPS route checks pass.
4. **Deploy a real FIPS ICE bridge.** Configure `FIPS_INSTANCE_ICE_BRIDGE_*` or `FIPS_RELAY_ICE_*` with TURN/TURNS URLs, credentials, and topology evidence. The relay must be browser-reachable and forward the selected relay path through FIPS; a raw FIPS IPv6 reachable only inside Docker is insufficient. Fix the host/client routing or add an explicit native/gateway bridge before advertising direct FIPS candidates.
5. **Prove WebRTC bytes, not signaling.** Use two browsers with Clearnet excluded and FIPS selected. Require `iceTransportPolicy: "relay"`, selected local/remote candidate types `relay`, relay endpoint matching the FIPS bridge, payload hash match, no fallback, and FIPS `fips0`/relay topology counters increasing. Until then label FIPS as signaling-only or FIPS HTTP stream, never WebRTC-over-FIPS.
6. **Repair the validation surface.** Fix the invalid non-hex Pollen fixture in `scripts/instance-ice-bridge-smoke.mjs`, then rerun the bridge smoke. Add a runtime two-browser FIPS bridge smoke; the current bridge smoke reports `provenTransfer=false` by design. The 79 focused business-logic tests already pass after a clean `npm ci`.
