---
name: quote-order-binding-hunter
description: Use when testing bridge / swap / intent APIs (Relay, Across, LI.FI, deBridge, aggregators, solver networks) for commitment-binding flaws — the gap between what a user's signature actually commits, what the server commits into the order, and what the executing transaction actually transfers. Covers the binding map (signed vs committed vs asserted vs executed), field-mutation matrices between quote and execution, zero/sentinel address handling, omitted-field defaults that disagree across layers, fee-recipient validation gaps, and non-EVM leg bindings (memo/tag/OP_RETURN). Trigger on "binding", "orderId doesn't cover", "quote API", "bridge API testing", "intent API", "recipient substitution", "permit coverage", "what does the signature bind".
---

# Quote / Order Binding Hunting (bridge & swap APIs)

House skill, codified 2026-11-16 from our own verified field work on
the Relay Protocol hunt (`~/workspace/relay-hunt/V1-RESULTS.md`,
`V2-RESULTS.md`, `~/workspace/relay-prepass/RECON.md`) — three of the
four Relay reports filed that day (RELAY-1/2/3) came out of this
method, and the fourth (a contract candidate) was found by applying
the same "what does the nonce actually commit" question on-chain.

The class in one sentence: an intent system converts a user's intent
into a committed order and then into an executing transaction, and
**every field that is asserted by one layer but not committed by
another is a place where value can be re-pointed**. Authorization
testing asks "can account B touch account A's thing"; binding
testing asks "does the thing that executes still say what the user
agreed to" — a different question, with different bugs.

## The three layers (draw this map before probing)

For the target's order/intent object, enumerate **every field** and
record which layer owns it:

1. **Signed** — covered by a user/solver signature (permit,
   orderSignature, EIP-712 struct). What exactly does the signed
   payload contain? Read the struct, not the docs' summary of it.
2. **Committed** — inside the hash-committed artefact the settler
   enforces (Relay: `protocol.v2.orderData`; the deposit-step
   calldata commits to its `orderId`).
3. **Asserted** — present only in an unsigned request body, a server
   record, or a status view. The link between layers is often here:
   Relay's permit flow ties a signature to a request via an
   **unsigned** `post.body {kind, requestId, api}`.
4. **Executed** — what the deposit/fill transaction actually
   transfers (tx `value`/`token`/`amount` arguments; on XRPL the
   credited amount is `meta.delivered_amount`, never the `Amount`
   field). Relay's own docs concede the gap: *"The order ID does
   not cover the currency, value, or token amount the transaction
   transfers"* — only the `id` argument ties tx → order.

**Read the protocol's own input-validation guide first.** It is a
written confession of what the protocol does *not* check and pushes
onto integrators (pin the depository from the chain registry, never
from the quote; recompute the orderId; check the exact amount).
Every "the integrator must verify X" line marks a seam to test:
does anything verify X if the integrator doesn't?

Field-map sources, in order: the committed artefact in a real quote
response → the SDK source (byte-level hash construction lives
there, not in the API docs) → the OpenAPI schema → the docs. Note
when a registry or config file is itself an input to the hash
(Relay builds its slug→VM map from `GET /chains`, so the published
chain registry feeds the order hash).

## Probe set

**1. Field mutation between layers.** For each asserted-only field
(recipient, refundTo, amount, currency, chain slugs, fee fields):
fix it at quote time, then try to change it at every later step
(execute call, management endpoint, second quote with the same
requestId). Record which layer's value wins at settlement. Relay:
refund bindings were fixed at quote time and the management
endpoints could not even address quote-created resources — a
negative result, established by trying, not assumed.

**2. Zero / sentinel / omitted — the highest-yield trio.** For every
address field run three variants: explicit zero address, field
omitted, field = the sender. Classify the server's behaviour per
field: **rejected** (400), **preserved** (zero stays zero — check
whether that is documented sentinel semantics, as Relay's
`refundTo: 0x0` = "original sender" is), **resolved** (sentinel
rewritten to a *derived* address — Relay resolves sentinel refundTo
to the route's solver, the refund payer of record), or **rewritten
to a constant** (the headline shape: Relay silently rewrites a zero
`recipient` to a fixed third-party address
`0xf3d6…91e`, committed into `orderData` — RELAY-1, filed). A silent
rewrite is a finding when the replacement is a third party the user
never named and no docs describe; neighbouring validations being
strict (format, checksum, token-contract recipients all 400) is
what makes the one silent path damning.

**3. Omitted "required" fields + cross-layer read-back.** Docs
claimed a missing `refundTo` returns 400; live, the quote succeeded
and the two server layers **disagreed** — deposit-address record
stored `refundTo: null` while settlement orderData defaulted to the
quote recipient. Always read the binding back through *every*
surface that exposes it (record GET, committed orderData, status
view, list view) and diff them. A binding that one layer holds and
another doesn't is a finding candidate even before anyone funds it;
state plainly which layer's behaviour at settlement is unverified.

**4. Write-only bindings.** Fields accepted at creation but never
readable back (Relay's `recoveryAddress` appears in no record) —
the binding is unverifiable by the owner; note it, and test whether
validation at least matches the docs (Relay's did: sentinel → 400,
missing deposit-address flag → 400).

**5. Signature-coverage re-pointing.** Where a signature binds less
than the order (EIP-3009 binds origin chain/token/amount/solver/
expiry/nonce — no destination, recipient, or requestId; Permit2
witness binds a few more fields), test whether a signature made for
request A can be submitted against request B. **Check for
server-side mitigations before claiming the gap:** Relay keeps a
per-request permit record and rejects requestIds with no record
*before* signature verification, which killed the naive re-point.
The gap is a finding only when the re-point succeeds or no
mitigation exists; otherwise record the mitigation as the verdict.

**6. Fee-recipient binding.** App/platform fee fields are
value-bearing bindings too: quote with the fee recipient set to
the zero address, a burn address, and the settlement contract
itself. Relay accepted all of them and charged the 1% fee in full —
despite its own changelog (2026-10-28) claiming exactly those
recipients return 400 (RELAY-3, filed). **Diff the changelog's
claimed fixes against live behaviour**; a fix that runs at claim
time but not quote time (or on one chain but not another) is the
finding. Mark the untested leg (claim-time) unverified.

**7. Documented-pattern reachability.** A flaw reachable only via
malformed input is weaker than one reachable by following the
docs. Relay's docs bless `user` = zero address for deposit-address
quotes, and recipient defaults to user — so the zero-recipient
rewrite fires on a *documented* integration pattern, no invalid
input anywhere. Always re-run your trigger through the docs' own
examples and defaults before rating severity.

**8. Non-EVM legs — same three bindings, ledger-shaped.** Each
non-EVM leg re-implements deposit target / order binding / amount
truth with what the ledger offers. Map per leg before probing:
XRPL — deposit binding is the *first* memo whose hex decodes to an
id-shaped string; fill binding is stricter (id-memo set must equal
exactly `{orderId}`); `DestinationTag` never read; network identity
is *which ledger the oracle watches*. BTC — OP_RETURN attribution.
Tron — memo **suffix** match (prefix/length collisions). Solana —
balance-delta + id-regex scan over memo/instruction data (an
id-shaped string in an unrelated instruction of a paying tx?);
Token-2022 transfer fees make delta ≠ delivered. Sameness across
ledgers (one program/attestor serving Solana + Eclipse) is itself
a binding fact: the only separator is the RPC endpoint.

## Method discipline

- **Salt caveat:** per-quote salts make every orderId unique, so
  orderId *diffing* cannot isolate whether one field is committed.
  Rest binding verdicts on the committed artefact the server
  returns (orderData, calldata, record read-back), never on hash
  comparisons.
- **Proof stops at the commitment layer when funding is out of
  scope** — and the report must say so. "Committed into orderData,
  therefore settlement enforces it" is a protocol-design argument;
  label the funded leg UNVERIFIED rather than implying it ran.
- **Controls are half the evidence:** a normal quote where the
  honest value is honoured exactly, run beside every mutation.
- **Determinism check:** repeat the trigger; a constant substitution
  across chains, assets, trade types and time is what separates a
  hard-coded fallback from solver noise.

## What does NOT pay

- Documented sentinel semantics working as documented (zero
  refundTo preserved *because* the docs define it).
- A signature-coverage gap with a working server-side mitigation
  you failed to notice (see probe 5 — triage will find it).
- Bindings that differ only in a view nobody settles against,
  with the committed artefact correct.
- The protocol's documented integrator-must-verify list, reported
  as-is: the finding is the *live behaviour* that makes the gap
  exploitable (silent rewrite, cross-layer disagreement), not the
  existence of the documented gap.

## Reporting

Follow `bounty-report-triage`. Lead with the layer gap in one
sentence ("the API silently replaces X in the committed order"),
then the control/mutation pair with the committed artefact quoted,
then the documented pattern that reaches it, then what was *not*
verified (funded leg) in its own labelled section. Attach raw
request/response pairs — in this class the response body *is* the
proof, because the committed order is in it.
