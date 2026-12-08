---
name: business-logic-bug-hunter
description: Use when hunting business-logic / workflow flaws in authorized bug-bounty scope — the class scanners cannot find: price/fee/quote computation mismatches between sibling code paths, negative/zero/overflow quantities, coupon and discount stacking or threshold games, workflow step-skipping and rollback failures, usage-limit and quota abuse, client-side-only enforcement, and state-machine flaws in payments, credits, referrals, marketplaces and fintech/API products. Covers the invariant-first method (model the flow, state what must always be true, violate one invariant minimally with your own accounts), the WSTG-BUSL test map, and loss quantification for reports. Trigger on "business logic", "logic flaw", "price manipulation", "coupon abuse", "workflow bypass", "negative quantity", "fee mismatch", "quota abuse", "logika bisnis".
---

# Business Logic Bug Hunting

Methodology rewritten in our own words from sources read first-hand on
2026-11-14 (see `~/workspace/custom-skills/ADOPTIONS.md`, Round 3d):
the OWASP WSTG Business Logic test family (WSTG-BUSL-01…09) and
PortSwigger Web Security Academy's business-logic examples (grouped by
the *mistake* that introduced the flaw), plus one house case of our own
(§4) — the Across Swap API finding, submitted 14 Nov 2026, which is
this class in the wild: nothing was "injected"; two legitimate code
paths simply computed the same fee differently.

Why this class gets a skill of its own: it is the highest-signal work
a human-guided hunter does. There is no payload, no signature, and no
scanner coverage — there is only a model of what the application is
supposed to guarantee, and a place where it doesn't.

## The method — invariants first

1. **Model before probing.** For the feature in scope, write down:
   the actors, the state machine (which states, which transitions,
   who may trigger them), and the value flow (what is created, moved,
   priced, credited, redeemed — and where each number is computed).
   If you cannot draw the flow, you are not ready to test it.
2. **State the invariants.** One sentence each, falsifiable: "A coupon
   applies at most once per order." "The settled fee equals the quoted
   fee for identical inputs." "Balance never goes negative." "A
   completed step cannot be re-entered." The invariant list *is* the
   test plan.
3. **Violate one invariant, minimally, with your own accounts and
   your own value.** Smallest amounts that prove the arithmetic.
   Logic testing on other users' orders or funds is fraud, not
   research — this is also the legal line the class lives next to.
4. **Recheck before believing** (house rule): is the behaviour
   documented? Promotions, fee schedules and docs are the "known
   issue" graveyard of this class — the Across candidate survived
   precisely because the docs described no such surcharge, and two
   sibling candidates in the same hunt died at this step. Read the
   product's own docs and help pages as an adversary: the gap between
   documented and actual *is* the finding.
5. **Quantify conservatively.** Loss = per-transaction delta × a
   defensible volume, stated as arithmetic the triager can redo —
   never as a projection dressed as a measurement.

## Test map A — WSTG-BUSL families

| ID | Family | Core probe |
|---|---|---|
| BUSL-01 | Data validation | Logically-invalid-but-well-formed data accepted server-side (the frontend check exists; the backend's doesn't). |
| BUSL-02 | Forge requests | Hidden/guessable fields and parameters the UI never sends but the server honours (price, role, status flags). |
| BUSL-03 | Integrity checks | Values the UI renders non-editable (hidden fields, disabled inputs) trusted on submit; relational edits the server should reject. |
| BUSL-04 | Process timing | Time-dependent states: expiry windows, auction/claim deadlines, price locks that can be held or replayed across the boundary. |
| BUSL-05 | Function-use limits | Actions meant to run once or N times (claims, redemptions, referrals, votes) executed beyond the limit — sequentially first; the concurrent variant belongs to the race playbook in `web2-api-bug-hunter`. |
| BUSL-06 | Workflow circumvention | Steps skipped, reordered, repeated, or entered mid-flow by forced browsing; spawned actions not rolled back when the parent flow aborts. |
| BUSL-07 | Misuse defences | Aggressive-but-legitimate use the design didn't anticipate (bulk, automation-shaped, boundary-hugging). |
| BUSL-08/09 | Upload types/files | Covered by the file-upload taxonomy in `web2-api-bug-hunter`; noted here so the map is complete. |

## Test map B — PortSwigger's mistake themes

- **Excessive trust in client-side controls.** Anything the browser
  computes or enforces — price, discount, eligibility, step order —
  is a suggestion. Replay the request with the value changed; if the
  server settles on your number, the control never existed.
- **Unconventional input.** Negative values (a negative transfer
  amount passes a `<= balance` check and reverses the flow's
  direction — the canonical example), zero, fractional quantities of
  indivisible goods, values past integer width (overflow wraps a huge
  quantity into a negative total), extreme string lengths, omitted
  parameters, wrong types. Probe each numeric field at its edges and
  *below* them.
- **Flawed assumptions about behaviour.** (a) Controls enforced at
  entry then trusted forever — re-test the same rule deep in the
  flow. (b) Mandatory input assumed present — remove each parameter
  in turn (name and value separately); parameter absence selects code
  paths. (c) Sequence assumed — skip the 2FA step, replay step 3
  twice, return to step 1 after completion.
- **Domain-specific flaws.** Adjustments computed against criteria at
  one moment and settled at another: reach the discount threshold,
  then remove the qualifying items before checkout and keep the
  discount. Anywhere a value is "adjusted based on criteria", ask
  *when* the criteria are evaluated versus *when* the value locks.
- **Parser discrepancies & oracles** (email-address parsing deciding
  organisational trust; an encryption endpoint minting ciphertexts
  other functions accept) — the differential mindset shared with the
  SSRF parser-confusion family: two components, one input, two
  interpretations.

## Test map C — value-computation mismatches (the house family)

Modern APIs compute the same quantity in several places: quote vs
settle, estimate vs charge, display vs deduction, mode A vs mode B of
the same endpoint. Each implementation is a separate chance to
disagree.

- **Sibling-path differential.** Find every mode/parameterisation of
  the operation (exact-in vs exact-out, buy vs sell, preview vs
  execute, web vs API vs partner API) and run identical inputs
  through all of them. A persistent, directional delta between two
  paths that should agree is a finding even when each path looks sane
  alone. Control runs matter: prove the honest path agrees with
  itself across repetitions, so the delta is attributable to the mode,
  not to noise or market movement.
- **Buffer & rounding sinks.** Slippage buffers, safety margins and
  rounding steps are where silent conversions hide — a buffer added
  "for the user's protection" that lands in a fee field is value
  taken, not protection. Follow every intermediate quantity to the
  field it finally settles in (for on-chain flows: into the calldata
  the user signs).
- **Currency & unit confusion.** Amounts in cents vs units, token
  decimals (6 vs 18), per-item vs per-order fees, gross vs net of
  tax/fee. State the unit at every hop of the value flow; mismatches
  announce themselves.
- **House case (ours, verified):** Across Swap API `exactOutput`
  converted a 0.5% buffer into the relayer capital fee on swap-free
  routes — ≈30× the cost-based fee charged by the `exactInput`
  control on identical inputs, ≈0.483% of every trade, encoded in the
  calldata users sign; undocumented. Reported to the program
  14 Nov 2026. The generalisable move: *whenever an API offers two
  ways to express the same trade/order/quote, diff them.*

## What does NOT pay

- Behaviour the docs describe, working as described (the Safe
  lesson: documented limitations are not findings).
- Anomalies that only harm the tester's own account with no path to
  value, other users, or the house.
- "Abuse" that is the product's intended growth mechanic (referral
  designs, promo stacking the terms explicitly allow).
- Deltas inside measurement noise: if the honest path disagrees with
  itself by as much as the suspect path does, there is no finding —
  get more control runs or drop it.

## Reporting

Follow `bounty-report-triage`. A logic report lives or dies on its
invariant sentence: lead with the rule the application itself implies
("the API documents one fee model; mode B silently applies another"),
then the differential evidence (both paths, identical inputs, repeated
runs, controls), then the arithmetic of loss with the smallest
defensible volume. Attach the docs excerpt that fails to describe the
behaviour — in this class, the documentation gap is half the proof.
