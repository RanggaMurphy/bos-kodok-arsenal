---
name: move-contract-audit
description: Use when auditing Move smart contracts for bounty — Sui Move first (object ownership, capability patterns, dynamic fields, coin/balance, transfer/freeze), Aptos Move second (resource accounts, global storage, signer checks). Pattern-taxonomy-driven static review with vulnerable-vs-secure pairs, a 4-step detection workflow, per-category checklists and grep recipes. Trigger on "Move audit", "Sui contract", "Aptos contract", "Move module", "audit Sui", "audit Aptos".
---

# Move Contract Audit (Sui first, Aptos second)

Base pattern taxonomy cherry-picked and verified 2026-11-14 from
Shashi6362/WEB3-AUDIT-SKILLS `sui-scanner` (read in full; see
`~/workspace/custom-skills/ADOPTIONS.md`). **Its "real-world exploits"
table is deliberately NOT adopted** — its Cetus entry claimed "object
ownership" as the root cause, which the primary post-mortem disproves
(see Verified cases below). Never quote an exploit case in a report
without re-verifying it from a primary source (project post-mortem,
auditor write-up). Pairs with `agentic-bug-hunter-web3` for validation
gates and report shape.

**Deep patterns and verified cases added 2026-11-14 (off-GitHub round):**
OpenZeppelin "Critical Bug Patterns in Sui Move" (2026-04-29) + Notorious
Bug Digests #8/#9; Red Asgard "Move Contract Security" whitepaper v1.0
(May 2026); Hacken Move audit checklist (2026-01-08); HackenProof Sui
security + Move access-control deep-dives; Zellic "Top 10 Aptos Move
Bugs"; Sui official security best practices; Cetus incident report
(2025-05-27, primary) corroborated by Cyfrin and OWASP SC09:2026. All
read directly before adoption.

## Sui security model in one screen

- Everything is an **object** with a unique ID. Owned (single address)
  vs Shared (global access) vs Wrapped (inside another object).
  **Object ownership IS the access control.**
- **Capabilities** are objects that authorise: AdminCap (privilege),
  Witness (one-time type-level authorisation), Hot Potato (a struct
  with no abilities that MUST be consumed within the transaction).
- **Dynamic fields** attach arbitrary data to objects at runtime — they
  bypass static struct review and are a critical audit surface.
- Abilities (`key`, `store`, `copy`, `drop`) decide what may exist,
  move, duplicate, or vanish. A wrong ability is a vulnerability class
  by itself.

## Sui pattern taxonomy

### Object Ownership (OO)
| ID | Pattern | Severity |
| --- | --- | --- |
| OO-01 | Shared object function with no access control (anyone can call the privileged path) | Critical |
| OO-02 | Owned vs shared object confusion | High |
| OO-03 | Object version not checked on update | High |
| OO-04 | Wrapped object extractable by non-owner | Critical |
| OO-05 | External object IDs trusted without ownership/binding check | Critical |

Canonical OO-01: an `entry fun withdraw(pool: &mut Pool, …)` on a shared
pool that never demands a capability — anyone drains to
`tx_context::sender(ctx)`. The secure form takes `cap: &WithdrawCap`
and asserts `cap.pool_id == object::id(pool)`.

### Capability Patterns (CP)
| ID | Pattern | Severity |
| --- | --- | --- |
| CP-01 | Capability accepted but never verified against the resource | Critical |
| CP-02 | Capability transferable when it must not be | Critical |
| CP-03 | Hot potato consumable/escapable (forced-consumption broken) | High |
| CP-04 | Witness pattern misused (reusable or forgeable witness) | High |
| CP-05 | AdminCap centralisation, no backup/multisig (note-grade alone) | Medium |

Canonical CP-01: `admin_withdraw(pool, _cap: &AdminCap, …)` — the cap
parameter is present for show; ANY AdminCap (e.g. from the attacker's
own worthless pool) authorises withdrawal from THIS pool. The binding
assert is the fix and its absence is the finding.

### Dynamic Fields (DF)
| ID | Pattern | Severity |
| --- | --- | --- |
| DF-01 | Type confusion — value extracted assuming a type never verified | Critical |
| DF-02 | Existence not checked before borrow (abort/DoS paths) | High |
| DF-03 | Key collision — same key, different meanings across modules | Medium |
| DF-04 | Orphaned fields never cleaned (state bloat, stale authorisations) | Medium |
| DF-05 | Field readable/writable by anyone (no parent-object gate) | Critical |

Canonical DF-01 fix: use a TYPE-SAFE KEY (a dedicated zero-field struct
`ConfigKey has copy, drop, store`) instead of a raw `b"config"` byte
key, so a foreign type under the same name cannot be substituted.

### Coin & Balance (CB)
| ID | Pattern | Severity |
| --- | --- | --- |
| CB-01 | Coin taken by REFERENCE (`&Coin<T>`) and "credited" — caller keeps the coin, pool books value twice | Critical |
| CB-02 | Balance underflow — withdraw path exceeds available balance | Critical |
| CB-03 | Coin type not constrained — wrong `Coin<X>` accepted where `Coin<T>` assumed | High |
| CB-04 | Dust-amount DoS against shared objects | Medium |
| CB-05 | Flash-loan repayment not fully checked (borrowed amount + fee, correct coin, same tx) | High |

Canonical CB-01: `deposit(pool, coin: &Coin<SUI>, …)` doing
`pool.balance = pool.balance + coin::value(coin)` — secure form takes
`coin: Coin<SUI>` BY VALUE and `balance::join`s the `into_balance`.

### Transfer & Freeze (TF)
| ID | Pattern | Severity |
| --- | --- | --- |
| TF-01 | `public_transfer` used where controlled `transfer` semantics required (object has `store`, anyone re-transfers) | High |
| TF-02 | Frozen object still usable through another path | Critical |
| TF-03 | Object transferred mid-function, then used as if still held | Medium |
| TF-04 | "Soulbound"/restricted object actually transferable | High |

## Deep patterns — references, generics, visibility (OpenZeppelin)

These four classes come from real audits and are ABSENT from the base
taxonomy. All compile clean and pass naive tests.

- **REF-01 — Reference vs value assignment (Lombard Finance).**
  Destructuring a `&mut` struct yields pointers to fields. Writing
  `left = limit` REASSIGNS the pointer; copying the value requires
  `*left = *limit`. Lombard's `MinterCap.left` was never reset while
  `limit` was decremented instead — minting silently broken forever.
  Audit rule: any `=` between two `&mut` locals is suspect; check every
  destructured-field assignment for missing dereferences on BOTH sides.
- **GEN-01 — Type parameter semantic mismatch (Navi; Kuna Labs).**
  Generics guarantee type safety, not semantic correspondence. Navi's
  `withdraw` took a `Pool<CoinType>` AND a separate user-supplied asset
  index, never asserting they match → BTC pool + USDC index debits
  USDC accounting while BTC leaves. Kuna: a position in
  `SupplyPool<X, SX0>` liquidated via `SupplyPool<X, SX1>` — no SX1
  debt repaid, liquidator still collects collateral. Fixes: store and
  assert the type name, DERIVE the index from the type (never accept
  it as input), or store the pool reference inside the position.
- **VIS-01 — `public` vs `public(package)` (Aftermath MarketMaker;
  SuiFrens).** An internal helper marked `public` is callable from an
  attacker-deployed module; Aftermath's exposed account accessor is
  the mutable-reference path to position edits and collateral drains,
  and SuiFrens' public function accepted `epoch = 0` directly,
  bypassing the mixing cooldown. Audit question for EVERY public
  function: "should an attacker-deployed module be able to call this,
  does it return a mutable reference to sensitive data, does it mutate
  state without authorization?" Internal APIs are `public(package)`.
- **RCPT-01 — Receipt/ID validation on consumption (Cetus LIMIT
  ORDER — a different product from the CLMM hack below).** A hot
  potato guarantees the consuming function is CALLED, not that it is
  called with the right object. Cetus Limit Order's flash-loan receipt
  stored the source `order_id` but the repay function never asserted
  it matched the `limit_order` parameter → borrow from a victim's
  order, repay into your own. Rule: receipts store the source object's
  ID; the consumer asserts the match on ALL fields, on ALL code paths.
  Twin rule from the Sui docs: capability↔object binding — store the
  governed object's ID in the capability (or vice versa) and check it
  in-function, else a cap for object A silently operates on object B.

## Deep patterns — capability failure modes (HackenProof, Red Asgard, Sui docs)

The base CP table covers cap-not-verified and cap-transferable. The
ways capabilities actually fail in audits are subtler:

- **CAP-D1 — Dead capability parameter (Pawtato Finance, disclosed
  Jan 2026).** A gating function took `&UpgradeCap` as its
  authorization parameter, but the deployed bytecode NEVER READ it —
  the check existed in the signature only. Attacker minted an
  unauthorized admin cap, escalated through a delegation chain, minted
  arbitrary tokens. Audit technique: verify capability parameters are
  actually USED (bytecode-level read), not merely present. A cap
  parameter with no assert/read against it is CP-01 in disguise.
- **CAP-D2 — Leak by reference.** A `public` getter returning `&mut`
  to a privileged inner struct is a capability leak: every field
  becomes a public API. (Pairs with VIS-01; the leak is the reference,
  not a value transfer.)
- **CAP-D3 — Witness bypass via bare `T: drop`.** A constructor gated
  on a generic `T: drop` accepts ANY droppable type — the attacker
  defines their own drop-only struct and forges the witness. Fix:
  assert `types::is_one_time_witness(&witness)`.
- **CAP-D4 — Conditional authorization.** The auth `assert!` sits
  inside ONE `if` branch — present, but fires on only some control
  paths. Review the control-flow POSITION of every authorization
  assert, not its existence.
- **CAP-D5 — Alternate-constructor and sibling asymmetry.** A
  restricted `public(package) new()` is undermined by a sibling
  `public parse()/from_bytes()/decode()` reconstructing the same
  struct from arbitrary bytes — audit every sibling of a restricted
  constructor. Likewise `insert` enforcing an invariant that `update`
  (same state) does not: enter legitimately, then mutate past it.
- **CAP-D6 — Cap inside a shared object.** Sui has NO field-level
  access control on shared objects: an `AdminCap` stored as a field
  of a shared vault is reachable by anyone referencing the vault.
  Safe shape: cap held at an owned address, linked by stored
  `vault_id` — and the link asserted (RCPT-01).
- **CAP-D7 — Typed cap without runtime authorization + no revocation.**
  Accepting `&AuthorityCap<…>` without consulting a runtime allowlist
  means revoked caps work forever. Design rule (Sui docs): pre-build
  revocation — an on-chain registry of valid cap IDs or a
  version/epoch field privileged functions check — because a leaked
  cap is otherwise valid for the package's lifetime; destroying a cap
  needs the holder's cooperation. UpgradeCap deserves the same
  treatment plus governance (multisig/timelock/custom policy;
  `make_immutable` is irreversible), and DEPENDENCIES' upgrade
  policies must be verified too — an upgradeable dependency can change
  behaviour after your audit.
- **CAP-D8 — Friend trust is transitive (Red Asgard).** A `friend`
  module that is itself extensible, or has its own friends, extends
  the trust chain beyond intent. Map every friend declaration; test
  modules left as `friend` in production expose `public(friend)` mint
  functions to whoever can invoke the friend.
- **CAP-D9 — Single-step capability transfer (Matrixdock XAUm, from
  Zellic's audit).** Push-style `transfer_ownership`/UpgradeCap
  transfer with no recipient proof-of-control: one typo'd address
  loses the cap irrecoverably. Admin transfers must be two-step
  request/accept; a repo with `transfer_ownership` and no paired
  `accept_ownership` ships this bug. Sibling case from the same audit:
  role confusion — an owner-level request gated by a copy-pasted
  `check_operator` instead of `check_owner`; diff every role check
  against the operation's required role.

## Deep patterns — merges, limits, objects, composition

- **MRG-01 — Partial equality on merge (Walrus staking).** A `join`
  asserted node_id/state/withdraw_epoch but omitted
  `activation_epoch` → merging an old small stake with a fresh large
  one back-dated the whole principal's rewards. Rule: merge functions
  assert equality on EVERY field that affects downstream accounting.
- **LIM-01 — Per-call vs cumulative limits (vesting).** Checking
  `amount <= unlocked_tokens` per call while the released counter
  increments AFTER the assert enforces nothing cumulatively. Correct
  bound: `amount + tokens_transferred <= unlocked_tokens`. (This
  pattern generalises beyond Move — same shape as race-condition
  limit-overrun in the web2 skill, in sequential form.)
- **OBJ-D1 — Unintended `public_share_object` (irreversible).** One
  wrong transfer call at init shares a vault forever — no compiler
  warning, and Sui has NO unshare primitive. Audit every init-time
  transfer call against the intended ownership.
- **OBJ-D2 — `public(package) entry fun` trap.** Marking a function
  `entry` makes it directly callable by anyone regardless of the
  package-visibility intent. `entry` is an exposure decision, not a
  convenience.
- **OBJ-D3 — Kiosk / TransferPolicy bypass paths.** Audit: policy
  completeness against the constraint the protocol MEANT to enforce
  (royalty/KYC/allowlist omissions are shipped holes — Red Asgard);
  `list_with_purchase_cap` shortcuts; batch transfers skipping
  per-item policy; emergency functions calling `public_transfer`
  directly; and transfer of the `KioskOwnerCap` itself, which moves
  the whole kiosk.
- **OBJ-D4 — Currency-standard cap inventory.** Know every cap the
  coin standard creates and its blast radius: `TreasuryCap` (mint),
  `MetadataCap` (leaked = rebrand/phishing; `coin::delete_metadata_cap()`
  locks it), `DenyCapV2` (leaked = network-wide freeze; LOST = pause
  permanently unavailable). Supply-state and regulated-status
  transitions are one-way — verify they are intended.
- **OBJ-D5 — Shared-object contention DoS.** A hot shared object
  queues every transaction behind consensus ordering; spam stalls all
  legitimate users. Design mitigation is split state / minimised hot
  fields; a single global hot object carrying all traffic is the
  finding's shape.
- **OBJ-D6 — ID leaks.** Returning the `ID` of a privileged child
  object (dynamic-field or object-owned) hands attackers a globally
  addressable handle usable inside a PTB. Rule: prove authority by
  HOLDING a capability, never by NAMING an object. Dynamic-field
  children are globally addressable by ID — treat their IDs as
  sensitive.
- **OBJ-D7 — Init and one-time-witness assumptions.** `init` runs
  once per PUBLISH, not per upgrade — setup logic added in an upgrade
  silently never runs. Emulated witnesses with public constructors
  are forgeable (CAP-D3's cousin). Also: objects with `key + store`
  can be FROZEN by anyone holding them and then used as immutable
  inputs — ensure users cannot freeze what must stay mutable; a coin
  `join` must actually destroy the merged-in coin (verify total-sum
  preservation); coins nested inside a parent object transfer WITH
  the parent (Hacken).
- **OBJ-D8 — PTB composition.** Attackers assemble the protocol's own
  public functions into one atomic programmable transaction block
  (raise price → borrow → revert price) with no flash loan needed.
  Every public function must enforce its invariants PER CALL, and
  health factors must be re-checked at the END of sensitive paths,
  not assumed from entry state.
- **RND-01 — On-chain randomness discipline (Sui docs).** Functions
  consuming `Random` must be private `entry` (compiler-enforced);
  never accept a `RandomGenerator` as a parameter (create it
  internally); BALANCE GAS ACROSS OUTCOME PATHS — if the favourable
  path costs less gas, attackers set a budget that aborts unfavourable
  outcomes (test-and-abort by gas). Commit-reveal for high stakes.
- **Display metadata manipulation (note-grade).** Attacker-controlled
  `Display<T>` misleads wallets/explorers — a phishing amplifier, not
  fund loss; report as such, never inflated.

## Arithmetic and dependencies — the Cetus class

- **ARITH-01 — Shifts truncate silently.** Move's add/mul abort on
  overflow; SHIFT operators do not — they truncate. Every hand-rolled
  "checked shift" helper is therefore load-bearing: it must reject
  any input whose top bits would be shifted out (for `<< 64`, reject
  `n >= 1 << 192`). Grep all `checked_*` helpers in the target AND its
  dependencies and verify each bound at the edge value, not just
  above it — Cetus's first hotfix (`n > mask`) was still wrong at
  exactly 2^192; the correct fix was `n >= mask`.
- **ARITH-02 — Discarded overflow flags.** Helpers returning
  `(value, overflow_flag)` tuples fail when the call site binds the
  flag to `_` (OpenZeppelin found exactly this in a Sui math library's
  `mul_mod`: the wide path silently returned 0). Grep destructuring
  sites for discarded flags.
- **ARITH-03 — Division truncation.** `size * BPS / 10000` rounds a
  fee to 0 below a threshold → split the operation, pay zero fees
  forever (Zellic). Require minimum sizes or nonzero-fee floors; cast
  to u128 BEFORE multiplying.
- **ARITH-04 — Signed/unsigned interpretation boundary (Aftermath
  perps, Apr 2026).** A `u256` storage field written under unsigned
  rules and read under signed (two's-complement `ifixed`) rules via a
  hand-rolled conversion library, plus an unguarded public setter,
  inverted collateral accounting in one transaction. Any value
  crossing a signed/unsigned boundary must be range-validated at the
  WRITE boundary.
- **DEP-01 — Dependencies are attack surface.** The Cetus bug lived
  in a third-party math library (integer-mate), not in Cetus's own
  modules; the Typus bug lived in a module OUTSIDE the audit's scope.
  Rules: pin dependency versions; audit dependency arithmetic with
  the same rigour as first-party code; treat the audit SCOPE document
  as part of the attack surface — what was excluded is where you look
  first.

## Verified cases (attributed — the only cases this skill may cite)

- **Cetus CLMM — $223M, 22 May 2025 (PRIMARY: Cetus incident report,
  27 May 2025; corroborated by Cyfrin and OWASP SC09:2026, both read
  directly 2026-11-14).** Root cause: the overflow check in the
  integer-mate library's `checked_shlw` effectively tested against a
  2^256-scale bound instead of rejecting inputs ≥ 2^192, so the
  following `<< 64` truncated the intermediate; `add_liquidity`'s
  token-delta math (`get_delta_a`) then charged the attacker 1 token
  for an astronomical liquidity credit, redeemed against real pool
  reserves. ~$162M was frozen on Sui by validator vote; ~$60M bridged
  out. **The claim that Cetus was an object-ownership/shared-object
  bug (the GitHub case table) is FALSE** — it was an arithmetic
  overflow-check failure in a dependency. Cetus also explicitly
  debunked the "previously flagged MAX_U64 issue" theory.
- **Typus Finance — $3.44M, 15 Oct 2025 (figures per HackenProof).**
  The custom oracle's `update_v2` had the whitelist mechanism in code
  but the enforcing `assert!` was missing; the attacker set an
  inflated SUI price and drained the TLP pool. The oracle module was
  outside the scope of the prior MoveBit audit. Lesson: missing
  assert + audit-scope gap (CAP-D4's missing-assert cousin, DEP-01).
- **Pawtato Finance — disclosed Jan 2026 (OpenZeppelin digest).**
  Dead `&UpgradeCap` parameter (CAP-D1) → unauthorized admin cap →
  arbitrary minting.
- **Aftermath perps — 29 Apr 2026 (Aftermath post-mortem, via OZ
  digest #9).** Signed/unsigned bit-smuggling (ARITH-04). Distinct
  from the Aftermath MarketMaker audit finding (VIS-01).
- **Audit findings, NOT exploits (OpenZeppelin / HackenProof /
  Zellic reports):** Lombard (REF-01), Navi + Kuna Labs (GEN-01),
  Aftermath MarketMaker + SuiFrens (VIS-01), Cetus Limit Order
  (RCPT-01 — NOT the CLMM hack), Walrus staking (MRG-01), Matrixdock
  XAUm (CAP-D9 + role confusion). Cite them as audit findings.

## Detection workflow

1. **Object analysis:** list structs; classify owned/shared/wrapped;
   audit abilities on each; identify capability objects.
2. **Access-control review:** list all `public`/`entry` functions; map
   each privileged one to its capability requirement; verify the
   cap-to-resource BINDING assert exists (CP-01) and shared-object
   entry points demand it (OO-01).
3. **Dynamic-field audit:** grep `dynamic_field::` /
   `dynamic_object_field::`; type-safe keys? existence checks? cleanup?
4. **Coin-flow analysis:** trace every `Coin<T>` parameter — by value
   or by reference (CB-01); check balance arithmetic and coin-type
   constraints; follow any flash-loan borrow to its repayment check.

Grep starters: `transfer::share_object`, `dynamic_field::`,
`Cap|Capability` in `*.move`, `public entry fun`, `&Coin<`.

## Aptos playbook (Zellic Top 10 + Hacken + Red Asgard)

Do not apply Sui assumptions: state lives in RESOURCES under account
global storage, and signer discipline replaces object ownership. The
Sui taxonomy transfers by analogy only (ownership → signer/storage
control, capability → cap-object custody, coin → coin-cap custody).

**Signer and storage discipline (core):**
- Every privileged function must require `&signer` AND compare its
  address against the stored admin/resource-account address. A signer
  that is accepted but never asserted is not authorization (Zellic
  class 3) — and a parameter merely NAMED `admin` that is never
  verified is the same bug (real airdrop case per HackenProof: funds
  permanently stranded in a resource account derived from the caller's
  address).
- **Resource theft via wrong owner:** `move_to<T>(account, resource)`
  with an attacker-controlled `account` ships the resource to the
  attacker. Audit every `move_to`/`move_from`/`borrow_global` for
  address correctness and owner binding.
- **Resource accounts:** a leaked `SignerCapability` is full control
  of the resource account; check who can obtain
  `account::create_signer_with_capability` and where the capability is
  stored/borrowable.
- **ConstructorRef is root access:** never return or store it
  exposably — from it anyone generates TransferRef/DeleteRef/
  ExtendRef (steal the object back after sale, destroy it, attach
  resources). Aptos's official object guidelines say the same.
- **Deterministic-address frontrunning:** non-idempotent creates at
  predictable addresses (`create_primary_store`, `create_account`)
  can be pre-created by an attacker to brick protocol setup; use the
  idempotent `ensure_*_exists` APIs.
- **Resource-group co-transfer:** transferring one resource in a
  group may move the others — verify transfer semantics per group.
- **Account-resource enumeration:** assuming a resource is uniquely
  identified by type at an address breaks when other modules store
  related types there.

**Zellic's Top 10 Aptos classes (all with working PoCs in their
fictional DonkeySwap; classes 1, 2, 6, 8, 10 are the concrete delta):**
1. **Lack of generics type checking** — `cancel_order` never asserts
   `BaseCoinType == type_info::type_of` of the stored order → cancel
   with the wrong coin type, drain another asset. (Aptos twin of
   GEN-01; assert the type on every generic entry point.)
2. **Unbounded execution / loop bombing** — loops over a global orders
   vector let an attacker permanently DoS cancel/fulfil/add-liquidity
   for everyone. Cap collection sizes and loop bounds.
3. **Improper access control** — signer accepted, ownership never
   asserted (see above).
4. **Price oracle manipulation** — using the pool's own reserve ratio
   as its price oracle; worked numeric drain in Zellic's example.
5. **Arithmetic precision** — truncation-to-zero fees exploitable by
   splitting (ARITH-03 applies verbatim).
6. **Missing coin-registration check** — deposits to an account with
   no `CoinStore<T>` abort (ECOIN_STORE_NOT_PUBLISHED); an attacker
   plants an order targeting an unregistered account and blocks
   `add_liquidity` protocol-wide. `coin::register` is idempotent —
   register defensively. `CoinStore<T>` registration must exist
   before deposits.
7. **Custom-type arithmetic inconsistency** — fixed-point/signed/wider
   custom types overflow differently from built-ins; overflow aborts
   in auto-fulfil paths are DoS. Cast to u128 before multiplying.
8. **Improper resource management** — all users' orders in ONE global
   vector under the module account (ownership ambiguity + global DoS
   blast radius) vs per-user resources under owner accounts (the
   Aptos docs' own guidance).
9. **Business-logic flaws** — incentive misalignment class; generic,
   judge per protocol.
10. **Incorrect standard-function semantics** — e.g. `option::extract`
    then `option::borrow` on the now-empty Option; `table::add` vs
    `upsert` — compiler-silent runtime aborts. Verify the exact
    semantics of every stdlib call on the failure path.

**Audit-order heuristics (Red Asgard, both dialects):** map every
friend declaration; trace every capability from creation to current
holder; audit every entry function against the signer authority it
requires; check every `move_to`/`move_from` for owner correctness.
Tooling reality: the bytecode verifier is the real teeth (it rejects
hand-crafted bytecode at publish — Zellic's "Billion Dollar Bug" was
a verifier CFG flaw affecting BOTH Sui and Aptos, since fixed with
Mysten); Move Prover/MSL is production-grade on Aptos and specs
deserve audit-level review; Move fuzzing is immature — manual review
plus Prover carry more weight than fuzzers here.

Note the honest gap: no Aptos protocol has published a Cetus-style
primary incident post-mortem that this library could verify (checked
2026-11-14) — Aptos case knowledge is auditor-side (Zellic, Hacken).

## Validation gate (before any report)

Per `agentic-bug-hunter-web3`: reproduce in a local/testnet harness
(Move unit tests, `sui client` / `aptos` CLI against a local network),
show the wrong party ending with funds or control they should not have,
and re-check the finding is not a documented design choice (README,
spec, prior audits). A pattern-taxonomy MATCH is a candidate, never a
finding — Move's type system kills many pattern-shaped candidates on
contact with a real build.
