---
name: race-state-machine-hunter
description: Use when testing an API's order/job/payment objects for race conditions and state-machine abuse beyond the summary treatment in web2-api-bug-hunter — duplicate and parallel submission, idempotency probing, TTL/expiry non-enforcement, replay of indexing/permit/nonce artefacts, regeneration races, cross-view state consistency, unfunded-state reachability, and entitlement-gate ordering analysis (gate-before-validation). Built for intent/bridge/perps/settlement APIs where objects sit in waiting states backed by deposits, signatures, or entitlements. Trigger on "race condition" (deep lane), "state machine", "idempotency", "double submit", "TTL not enforced", "replay the nonce", "parallel requests", "state transition abuse".
---

# Race Conditions & State-Machine Abuse (API objects)

House skill, codified 2026-11-16 from our own field work on the
Relay Protocol hunt (`~/workspace/relay-hunt/R1-RESULTS.md`,
`V2-RESULTS.md`). `web2-api-bug-hunter` carries the class summary
(one-time transitions, parallel sends); this skill is the deep
lane for APIs whose objects live in multi-step states — quotes
waiting on deposits, orders waiting on fills, withdrawals waiting
on signatures — where the interesting question is rarely "can I
send it twice" and usually "which states can I reach, in which
order, with what backing".

Relay closed **clean** under this lane, and the codified value is
the verdict taxonomy: most of its state machines were not *proven
safe* — they were *unreachable behind gates*, and reporting must
never confuse the two.

## Step 0 — draw the state machine

Before firing anything: states, transitions, the actor allowed to
trigger each, and **what backs each transition** (a deposit, a
signature, an entitlement, a KYC'd identity, a timer). Sources:
docs, status-endpoint vocabulary, OpenAPI operation list. Mark
which transitions you can back with lab resources and which you
cannot — that split decides, in advance, which verdicts are even
available to you.

## Probe set

**1. Duplicate submission.** Same payload: ×3 sequential, ×10
concurrent under key A, ×5 concurrent under key B. Read the
OpenAPI first for a client idempotency-key input — Relay's
`/quote/v2` has none (the `idempotencyKey` field exists only in
other endpoints' response/filter schemas; assuming it exists
wastes the lane). Fresh id per submission is **by design** when
the artefact is non-executable without backing (a quote needs a
deposit): duplicate *creation* is not duplicate *credit*. A race
finding needs a state or value transition to double, not just
rows.

**2. TTL / expiry enforcement.** Create with `ttl=1` and `ttl=30`;
poll at +0/+3/+8/+28/+73 s and again at ~+12 min. Relay: a 1-second
TTL order sat in `waiting` at every poll — expiry is lazy, never
swept for unfunded objects. **The lingering state is an
observation, not a finding.** It becomes a finding only if a
past-expiry artefact can still make the transition the TTL was
supposed to foreclose (fill, refund, claim) — test the transition
against the expired object, with controls on a live one.

**3. Gate-ordering analysis.** For every mutating endpoint, run
the four-way probe: (a) your own valid resource, (b) another
account's resource, (c) a nonexistent id, (d) absurd parameters
(amount 0, amount huge). Relay's fast-fill returned the *identical*
403 for all four — the entitlement gate (sponsoring wallet) fires
**before** state, ownership, existence, and amount validation.
Two consequences: (i) good hygiene — the error leaks nothing about
existence or state to unentitled callers, so (c) being
indistinguishable from (a) is itself the correct verdict; (ii) the
behind-gate machine is **INCONCLUSIVE-by-reachability**, and the
report must name the gate and the reopen condition (an App with a
sponsoring wallet + balance). Same pattern recurred at fixedRate
(entitlement) and withdrawals (KYC gate before signature/nonce
validation). Never write "state machine clean" about a machine
you could not reach.

**4. Replay of artefacts.** Fabricated txHash against indexing
endpoints (Relay: 404 at receipt lookup, ×2 sequential and ×5
concurrent, byte-identical rejections), garbage raw transactions
(400), unknown/garbage permit submissions (identical 400,
state unchanged). Identical, stateless rejection under concurrency
is the enforced verdict. The valid-artefact replay (a real permit
submitted twice, a real nonce reused) needs a funded signer —
record as inconclusive with its reopen condition, don't simulate
it with garbage and call the class closed.

**5. Regeneration races.** Operations that mint a fresh resource
per call (deposit addresses): ×10 concurrent identical requests.
Relay: 10 distinct addresses + 10 distinct requestIds, no
collisions, and — the subtle half — earlier requests were **not**
superseded; all remained independently `waiting`. Check both
directions: collision (two callers, one resource) and supersession
(second call silently killing the first's binding).

**6. Cross-view state consistency.** Read the same object through
every surface: public status endpoint, owner list view, record
GET. Relay: quote-stage `waiting` requests never appear in the
owner list view at all, even with the documented filters — a
**coverage** divergence, not a state conflict, and only a state
conflict pays. Record coverage gaps as observations; chase a
finding only when two views assert incompatible states about the
same object at the same time.

**7. Unfunded-state reachability.** Enumerate what *any* actor —
creator key, other key, keyless — can do to an object that has no
backing yet: cancel, disable, expire, refund, reindex. Relay's
unfunded orders were **inert by construction**: the management
endpoints could not address them (management id is `null` in
every quote response; address-as-id and requestId-as-id both
404), the only keyless action (reindex) executed as a no-op scan,
and refund states require a deposit to exist. Proving inertness
requires actually attempting the transitions with all three actor
classes — "no endpoint exists" from the docs is not proof.

**8. Post-creation mutation surface (state-adjacent).** Where a
binding is set at creation (see `quote-order-binding-hunter`),
verify no later step can rewrite it: management-update schemas
(`additionalProperties: false` — Relay's update schema cannot
even express a refundTo change), and note validation fall-through
warts (Relay's update route returns 503, not 400, for
out-of-schema properties — schema/downstream divergence, low
alone, but it proves the route's validation and handling diverge).

## Burst discipline

- Own resources only; modest bursts (≤10 concurrent) — the
  finding is a logic break, not load. A 429 under burst is data
  (throttling exists), not a vulnerability.
- Poll state *during* the burst, not only after: Relay's 6
  parallel status polls mid-burst never diverged — that is the
  evidence for "no torn state", and it only exists if you looked
  while it was running.
- Never send a broadcastable/executable call to "see what
  happens" when executing spends someone else's gas or moves
  value (Relay's `/execute` broadcast path stayed unprobed by
  design; its validation layers were mapped instead).

## Verdict taxonomy (use these words)

| Verdict | Meaning |
|---|---|
| CONFIRMED | An impossible/duplicate transition was produced and read back |
| ENFORCED | The transition was attempted properly and rejected consistently, incl. under concurrency |
| ENFORCED-at-the-gate | A gate (entitlement/KYC/signature) rejects before the machine is reached; name the gate |
| INCONCLUSIVE-by-reachability | The machine exists but lab resources can't back the transition; name the reopen condition |
| INCONCLUSIVE-by-design | Probing it would itself violate lane limits (broadcast, spend); say what was mapped instead |
| Observation | True but impactless as shown (lazy TTL, coverage divergence) — filed nowhere, recorded always |

## Reporting

Follow `bounty-report-triage`. A race/state report needs the
state machine diagram implied by the docs, the parallel-run
evidence (request count, distinct ids, mid-burst polls), and the
exact transition that fired twice or out of order. If the lane
closes clean, the deliverable is the verdict table with gates and
reopen conditions — that is what stops the next hunter (or the
next session) from re-running the same bursts.
