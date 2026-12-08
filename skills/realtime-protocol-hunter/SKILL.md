---
name: realtime-protocol-hunter
description: "Hunt realtime/binary protocol trust boundaries: WebSocket (CSWSH, per-message auth gaps, socket.io namespace/room authz, signed-frame replay) and gRPC (reflection enumeration, unauthenticated RPCs, identity-metadata spoofing, transcoder surfaces). Use when a target exposes ws/wss endpoints, socket.io/SignalR/Phoenix channels, realtime features (chat, dashboards, trading, notifications), or gRPC ports/services (50051, h2 ALPN, grpc-status trailers)."
---

# Realtime Protocol Hunting — WebSocket & gRPC

Both protocols share one failure family: the connection/handshake is
authenticated once (or at an edge), then individual messages/methods are
trusted. Hunt the gap between connection-level trust and message-level
authorization.

## Part 1 — WebSocket

Discovery: grep JS bundles for `new WebSocket`, `io(`, `socket.io`,
`signalr`, `/cable`, `wss?://`; crawl URLs for `socket|ws|stream|live|
chat|events|notifications`; probe the handshake (101 = upgrade supported);
socket.io polling handshake `GET /socket.io/?EIO=4&transport=polling`
leaks version + session id — fingerprint the version, then check that
release's advisories.

### CSWSH — three conditions, all required
(a) handshake authenticates via an **ambient credential** (cookie the
browser sends automatically), (b) **no unpredictable per-connection
token** in the handshake (URL, sub-protocol, or first frame), (c) server
**does not enforce Origin**. Missing any one breaks the attack.

False-positive killers:
- A `101` from `Origin: https://evil.com` is NOT a finding — servers
  accept the upgrade then send nothing, or close on the first
  authenticated frame. Treat 101 as "candidate" only.
- Confirmation = attacker-origin page, opened while a SEPARATE victim
  account is logged in, actually **receives the victim's data** (plant a
  unique marker / distinct PII in account B) or sends a privileged frame
  with effect. Exfil the received payload to an OOB listener so receipt
  is recorded out-of-band — that log is the impact proof.

### Per-message authorization
Handshake auth ≠ frame auth. From a no-cookie socket and from a low-priv
socket, send privileged frames (`getUserData` for another id,
`deleteUser`, `getSecretConfig`, admin actions). The action must produce
a real effect — state change visible via a second channel, or secret
data returned. A frame that is accepted and silently ignored is not a
finding.

### socket.io namespaces / rooms
Connect to privileged namespaces and join other users' rooms without a
permission check; cross-tenant realtime exfil is the impact. Check
whether room membership is authorized per-join or inherited from the
initial connection's claims.

### Signed-frame replay
If frames carry signatures: replay after the expiry window (clock/
validation gap), and replay account A's signed frame inside account B's
session — acceptance means the signature is not bound to user/session.

### Handshake as attack surface
`Sec-WebSocket-Extensions` / header-count parser bugs are a real class
(CVE-2020-7662 websocket-extensions ReDoS; CVE-2024-37890 ws DoS) —
version-gated leads only; DoS confirmation follows the program's rules,
never volume without authorization.

## Part 2 — gRPC

### Fingerprint & enumerate
- Ports: 50051/50052 native, 443/8443 (TLS + ALPN `h2`), 9090/8080 h2c,
  6565, 9000. ALPN must negotiate `h2` — gRPC cannot run on HTTP/1.1.
- Signal: HTTP/2 POST with `content-type: application/grpc` to a bogus
  path returns a `grpc-status` trailer — `12` (UNIMPLEMENTED) even on a
  wrong path is a strong gRPC signal (transport confirmation, not a
  finding). Probe `grpc.health.v1.Health/Check` too.
- Reflection: `grpcurl list` / `describe` against
  `grpc.reflection.v1alpha` / `v1` ServerReflection. Dump the catalog;
  grep `admin|internal|debug|secret|impersonate|exec|migrate|reset|delete`.
- Reflection off ≠ boundary: rebuild descriptors from leaked `.proto`
  files and drive with `grpcurl -protoset`. Proto sources leak via proxy
  paths (`proto`, `api/proto`, `swagger.json`, `descriptor.pb`) and
  public code search in the target org. A proto leak alone is Low — its
  value is unlocking the calls below.

### Call discipline — read the trailer, not the byte count
`OK (0)` + populated response = executed · `Unauthenticated (16)` /
`PermissionDenied (7)` = authz enforced, NOT a finding ·
`Unimplemented (12)` = wrong path · `InvalidArgument (3)` = input was
parsed — the method is callable, fix the payload and retry.
- Baseline: sensitive method with NO auth metadata
  (`AdminService/ListUsers` with `{}`).
- IDOR: iterate enumerable ids (`user_id` 1, 2, 3, 100, 1000…) on read
  methods; prove cross-user data, not just OK status.

### Trust-boundary bypass — three vectors
1. Forged bearer metadata, incl. alg=none JWT (`{"alg":"none"}`,
   `{"role":"admin","sub":"1"}`, empty signature).
2. **Identity-metadata spoofing (the crown jewel):** backends that
   authenticate at Envoy/edge then trust proxy-injected identity
   metadata. Test every name: `x-user-id`, `x-authenticated-user`,
   `x-tenant-id`, `x-internal-request: true`, `x-forwarded-for:
   127.0.0.1`, `x-envoy-internal: true`,
   `grpc-internal-encoding-request: true`. Confirmation requires BOTH:
   it works direct to the backend port AND the public proxy forwards the
   spoofed header unstripped — otherwise it is only a bypassed-port
   artifact.
3. Binary-metadata smuggling: keys ending `-bin` are base64-decoded
   server-side; text-only auth middleware misses them
   (`auth-token-bin: <base64>`).

### Transcoders are the realistic external surface
Envoy `grpc_web`/`grpc_json_transcoder`, grpc-gateway, and Connect often
forward to the SAME backend as the internal plane: grpc-gateway annotated
routes (`POST /v1/admin/users:list`) and the default unannotated route
(`POST /<pkg.Service>/<Method>` with JSON); gRPC-Web frames (1-byte flag
+ 4-byte BE length + protobuf; `content-type: application/grpc-web+proto`
+ `x-grpc-web: 1`; `+json` variant takes plain JSON); Connect (plain JSON
POST + `connect-protocol-version: 1`). Confirm each transcoded route as
an unauthenticated/low-priv caller, not from inside the mesh.

### Validation gates
1. `grpc-status` must be `0` — re-run with `grpcurl -v` and read trailers
   explicitly; a non-empty body can still be an error frame.
2. Reflection/health reachability alone is info disclosure (Low/Medium);
   vendors ship reflection by design. The finding is the sensitive
   service you can then CALL without auth.
3. Distinguish "no auth" from "auth not required for this method"
   (health, public catalogs are legitimately anonymous): prove an
   authenticated-vs-unauthenticated state delta — another tenant's
   private data, or a mutating admin RPC whose side-effect you re-read.
4. State the external reachability path explicitly (exposed port, SSRF
   egress, proxy passthrough); metadata spoofing needs the public-proxy
   forwarding proof.
5. URL/host-taking RPCs (webhook, import, render) are SSRF candidates:
   unique-subdomain OOB DNS+HTTP interaction or it didn't happen.

### HTTP/2 Rapid Reset (CVE-2023-44487) — version-gate only
Preferred proof is version-matching, never flooding without explicit
written authorization: mitigated in nghttp2 ≥ 1.57.0, Envoy ≥ 1.27.1,
grpc-go ≥ 1.56.3/1.57.1/1.58.3. "Server got slower" is not proof.
Benchmark tools (h2load/ghz) have no rapid-reset mode and cannot test it.

Severity anchors: unauthenticated sensitive/admin RPC with proven
side-effect Critical · proxy-forwarded metadata spoofing (cross-tenant
impersonation) Critical · IDOR/mass PII via enumerable RPC High ·
internal service externally reachable High · plaintext h2c leaking bearer
metadata High · reflection exposing a non-public catalog Medium ·
proto leak with no callable sensitive method Low.

---
*Provenance: patterns distilled 2026-11-18 from the public
Claude-BugHunter bundle (elementalsouls, MIT — built from disclosed
reports and PortSwigger research), rewritten in house method.
Unverified against a live target at adoption; validate on first use.*
