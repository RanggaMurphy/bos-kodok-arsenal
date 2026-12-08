---
name: non-evm-l1-audit
description: Use when auditing a non-EVM blockchain codebase for bounty — Go or Rust L1/protocol code (XE-style ed25519 chains, Cosmos SDK chains, Substrate, Solana programs) — with a static-analysis-first workflow: determinism hazards, panic/DoS surface, signature-verification edges, integer and accounting flaws, account-model validation. Trigger on "audit this Go chain", "Rust protocol audit", "Cosmos audit", "non-EVM", "L1 codebase", "XE", "Solana program audit", "static analysis first".
---

# Non-EVM L1 / Protocol Codebase Audit (Go & Rust, static-first)

For chains where there is no EVM, no Foundry fork, and often no deployed
contract to probe — the codebase *is* the target (XE Network class: Go,
ed25519, block-lattice; Cosmos SDK chains; Substrate/Rust; Solana
programs). Methodology cherry-picked and rewritten from sources statically
audited on 2026-11-12 (see `~/workspace/custom-skills/ADOPTIONS.md`): OWASP
Go Secure Coding Practices / Go-SCP (CC BY-SA 4.0), ANSSI's secure Rust
guide (Open Licence 2.0), and the non-EVM sections of Trail of Bits'
`building-secure-contracts` — Not So Smart Contracts for Cosmos, Solana,
Substrate, Cairo (AGPL-3.0, methodology only). **Text only — nothing from
any source repo was installed, built, or run.** Deepened in Round 4
(2026-11-14) from primary sources read first-hand that day: Cosmos SDK
ADR-027 (deterministic protobuf serialization), the official CometBFT
mempool documentation, and the Cosmos core teams' Dragonberry /
Elderflower retrospective (Oct 2022). The one case not re-read at its
primary page this round is labelled as such where it appears.

Pairs with `agentic-bug-hunter-web3` (shared discipline: recon, burned
map, evidence standards, user submits) and `web2-api-bug-hunter` §4 (the
node/API dynamic-testing rules — testnet-only, no load testing — which
apply unchanged here).

## Operating principles

1. **Static-first.** Most L1 findings are provable from the code plus a
   local unit test. Read → hypothesize → prove locally (unit test, native
   fuzzer, or a local node) → only then confirm on testnet if the program
   allows and the proof needs it. Mainnet is never a test environment.
2. **Consensus is the severity ruler.** In L1 code, a bug that makes
   honest nodes disagree (state divergence, nondeterminism) or stop
   (panic on untrusted input) outranks a bug that merely loses one user
   money. Map every candidate to: chain halt / fork / invalid state
   accepted / funds lost / single-user nuisance — in that order.
3. **Untrusted input reaches consensus code.** Transactions, peer
   messages, and RPC params are attacker-controlled and are processed by
   every node. Any panic, unbounded allocation, or quadratic loop on that
   path is a network-level DoS candidate, not a style issue.
4. **The burned map is advisories + dependency CVEs.** Prior audits,
   the project's own security advisories, and RustSec/Go vulnerability
   database entries for its dependency tree are the duplicate map; a
   known-CVE dependency at a vulnerable version in the lockfile is a
   lead, and its absence after a claimed upgrade is a remediation check
   (same discipline as claimed-fix verification in the web3 skill).
5. **Invariants before instances.** Before grepping for bug patterns,
   write down the chain's consensus-critical invariants — supply
   conservation, sequence/nonce monotonicity, exactly-once processing
   of each transaction/packet/effect, byte-identical outputs from every
   code path that can execute the same transition, soundness of every
   proof a verifier accepts — and locate the code that is supposed to
   enforce each one. A pattern hit inside enforcement code outranks ten
   hits elsewhere, and an invariant with no identifiable enforcement
   point is itself a lead. The canonical cases are invariant failures,
   not pattern failures: Dragonberry was a proof system whose spec
   never defined soundness (below); the Solana durable-nonce halt was
   a transition with two disagreeing execution paths (below).

## Workflow

### 1. Codebase mapping (before bug hunting)

- [ ] Layer inventory: consensus/state-transition, state store & pruning,
      mempool/admission, networking/P2P, RPC/API server, wallet/key
      handling, genesis/upgrade machinery — note which layers process
      untrusted input and which run identically on all nodes
- [ ] Determinism surface: anywhere consensus-relevant computation touches
      map iteration, floating point, wall-clock time, randomness, goroutine
      scheduling, or external I/O
- [ ] Trust boundaries: signature verification points, checkpoint/finality
      logic, light-client proofs, bridge/oracle inputs
- [ ] Build/test baseline from the project's own instructions, in a work
      copy; record pre-existing failures honestly (house rule)
- [ ] Dependency inventory: lockfile versions vs RustSec advisory DB /
      Go vuln DB — list known-vulnerable deps as leads, not findings
- [ ] Invariant inventory: for each consensus-critical invariant
      (principle 5), the file/function that enforces it — or mark it
      "unenforced", which is a lead, not a footnote
- [ ] Replay/identity surface: what makes a tx, packet, or message
      unique (sequence, nonce, chain-ID, blockhash domain), where
      uniqueness is checked, and whether that check is atomic with the
      state change it protects
- [ ] Feature-gate map: runtime features and upgrades activated by
      height, vote, or config, and every place two code paths (legacy
      vs new handler, feature on/off) can execute the same transition —
      those paths must agree exactly, and the rollout window is when
      they don't

### 2. Static-analysis pass (leads, not findings)

Run the ecosystem's standard analyzers over the work copy and triage
output into the grounds list. Analyzer hits are hypotheses — each needs a
code-level proof before it is a candidate.

- **Go:** `go vet`; staticcheck-class checks (unused error returns,
  suspicious conversions); gosec-class rules (weak crypto, unsafe blocks,
  file/SQL injection in tooling); race detector on the project's own test
  suite for non-consensus components.
- **Rust:** clippy lints (arithmetic, panic-prone patterns); `cargo audit`
  against the RustSec DB for the dependency inventory; grep-driven review
  for `unsafe` blocks, `unwrap()`/`expect()`/indexing on untrusted data,
  and `as` casts between integer widths.
- **Both:** taint-trace by hand from each untrusted entry point (tx
  decode, peer message decode, RPC handler) to the first panic-able or
  state-mutating operation.

**Grep layer (pattern leads — the reachable path is still the proof).**
Search strings find suspects, never findings: log file:line for every
hit in consensus-reachable packages, then trace to untrusted input
before promoting any of them.

- Go, consensus/state packages first: map iteration feeding writes or
  hashes (`for … range` over a map-typed value); `time.Now(` and any
  `rand.` source inside handlers or blockers; float conversions on
  amounts; division on untrusted denominators (div-by-zero plus
  rounding direction); `go func` closures capturing shared maps or
  counters (data race — and in CometBFT `app`-mempool targets the
  application's own mempool code is concurrent *by contract*, so the
  app inherits this review); `panic(`; type assertions without the
  `, ok` form; index expressions on decoded lengths; error returns
  ignored (`_ =`) or shadowed on consensus paths. Twin-path check: a
  validation call present in the DeliverTx path but missing in its
  CheckTx/ante/wrapper twin is a finding shape, not a style nit — the
  Elderflower bug (below) was exactly a missing validation call on one
  message path.
- Rust, node/consensus crates first: `unwrap()` / `expect(` / `panic!`
  on decode and admission paths; indexing into vectors sized by input;
  every `unsafe` block read in full (name the invariant it assumes and
  who can break it); `as` casts narrowing amounts or indices;
  arithmetic without `checked_`/`saturating_` where values are
  untrusted (release builds wrap silently — debug-mode tests will not
  show it); `HashMap` iteration feeding state or hashes; `SystemTime`
  reads in logic that must agree across nodes; two-mutex lock ordering
  in P2P/mempool code (deadlock is a halt with no panic to grep for).

### 3. Bug-class checklists

**Determinism hazards (fork risk).**
- Go: iteration over maps feeding state hashes, consensus votes, or
  store writes; float arithmetic in fees/rewards; `time.Now()` inside
  state transitions instead of block time; randomness from non-seeded or
  node-local sources.
- Rust: `HashMap` iteration in state-machine code (vs `BTreeMap`),
  floating point in consensus paths, system-time reads in handlers.

**Panic / halt surface.**
- Go: unchecked type assertions, slice indexing, nil derefs, integer
  division by zero, `panic()` in library code — all reachable from a
  crafted transaction or peer message that passes admission checks.
- Rust: `unwrap`/`expect`/panicking index/`checked` arithmetic missing
  on user-controlled amounts in program or node handlers. In on-chain
  Rust programs a panic is usually just a failed transaction; in node
  code it is a halt — the same line has different severity by layer.

**Integer and accounting flaws.**
- Go: silent overflow in `int64`/uint arithmetic on amounts, fees,
  stakes (Go does not trap); truncation in coin conversions between
  denominations.
- Rust: debug-vs-release overflow behavior differences (a build deployed
  in release wraps where tests in debug panicked), `as` casts narrowing
  amounts, missing checked math in reward/fee distribution.
- Both: supply conservation (minted − burned = circulating), fee
  rounding direction consistency, dust accumulation in distribution
  loops, first/last participant edge cases in pro-rata splits.

**Signature and key handling.**
- ed25519: verification accepting non-canonical or malleable signatures,
  missing domain separation (same signature valid across chains,
  message types, or testnet/mainnet), batch-verification fallbacks that
  skip failures, public-key parsing accepting identity/small-order
  points where the scheme forbids them.
- Missing signature checks on privileged messages; replay protection
  absent (no nonce/sequence/chain-ID binding) on transactions or
  off-chain signed messages; key derivation from low-entropy inputs in
  wallet code.

**State-machine / handler logic (Cosmos-style and custom L1s).**
- Handler authorization: who may call each message handler, and is the
  signer checked against the account being debited (the classic
  missing-signer-check class)?
- Begin/end-blocker logic: ordering assumptions, unbounded iteration
  over all accounts/positions per block (gas/DoS growth), hooks that
  can fail silently.
- Store iteration while mutating; prefix-store boundary errors leaking
  one module's state into another's; genesis import/export asymmetries
  (state that exports but doesn't re-import = chain-upgrade loss).
- Upgrade/migration handlers: state migrations that skip validation,
  version checks missing, store-key renames orphaning balances.
  Deepened: migration code runs once, on real state, often with
  relaxed checks and no test data of production shape — verify it
  validates preconditions instead of assuming them and aborts loudly
  rather than committing a half-migrated store (a committed partial
  migration is worse than a halt). Check the migration enumerates
  *all* store prefixes including legacy ones, that orphaned/legacy
  state has a defined fate, and that genesis export→import on the new
  version round-trips the invariants (supply, sequence counters,
  pending queues) on realistic state — "the node starts" is not the
  proof. During mixed-version rollout, the new binary must reject
  old-format inputs cleanly (halt-safe), never process them
  differently (fork).

**State-transition & replay review method (walk one asset end-to-end).**
Pick one asset or packet type and read only the code that runs
identically on all nodes, in execution order: admission → CheckTx/ante
→ handler → begin/end-block hooks → commit. At each step ask three
questions. (1) *Twice?* — what stops this exact input being processed
twice: the uniqueness check must be atomic with the state change it
protects; a sequence checked in CheckTx but consumed in the handler
under different rules is a split, not a check. (2) *Half?* — when the
input fails after partial processing, what was already written (nonce
consumed? fee taken? packet marked received? escrow debited?):
failure semantics are the least-reviewed code in any L1 and the first
place implementations diverge. (3) *Two ways?* — can the same logical
transition execute under two code paths (feature gate on/off, legacy
vs new handler, regular vs special-case tx type) whose outputs can
differ? Case (mechanism per Solana Labs' June 2022 outage report,
quoted verbatim in press coverage — the primary page was not re-opened
in the Round 4 pass, so treat the citation as secondary): a durable-
nonce transaction that was processed as a regular transaction and
failed was resubmitted before its nonce was consumed; nodes produced
different outputs for the same block, consensus failed, and the chain
halted ~4.5 hours until the feature was disabled network-wide. The
audit translation: for every special transaction type, diff its
state effects against the regular path on the fail-and-resubmit
sequence specifically. Finally, walk the *negative* transitions —
timeout, error acknowledgement, refund, unbond-early — with the same
rigour as the happy path; they carry the same value and a fraction of
the review attention.

**Serialization & encoding pitfalls (protobuf / amino / borsh / SCALE).**
Plain protobuf is not canonical, and that is a consensus property, not
a trivia point. Cosmos SDK ADR-027 (read first-hand) exists because a
protobuf document has practically unlimited valid encodings: fields
may appear in any order, default values may be present or omitted,
repeated scalars may be packed or not, and varints carry ignored high
bits — 6 bits of malleability when decoding into an int64, 38 into an
int32. Wherever bytes are hashed, signed, or deduplicated, accepting
non-canonical bytes buys concrete attacks: the same logical
transaction under two byte representations gets two hashes, defeating
seen-caches and replay dedup; a signature verified over a
re-serialization does not bind the bytes actually processed; map-typed
fields near signed or hashed bytes are worse (protobuf map order is
implementation-defined — ADR-027 v1 rejects maps outright in signed
documents). Review moves: does the consensus decoder reject
unknown/extra fields or silently ignore them (mixed-version nodes
then disagree about a transaction's contents)? Are there two live
encodings of one type (amino JSON for signing vs protobuf for state)
that can diverge on zero values — remembering that after decode,
"unset" and "explicitly set to default" are indistinguishable, so any
logic reading a defaulted flag as meaningful is suspect? Same class,
other stacks: trailing bytes accepted after decode, enum variant
indices out of range, length prefixes trusted before allocation
(decode-time DoS), and store bytes written under one encoding version
read back after an upgrade under another (see migration hazards).

**Proof-verification boundaries (light clients, IBC, bridges).**
Every proof verifier imports a soundness assumption about its proof
format; the audit question is whether the implementation validates
proof *structure*, or merely checks the proof against the scheme's
own internal rules. Dragonberry (Oct 2022; core teams' retrospective
read first-hand): the ICS-23 specification "lacks a definition of
soundness", so a crafted *absence* proof was accepted by IBC —
forging a packet timeout, which escalates to an ICS-20 double-spend
(refund on the sending chain while the packet is treated as received
on the other); all ICS-20 escrow across Cosmos chains was exposed
until the patch (extra structural validation of ICS-23 IAVL proofs)
shipped in Cosmos SDK v0.45.9. Its sibling Elderflower, found in the
same week: the Authz message pipeline in SDK v0.44–0.46 was missing
the `ValidateBasic()` call, allowing invalid state transitions with
inflation/theft potential — the pipeline step everyone assumed ran,
on a path nobody re-checked. Review moves: existence and absence
proofs sharing one code path (absence is where forgeries live);
degenerate proofs (empty tree, single leaf, leaf == root); batch
proofs where an invalid element can be skipped rather than failing
the batch; a membership proof checked against a key/path other than
the one queried; verification against a root or commitment the
prover influenced; and, for every handler, confirming the validation
call exists on *this* path — wrapped/nested messages, governance-
executed messages, and legacy encoding paths are where it goes
missing.

**Account-model programs (Solana-style).**
- Missing signer checks, missing owner checks on accounts passed in,
  account confusion (substituting a lookalike account), PDA seed
  collisions or bump misuse, arbitrary CPI with user-supplied program
  IDs, reinitialization of live accounts, closing accounts without
  lamport/rent safeguards. (Class list cross-checked against Trail of
  Bits' Solana material; every instance still needs code-level proof.)

**Mempool / admission / P2P.**
- Admission checks cheaper to bypass than to perform (signature verified
  after expensive work, no fee/size sanity before allocation), duplicate
  or malleable transactions occupying the mempool, peer messages with
  unbounded lengths/counts decoded before limits are enforced, eclipse-
  friendly peer selection. Dynamic confirmation belongs to
  `web2-api-bug-hunter` §4 rules — single crafted inputs, local node
  first, never volume against shared networks.
- Triage by attacker cost vs node cost, in this order: (1) bytes-in →
  allocation before any limit is enforced (length/count prefixes);
  (2) admission asymmetry — node work performed per junk input before
  the first check the attacker can fail (decompression, proof
  verification, store lookups, re-sorting ahead of the signature gate
  is free amplification); (3) state that junk can pin — mempool slots,
  seen-caches, peer slots, recheck queues; (4) work repeated per block
  — anything the mempool re-runs every height converts one admission
  into a permanent tax.
- CometBFT mechanics worth checking in any Cosmos-class target
  (official mempool docs, read first-hand): in the default `flood`
  mempool, `CheckTx` runs while holding the ABCI connection lock that
  consensus operations (`PrepareProposal`, `FinalizeBlock`) also need,
  and after every committed block the node rechecks *all* remaining
  transactions under that lock — so expensive application CheckTx
  (store reads in ante handlers, multiple signature verifications, any
  proof verification at admission) turns external transaction spam
  into consensus stall with no single transaction being invalid.
  Audit what the target's CheckTx actually executes; proof checks at
  admission are a red flag. In the `app` (Krakatoa) mempool the
  application owns mempool state and `InsertTx` is invoked
  concurrently from multiple goroutines with the application
  responsible for its own synchronization — the Go race review above
  then applies to the app's mempool code itself, and assumptions that
  "the engine serializes admission" no longer hold.

### 4. Proving a candidate

- Preferred proof, in order: (1) a failing unit/integration test in the
  project's own harness demonstrating the impact; (2) a native fuzz
  crash/panic (Go `testing.F`, Rust cargo-fuzz-style property) with the
  minimized input; (3) a local single-node run processing the crafted
  input; (4) testnet confirmation — only where the program explicitly
  allows it and the impact is reproducible without touching others.
- Quantify in consensus terms: does one crafted transaction halt every
  node, fork nodes running different versions, or only waste the sender's
  fee? Run the proof twice; record exact inputs and versions (house rule).
- For invariant and encoding candidates the proof is a *differential*:
  run the same crafted input through the two paths, versions, or
  configurations (feature on/off, CheckTx vs DeliverTx twin, canonical
  vs non-canonical encoding, pre- vs post-migration state) and show
  divergent state roots, or one side accepting what the other rejects.
  A single path doing something "weird" is an observation; the
  divergence is the finding.
- Duplicate-check against advisories, prior audits, **and** the dep-CVE
  inventory before believing novelty.

## Kill signals

- Panic path reachable only by a privileged operator or only in
  non-consensus tooling → downgrade to its real layer
- Nondeterminism that never reaches hashed/committed state → observation
- Overflow that requires amounts exceeding total supply by orders of
  magnitude → no realistic path, kill
- Finding is a vulnerable dependency the project doesn't actually call
  (dead code path) → not exploitable here, record and move on
- Behavior is documented protocol design (dev docs, specs, prior audit
  acknowledgements) → known issue, ineligible

## References

- OWASP Go-SCP — https://github.com/OWASP/Go-SCP
- ANSSI, Guide to develop secure applications with Rust —
  https://github.com/ANSSI-FR/rust-guide (read online; do not follow its
  build-from-source instructions as part of this skill)
- Trail of Bits, Not So Smart Contracts (Cosmos / Solana / Substrate /
  Cairo) — https://github.com/crytic/building-secure-contracts
- RustSec Advisory Database — https://github.com/RustSec/advisory-db
  (dependency duplicate map for Rust targets)
- Solana account-model examples (reference only — no license stated in
  repo; classes cross-checked against the ToB material above):
  https://github.com/coral-xyz/sealevel-attacks
- Cosmos SDK ADR-027, Deterministic Protobuf Serialization —
  https://docs.cosmos.network/sdk/v0.50/build/architecture/adr-027-deterministic-protobuf-serialization
  (Round 4, read first-hand)
- CometBFT mempool documentation (flood / nop / app mempools, ABCI
  lock and recheck behaviour) — https://docs.cosmos.network/cometbft/latest/docs/core/mempool
  (Round 4, read first-hand)
- Cosmos core teams, Dragonberry & Elderflower retrospective (Oct
  2022) — https://forum.cosmos.network/t/cosmos-sdk-ibc-vulnerability-retrospective-security-advisories-dragonberry-and-elderflower-october-2022/8735
  (Round 4, read first-hand)
- Solana Labs, 06-01-22 Mainnet Beta outage report (durable nonce) —
  mechanism cited from the report as quoted in press coverage; the
  primary page was not re-opened in the Round 4 pass, so the case is
  labelled secondary where it appears in this skill.
