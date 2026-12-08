---
name: evm-fuzzing-economic-attacks
description: Use when deepening an EVM smart-contract hunt beyond manual code reading: writing Foundry invariant/stateful fuzz campaigns or Echidna/Medusa properties, or reasoning about DeFi economic attacks (oracle manipulation, flash loans, AMM/share accounting, liquidation, governance) and which invariant would catch them. Trigger on "invariant", "fuzzing", "Echidna", "Medusa", "stateful fuzz", "economic attack", "oracle manipulation", "flash loan attack", "DeFi exploit pattern", "property test".
---

# EVM Invariant Fuzzing & DeFi Economic-Attack Taxonomy

Extension of `agentic-bug-hunter-web3` (that skill owns recon, the burned
map, gates, and reporting — this skill owns *how to find* the classes manual
reading misses). Methodology cherry-picked and rewritten from sources
statically audited on 2026-11-12 (see `~/workspace/custom-skills/ADOPTIONS.md`):
the Foundry Book's fuzz/invariant chapters (Apache-2.0/MIT), Trail of Bits'
`building-secure-contracts` program-analysis training — Echidna, Medusa,
Slither, Manticore (AGPL-3.0, methodology only), and the incident taxonomy
implicit in SunWeb3Sec/DeFiHackLabs' reproduction archive (Apache-2.0).
**Text only — nothing from these repos is installed or run; DeFiHackLabs in
particular ships runnable exploit PoCs and is mined for root-cause patterns,
never executed.**

*Round 4 deepening (2026-11-14): the Foundry Book's invariant-testing
chapter and fuzz-corpus workflow and the Foundry testing-config reference
were re-read first-hand, as were Trail of Bits' Echidna FAQ
(secure-contracts.com) and the crytic/properties release notes, a
practitioner ERC-4626 invariant suite built directly on EIP-4626's stated
guarantees, and the Euler Finance post-mortem record (Omniscia's technical
post-mortem and SlowMist's analysis, with Sherlock's root-cause
verification — see References for the sourcing label). New material:
per-protocol-type invariant sets, ghost-variable shapes, campaign
configuration and failure triage, and the attacker-profit invariant.*

## Why fuzz, and when

Manual review finds *placed* bugs (a missing check, a wrong operator).
Stateful fuzzing finds *emergent* bugs: accounting drift, rounding leaks,
and invariant breaks that only appear after a specific sequence of calls.
Reach for it when a ground has: multi-step user flows (deposit → borrow →
repay → withdraw), share/price accounting, fee or interest accrual, or
state machines with roles changing over time. Skip it for single-function
logic that a unit PoC settles directly.

## Writing invariants that matter

An invariant is a statement that must hold after *every* sequence of calls.
Write them from the protocol's own promises, in this priority order:

1. **Solvency / conservation.** Assets held ≥ assets owed; sum of user
   balances/claims ≤ contract balance (+ explicitly tracked external yield);
   total debt + total repaid = total borrowed + accrued interest.
2. **Share-price sanity.** Share price (assets per share) never decreases
   except by an explicit, intended loss event; a single user can never
   withdraw more than they deposited plus their pro-rata yield.
3. **Monotonicity / one-way doors.** Nonces, claimed flags, epoch counters,
   and cumulative indexes only move one direction; a claimed reward cannot
   become claimable again.
4. **Access-control invariants.** Only role X can ever have called the
   privileged transitions — assert via ghost counters that privileged state
   changes never occur without the role's action in the same call.
5. **Cross-contract consistency.** Registry/oracle/consumer views agree:
   the price a consumer uses equals the oracle's stored price; a token's
   recorded total supply equals the sum the accounting contract believes.

Technique (Foundry stateful fuzzing): a handler contract exposing the
protocol's user actions with bounded inputs (bound amounts to realistic
ranges with `bound()`), a small set of actor addresses, ghost variables
tracking expected accounting in parallel with the real contracts, and
`targetContract`/`targetSelector` scoping so the fuzzer spends its budget
on the interesting surface. Keep handlers *failure-aware*: record when an
action was attempted vs succeeded, so invariants can distinguish "action
impossible" from "action corrupted state".

### Ghost variables — the shapes that cover most campaigns

- **Cumulative sums.** `ghost_deposited` / `ghost_withdrawn`,
  `ghost_mintedSum` / `ghost_burnedSum` — the independent ledger the
  conservation invariants check the contract against. Keep *donations*
  in their own sum (`ghost_donated`), never folded into deposits: the
  whole point is that the two flows must reconcile separately.
- **Per-actor deltas.** `mapping(address => int256)` net position per
  actor, so an invariant can ask "is *this* actor up, and by how much"
  instead of only checking global totals — global conservation can hold
  while one actor drains another.
- **Last-value / monotonic trackers.** `ghost_lastPrice` plus a latched
  `ghost_priceDecreased` flag (set inside the handler after every
  action): turns "share price never fell" into a checkable boolean
  without the invariant re-deriving history it cannot see.
- **Call and outcome counters.** Per-selector call counts plus
  attempted-vs-succeeded counts. The call summary is a coverage
  instrument: if exits early-return half the time (`maxRedeem` was 0),
  the campaign tested far less than its run count claims.

### Where each check lives

- `invariant_*` functions run after **every** call — per-call
  properties (solvency, monotonicity, bounds).
- `afterInvariant()` runs **once per run** against final state — the
  home for expensive aggregate equalities (loops over all actors,
  full-ledger reconciliation) that would tax every call.
- **In-handler asserts** for same-transaction guarantees: EIP-4626's
  preview contract (`deposit` mints ≥ `previewDeposit`, `mint` pulls
  ≤ `previewMint`, `withdraw` burns ≤ `previewWithdraw`, `redeem`
  pays ≥ `previewRedeem`) is only true *inside* the transaction, so
  the assert sits next to the call in the handler, not in an invariant
  that runs later. Consequence for configuration: handler asserts are
  swallowed as discarded calls while `fail_on_revert = false` — build
  the suite with it false, flip it true once the handler is stable, or
  the strongest checks in the suite silently never fire.

### Invariant sets by protocol type

Start from the priority list above, then instantiate per type:

- **Lending.** Global: Σ debt tokens = Σ borrows + accrued interest −
  Σ repayments (ghost-tracked); reserves + outstanding debt = deposits
  + interest; bad debt is *flagged*, never silently created. Per
  account, the Euler property (worked case in the taxonomy): **no
  account can move itself from solvent to liquidatable through its own
  non-liquidation actions** — every function that reduces a collateral
  balance or raises debt must pass through the same health check, so
  the handler surface must enumerate *all* of them, including
  auxiliary paths (donate-to-reserves, transfers of collateral tokens,
  burn/redeem exits), not just deposit/withdraw/borrow. Liquidation
  pair: no position above the threshold is liquidatable; every
  position below it is liquidatable by a third party at bounded cost.
- **Vaults / ERC-4626.** The EIP-4626 baseline set: solvency
  (`totalAssets` ≥ Σ `previewRedeem(balanceOf(actor))` over all
  actors, and the backing balance ≥ `totalAssets`); conservation
  against the ghost ledger (deposited + donated − withdrawn);
  share-price monotonicity absent an explicit loss action in the
  handler; conversions round down — both `convertTo*` round toward
  zero per the spec, so a convert round-trip never gains, and
  `previewMint(s)` ≥ `previewRedeem(s)`; the preview asserts above,
  in-handler. Add a **round-trip action** (deposit → redeem in one
  handler call; out ≤ in, always) and a **donate action** (direct
  transfer bypassing `deposit`) as first-class handler citizens.
  Trail of Bits' `crytic/properties` ships 37 ready-made ERC-4626
  properties (rounding compliance, preview differentials, and
  non-spec security properties including share inflation) — start
  there, then add the protocol's own. Caveat from the suite's author:
  if `convertTo*` are documented estimates (e.g. time-weighted),
  check against the vault's own formula, not the round-trip.
- **AMM / DEX.** The pool's invariant function (x·y=k, stableswap D)
  never decreases across a swap net of the stated fee — checked after
  *every* handler action, with standard and fee-on-transfer tokens in
  the actor set; reserves never exceed actual balances, and the
  difference is recoverable only via `skim`; LP supply = Σ LP
  balances; a swap round-trip (A→B→A) returns ≤ the input.
- **Staking / rewards.** The reward index (reward-per-token
  accumulator) is monotonic; Σ user-accrued ≤ rewards emitted per the
  ghost emission schedule; claimed-once (paid claims per actor per
  epoch = ghost claim flags); exit conservation — Σ withdrawals +
  remaining stakes = deposits + claimable rewards − documented
  slashing, with a slash/loss action in the handler if the protocol
  has one.

### The attacker-profit invariant

The single highest-leverage property across all four types: designate
one actor as *the attacker*, ghost-track their net worth in the
underlying asset across every handler action (balances + claimable
value − capital contributed), and assert it never exceeds starting
capital plus a stated dust bound unless a documented yield source
explains the difference. Inflation, rounding drain, donation desync,
AMM invariant leaks, and mispriced liquidations are all, mechanically,
"the attacker's net went up with no legitimate source" — one property
hunts the whole family while the per-type sets above localise *where*.
Foundry's optimization mode is the quantified version: an `invariant_*`
returning `int256` switches the runner to maximising that value, so
return the attacker's net profit and let the fuzzer push it upward —
the output is a worst-case extraction figure, not just a pass/fail.

### Campaign configuration

- **Runs × depth.** Total calls ≈ runs × depth (Foundry defaults:
  256 runs; invariant depth default 500, the Book's worked examples
  use 100). Depth buys *sequence* complexity (accrual, multi-step
  state); runs buy input breadth. Stateful accounting bugs are
  usually depth-starved, not run-starved — raise depth first, then
  budget long runs for final candidates; the default quick run finds
  shallow breaks only.
- **Time is a fuzz dimension.** Without `max_time_delay` /
  `max_block_delay`, interest accrual, vesting, TWAP windows, and
  cooldowns never move — time-dependent bugs are unreachable, not
  absent. Set them deliberately per protocol clock.
- **Checking cadence.** `check_interval = 1` (default) asserts after
  every call. Raising it speeds deep campaigns but can miss a break
  that restores itself between checks — a "pass" at interval N is a
  weaker claim than at 1; say which you ran.
- **The dictionary works for you.** `dictionary_weight` (default 40
  for stateless fuzz, 80 for invariant) biases inputs toward literals,
  storage values, and addresses the code itself contains — thresholds,
  role constants, magic amounts. Leave it on; boundary values live
  there.
- **Corpus discipline.** With `corpus_dir` set, Forge persists inputs
  that reached new execution edges and mutates them in later
  campaigns; use a *separate* corpus dir for invariant campaigns.
  Failure persistence (`failure_persist_dir`) is a different artifact
  — never substitute one for the other. Minimise kept corpora
  (`forge fuzz cmin`), minimise a single failing entry with `tmin`,
  replay the retained corpus deterministically in CI, and record the
  seed + corpus per ground in FINDINGS.md. Echidna's corpus obeys the
  same logic: sequences that add coverage (program counter reached,
  how execution ended, call-frame depth) enter the corpus, and rarer
  sequences are replayed and mutated more often.
- **Harness validation, before any campaign.** Echidna evaluates
  properties against the deployment state *before* sending
  transactions; a property that fails at t=0 is a property or setup
  bug, not a finding. Prove the harness can fail at all: a canary
  property that returns false must be reported as failing, and —
  stronger — seed a known bug (flip one rounding direction) and
  confirm the suite catches it. A suite that has never failed proves
  nothing.

### Failure triage — from fuzz break to finding

1. **Shrink first.** Forge shrinks failing sequences automatically
   (`shrink_run_limit`, default 5000 attempts; `tmin` for corpus
   entries). Work from the minimal sequence, never the raw one.
2. **Classify the failure before believing it.** Echidna's taxonomy
   generalises: a property that fails by *reverting* is suspect —
   handler preconditions are the usual cause; a property returning
   *false* is a state claim; an *assertion* failure inside protocol
   code is the strongest signal. In Foundry, read whether the failure
   is the invariant, an in-handler assert, or a handler revert the
   config happened to surface.
3. **Rule out the harness.** Ghost ledger wrong, bounds outside what
   any real actor can hold, setup state the deployment cannot reach
   → harness artifact; fix and re-run (see Kill signals).
4. **Apply the house bar.** The shrunk sequence must demonstrate
   extractable value (attacker-profit delta, quantified in the
   underlying) or a broken solvency/accounting invariant in the
   harness — a torn intermediate state that no external caller or
   callback can observe is an observation, not a finding.
5. **Promote to a deterministic unit PoC** — the unit PoC is the
   finding's evidence; the campaign is how we got there. Confirm
   twice, per house rule, then re-quantify on a fork at realistic
   parameters (see "Turning a fuzz break into a submission").

Echidna/Medusa notes: express the same invariants as property functions
(`echidna_*` boolean properties) or in assertion mode (`assert` inside
ordinary test functions aimed at the invariants above); the campaign knobs
map onto the Foundry ones — `testLimit` ≈ total sequences, `seqLen` ≈
depth, a fixed `sender` set ≈ the handler's actors, `corpusDir` for the
coverage corpus. Do not hand-roll standard properties: Trail of Bits'
`crytic/properties` provides 168 pre-built ones (ERC-20, ERC-4626 —
including the inflation-attack property — and fixed-point math libraries),
usable by Echidna or as plain unit tests; write only the
protocol-specific properties on top. Prefer Medusa/Echidna when the
target is already in a fuzz harness, when coverage-guided corpus reuse
across runs matters, or when the ground's own suite is Echidna-shaped.
A static-analyzer pass (Slither-class detectors) is a *lead generator*
for grounds selection, never evidence.

## DeFi economic-attack taxonomy

For each family: the mechanism, the invariant or check that exposes it,
and the PoC shape. (Drawn from public incident reproductions — the burned
map for a target must still be checked first; most of these are exactly
what prior audits looked for.)

**Oracle manipulation.** Spot price from a thin AMM pool used as truth →
move the pool, exploit the consumer, unwind. *Exposes it:* invariant that
borrowing/liquidation value uses a price the attacker cannot move within
one transaction at a profit; check for TWAP/median/liquidity depth and
staleness handling. *PoC:* fork at real liquidity, flash-fund the pool
move, quantify net profit after fees.

**Flash-loan-amplified logic.** Any check-then-act that assumes balances
or voting power are "owned" across a block. Governance votes, reward
snapshots, collateral checks that read live balances. *Exposes it:*
snapshot-at-prior-block invariants; "balance at decision time was held
for ≥1 block" reasoning. *PoC:* single-transaction borrow → act → repay
with profit or state change as the measured delta.

**Share inflation / first depositor (ERC4626).** First deposit of 1 wei,
donate a large amount directly to the vault, next depositor's deposit
rounds to 0 shares while the attacker redeems everything. *Exposes it:*
share-price sanity + "depositor receives >0 shares for any deposit above
dust, and can redeem ≥ deposit − bounded rounding" invariants; check for
virtual shares/dead shares/decimals offset. Strongest form is the
attacker-profit bound: attacker deposits, donates, victim deposits,
attacker redeems — net profit must be ≤ dust; optimization mode can
maximise that profit directly instead of waiting for a boolean break. *PoC:* three accounts, exact
wei accounting.

**Donation / direct-transfer desync.** Accounting that reads `balanceOf`
instead of an internal ledger (or vice versa) breaks when anyone donates
or when fee-on-transfer/rebasing tokens are used. *Exposes it:*
conservation invariant under a handler action "transfer tokens directly
to the contract, bypassing deposit". *PoC:* donate mid-sequence, then
settle a victim. The donation surface is wider than raw transfers: any
protocol-native auxiliary path that moves a balance outside the main
deposit/withdraw flow (donate-to-reserves, sweep, skim-to) is a handler
action too — the Euler case under Liquidation is exactly that shape.

**Rounding and precision drain.** Repeated small operations each rounding
in the user's favor (or the protocol's disfavor) compound: mint vs redeem
rounding asymmetry, per-second interest truncation, division before
multiplication. *Exposes it:* conservation invariant over many small
handler actions; assert total leakage ≤ a stated wei bound across N ops.
*PoC:* loop the micro-op in the fuzz handler; measure drift per 1,000 ops.

**Liquidation flaws.** Liquidating healthy positions (price boundary,
decimal mismatch between oracle and liquidation math), *blocked*
liquidations (dust positions, blacklisted collateral, queue DoS) causing
bad debt, liquidation incentive mispriced so cascades fail, self-liquidation
profit loops. *Exposes it:* "no position with ICR above threshold is
liquidatable" and "any position below threshold is liquidatable by a
third party at a bounded cost" invariants. *PoC:* boundary positions at
±1 wei of collateral around the threshold.

*Worked case — Euler Finance (13 Mar 2023; ~$197M extracted, later
returned).* `donateToReserves` — added by eIP-14 to *fix* an inflation
issue — burned a user's eTokens into the reserve balance without calling
`checkLiquidity`, the health check every other collateral-reducing path
in the contract (transfers included) did call. The attacker flash-loaned
capital, built a leveraged position, donated ~100M eDAI to reserves, and
left their own account insolvent *without any revert*; a second contract
then self-liquidated the position at Euler's variable liquidation
discount, extracting collateral and leaving bad debt. Two lessons for
campaign design: the catching property is per-account and negative —
"no account moves itself from solvent to liquidatable via its own
non-liquidation actions" — and it only fires if the handler surface
includes the auxiliary path; a handler wrapping just
deposit/withdraw/borrow/repay would have certified this protocol clean.
Newly added "fix" functions are the highest-priority handler surface
there is. (Root cause per Omniscia's technical post-mortem and
SlowMist's analysis; verified by Sherlock; Euler Labs confirmed the
check belonged in `donateToReserves`.)

**AMM invariant violations.** Custom pool math that doesn't preserve
k (or the stableswap invariant) under fee, rounding, or edge reserves;
`skim`/`sync` asymmetries; pair token assumptions (fee-on-transfer tokens
in vanilla pools). *Exposes it:* pool invariant checked after every swap/
mint/burn in the handler, with both standard and fee-on-transfer tokens.
*PoC:* sequence ending with reserves' product (or value) increased for the
attacker at no cost.

**Read-only reentrancy & cross-function state.** A view function (price,
share value) read by another protocol *during* a callback, while state is
mid-update. *Exposes it:* "external consumers reading our price during
any callback see the pre- or post-state, never a torn state" reasoning;
handler with a malicious receiver/token hook. *PoC:* hook token or
receiver that queries the price inside the callback and acts on the tear.

**Governance capture.** Flash-borrowed voting power, proposal execution
without delay, quorum counted from live balances, timelock bypass via
emergency paths. *Exposes it:* voting-power snapshot invariants and
"no proposal executes within its delay" checks. *PoC:* borrow → propose/
vote → execute attempt in one block.

**Bridge accounting mismatch.** Lock/mint or burn/release ledgers drifting
via fees, partial failures, replayed messages, or wrong-chain/wrong-token
mapping. *Exposes it:* cross-domain conservation — total minted on B ≤
total locked on A, per token, at all times. *PoC:* local two-ledger model
with the message handler fuzzed for replays and reordering.

**Access-control & initialization (economic consequences).** Uninitialized
implementations/proxies, reinitializers, role grants reachable via
upgrade or migration paths. *Exposes it:* access-control invariants plus
a deployment-state checklist on the fork (is the *deployed* instance
initialized, who holds roles *now*). *PoC:* fork-state reads first; local
deployment second.

## Turning a fuzz break into a submission

1. Minimize the sequence; identify the single root cause (if the break
   needs three independent oddities, expect the triage gate to kill it).
2. Re-quantify on a fork at realistic parameters/TVL — fixture-scale-only
   breaks are mechanism claims and must be argued as such.
3. Root-cause-check against the burned map: economic patterns are the most
   duplicated class in DeFi — a pattern match to a published finding on
   *this* codebase is a duplicate; the same pattern on *unaudited new
   code* is the opportunity.
4. Hand off to `agentic-bug-hunter-web3` for the platform gate, 7-question
   gate, and report writing.

## Kill signals

- Invariant "breaks" only because the handler's ghost accounting is wrong
  → fix the harness, not the protocol; never report a harness artifact
- Break requires the fuzzer's unrealistic bounds (infinite actors,
  unbounded amounts nobody can hold) → re-bound and re-run before believing
- Drift is bounded dust with no compounding path → record as observation
- Property fails in the deployment state before any call → the property
  or the setup is wrong (both runners evaluate properties at t=0); fix
  the harness before spending campaign budget
- Break appears only at `check_interval` > 1 and does not reproduce as a
  per-call break at interval 1 → artifact of sparse checking unless the
  torn state is externally readable mid-sequence
- Pattern matches the target's own audit history → duplicate

## References

- Foundry Book, invariant testing — https://getfoundry.sh/forge/invariant-testing
  (repo: https://github.com/foundry-rs/book)
- Trail of Bits, Building Secure Contracts — program analysis (Echidna/
  Medusa) and Not So Smart Contracts: https://github.com/crytic/building-secure-contracts
- Incident reproduction archive (patterns only — never execute):
  https://github.com/SunWeb3Sec/DeFiHackLabs
- Foundry, fuzz corpus workflow (coverage corpus vs failure persistence,
  `cmin`/`tmin`, CI replay): https://www.getfoundry.sh/guides/fuzz-corpus
- Foundry, testing config reference (fuzz/invariant defaults — runs,
  depth, dictionary weights, check_interval):
  https://www.getfoundry.sh/config/reference/testing
- Trail of Bits, Echidna FAQ (coverage definition, corpus mechanics,
  failure causes): https://secure-contracts.com/program-analysis/echidna/frequently_asked_questions.html
- Trail of Bits, crytic/properties — 168 reusable properties for ERC-20,
  ERC-4626, and math libraries (2023):
  https://blog.trailofbits.com/2023/02/27/reusable-properties-ethereum-contracts-echidna/
- ERC-4626 invariant suite — practitioner suite whose five invariants and
  in-handler preview asserts are taken from EIP-4626's stated guarantees
  (Schiller, defidata.dev):
  https://www.defidata.dev/writing/erc4626-invariant-testing-foundry
- Euler Finance exploit, root-cause record: Omniscia, technical
  post-mortem (2023-03-13); SlowMist, analysis (2023-03-15); Sherlock,
  root-cause verification. Read in this pass via the firms' published
  analyses as carried in incident coverage; Euler's own retrospective
  page no longer resolves (404 on 2026-11-14), so no claim here rests on
  it alone.
