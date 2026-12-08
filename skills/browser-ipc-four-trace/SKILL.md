# Browser / IPC Four-Trace — Trust-Boundary Auditing for Message-Passing Systems

Codified 2026-11-17 from the Mozilla JSActor audit work (L2T1/L2T2
matrices) and extended with the Trezor Connect 10 mapping and S6b
investigation. This is the house method for auditing any boundary
where one component sends messages to another and the receiver acts
on them: browser IPC (JSActors, parent/child processes), extension
messaging, postMessage / BroadcastChannel / popup / iframe flows,
loopback WebSocket bridges, native messaging. It sits under
`rigorous-hunt-method`, whose evidence classes, controls, proof
tiers, and reach/receipt/effect staging (§4b) all apply unchanged.

Core discipline: no verdict on a message handler, listener, or IPC
endpoint until all four traces are complete, each pinned to
file:line evidence quoted from source. A trace that cannot be
completed is recorded as UNRESOLVED with the missing evidence named
— never filled in by analogy to a similar-looking component.

## 1. The four traces — run in order, before any verdict

### Trace 1 — CALLER: who can actually reach this entry point

- Enumerate every principal that can deliver a message to this
  handler: which origins, which processes (content / parent /
  extension / privileged), which windows or frames hold a usable
  reference (opener, parent, sibling frames, embedded iframes).
- Reach is proven from the platform primitive, not assumed from the
  intended design. A listener that "expects" only its own popup may
  in fact be reachable by any window holding a WindowProxy to it.
- Record the exact reach preconditions (a reference, a shared
  channel name, a port, same-origin status) — they define the
  attacker model for every later stage.

### Trace 2 — PRINCIPAL: whose identity and authority the code acts with

- Identify the principal the receiving code acts as, and whose
  identity it attributes the message to.
- Separate ATTESTED identity (set by the platform and unforgeable
  by the sender: `event.origin`, `event.source`, the process a
  message arrived from) from CLAIMED identity (any field inside the
  payload: a manifest, an app name, an origin string in the body).
  They are different evidence classes and never interchangeable.
- Trace where the attributed identity is stored (a ref, session
  state, a persisted grant) and what overwrites it. A mutable,
  last-writer-wins identity slot with no binding to the window or
  process that opened the session is a finding-shaped fact — record
  it precisely, develop it only through the staging in §3.

### Trace 3 — LIFECYCLE: when the handler exists, and what survives transitions

- Map registration and teardown: when the listener is added, whether
  it is ever removed, and what happens across navigation, tab close,
  popup close, permission revoke, mount/unmount, and reconnect.
- State that survives a transition is part of the boundary: a
  handshake listener that is never removed accepts a second
  handshake; a grant keyed on a value captured before a transition
  may be read under different assumptions after it.
- Compare phases explicitly. Behaviour proven in the mounted/app
  phase says nothing about the bootstrap phase (and vice versa):
  guards, displacement branches, and validation that exist in one
  phase may be entirely absent in the other. Verdicts are per-phase.

### Trace 4 — PARENT-SIDE VALIDATION: what the receiver checks before trusting

- Quote, from source, every check the receiving/parent side performs
  before acting: origin comparison, channel-name match, source
  identity, message shape, capability or permission lookup.
- Note what each check actually proves. A channel-name string match
  is correlation, not authentication — channel names are typically
  well-known constants. A shape check on a claimed identity field
  validates syntax, not truth.
- Absence is a result: if a leg has no validation, write "no check
  found at file:line" after a genuine search — never soften it to
  "appears unchecked".

## 2. The activation guard

- Off-by-default is NOT automatically safe. A feature, listener, or
  endpoint that ships disabled still gets all four traces.
- Trace the activation path end to end and name WHO can activate
  it: the user, a web page, another component, a remote config, a
  default that flips at a version boundary. An attacker-reachable
  activation path makes the "disabled" state irrelevant.
- Record the activation evidence with the same file:line discipline
  as the traces themselves.

## 3. Message-passing staging — send, receive, use

For postMessage / BroadcastChannel / popup / iframe flows, apply the
house staging (`rigorous-hunt-method` §4b) without compression:

- Stage 1 — SEND: the attacker context can emit the message.
- Stage 2 — RECEIVE: the victim component actually takes delivery
  (channel scoping, relay gates, and attestation overwrites all
  live between stages 1 and 2; a relay that overwrites a payload
  field with the attested value structurally blocks forgery at
  this stage — prove it, don't assume it).
- Stage 3 — USE: a downstream decision consumes the attacker-chosen
  value. Distinguish three depths and record which one was reached:
  the value is (a) overwritten in memory, (b) used to IDENTIFY the
  session, (c) used to AUTHORIZE an action. Only (c), or (b) where
  identification feeds authorization, supports an impact claim.
- Every variant is recorded per stage against a working legitimate
  baseline (positive control), one variable changed at a time.
  Displacement is not takeover: if the demonstrated effect is that
  the victim tears down its own session, that is a denial-of-service
  class observation — check whether the program even accepts that
  class before developing it.

## 4. Process identity — loopback bridges and native messaging

- On loopback WebSocket / native-messaging boundaries there may be
  no origin and no credential at all: caller identity is OS process
  attribution of the connection (local port -> PID -> executable
  path). Trace how attribution is implemented and what an
  unattributable caller is labelled.
- Platform differences are hypotheses, not verdicts. If one OS
  rejects unattributable callers and another tolerates them (e.g.
  an `UNKNOWN_PROCESS` label), the security question is CONSUMPTION:
  trace whether that label is mere metadata or actually feeds an
  authorization decision, and whether a realistic untrusted caller
  can reach the tolerated state.
- Controls are mandatory and ordered: positive control (the genuine
  client process is attributed and accepted), negative control (an
  unknown process is handled as the source says it should be), then
  the platform-specific case. Tolerance != bypass until a restricted
  capability is demonstrably obtained.

## 5. Corpus screen — per boundary, before development

- Each boundary is screened separately against the published family
  (prior findings, hardening PRs, resolved lists), item by item at
  mechanism level. A boundary that re-implements a fixed mechanism
  is struck before any testing, however new its component names are.
- Display/identity legs deserve special suspicion: caller-declared
  names and icons shown in a consent prompt are the classic
  misrepresentation family in new clothes unless the binding
  mechanism itself is new.

## Worked precedents

- Mozilla JSActor L2T1/L2T2: full four-trace matrices over inert
  local Nightly PoCs; verdicts issued per trace, and symptom
  resemblance between actors was never treated as shared root cause.
- Trezor Connect 10 mapping (16 Nov 2026): three boundaries
  (loopback WebSocket, popup bootstrap, permission-prompt origin
  binding) screened against the whole Connect corpus incl. the
  Apr 2026 hardening PR; the caller-declared appName/appIcon display
  leg was struck pre-hunt as the v9 popup-takeover family.
- S6b (16 Nov 2026): bootstrap-phase co-forwarding tested in three
  deterministic orderings with per-stage records — co-registration,
  origin replacement, and downstream consumption each proven
  separately at harness level (Tier B); post-mount displacement
  (S3/S4) was explicitly NOT generalised to the pre-mount phase.
