---
name: erc4337-account-abstraction-audit
description: Audit methodology for ERC-4337 smart accounts and their composition seams — validateUserOp signed-data coverage (userOpHash vs partial signing, gas-field binding), validationData packing and validAfter/validUntil slicing, prefund and error-path accounting, validation-phase state and ERC-7562 storage rules, paymaster validate/postOp splits, ERC-1271 domain binding, factory/initialization and ERC-7702 races. Use when a target is a 4337 module, smart account, paymaster, or signer composition (e.g. Safe 4337 Module against EntryPoint v0.7), or whenever a hunt touches UserOperations, bundlers, or account abstraction. Not for generic EVM logic bugs (use agentic-bug-hunter-web3) or the WebAuthn signature layer itself (use webauthn-passkey-verifier-audit).
---

# ERC-4337 Account Abstraction Audit

The unit of audit is not the account contract alone — it is the **composition**:
account × EntryPoint × signer scheme × (optional) paymaster. Most real findings
live on the seams, where one component assumes the previous one checked
something it did not. Audit the seams first, the module body second.

## 1. Mental model — what is actually enforced where

- The EntryPoint is the trust root. It computes `userOpHash` (binding every
  UserOperation field except the signature, plus the EntryPoint address and
  chain id), drives validation then execution, and settles gas. It does **not**
  enforce your business logic.
- Validation and execution are separate phases, and **all validations in a
  bundle run before any execution**. Anything validation "remembers" for
  execution can be clobbered by another operation's validation.
- Bundler rules (ERC-7562: opcode bans, storage-access limits, reputation)
  are **off-chain policy**, enforced by bundlers at simulation time, not by
  the EntryPoint on-chain. A behaviour that only a bundler rule forbids is
  not an on-chain finding; a behaviour the EntryPoint itself permits is.
- Once `validateUserOp` returns success, the account pays for gas even if
  execution reverts. "We revert later" is not a defence anywhere in this
  system — it is a billing commitment.

## 2. Signed-data coverage — the first seam

- The signature must be verified against the EntryPoint-supplied
  `userOpHash`, or against a digest that provably covers the same field set.
  Any narrower digest is a candidate: enumerate exactly which fields sit
  outside it (callData only? no nonce? no paymaster fields?).
- The gas fields are the classic omission: `preVerificationGas`,
  `verificationGasLimit`, `callGasLimit`, `maxFeePerGas`,
  `maxPriorityFeePerGas`. An unsigned gas field is a lever a bundler or
  frontrunner can inflate in transit; `preVerificationGas` is the easiest
  direct ETH extraction because it reimburses the submitter. If a design
  deliberately leaves a field unsigned, it must cap and sanity-check it in
  validation — probe the caps, not just the signature.
- Probe set: take a valid signed operation and mutate one unsigned field at
  a time (nonce, each gas field, paymaster, initCode). Each mutation the
  account still accepts is a finding candidate; grade by what the mutation
  buys (replay, overcharge, sponsorship theft).

## 3. validationData packing and the time-range seam

- `validateUserOp` returns a packed word: authorizer address (low 20 bytes;
  0 = valid, 1 = signature failure), then `validUntil`, then `validAfter`
  (6 bytes each; 0 = unbounded). Hand-rolled packing invites swapped
  time fields and authorizer confusion — prefer the reference packing
  helper, and diff any custom packing against it byte by byte.
- **Return 1, don't revert, on signature mismatch.** Reverting on a bad
  signature breaks aggregator/bundler semantics and can be a griefing or
  mis-billing vector; reverting is for structural errors only.
- Composition trap (the Safe 4337 pattern, generalised): when an account
  module slices `validAfter`/`validUntil` out of the *signature bytes*
  before handing the blob to a core signature checker, the sliced bytes are
  only meaningful for the signature encodings the slicer expects. Probe
  every other encoding the core checker accepts — contract signatures
  (v = 0), approved-hash flows, multi-signature blobs — and ask what the
  bytes at offsets [0:6] and [6:12] mean in *those* layouts. A layout where
  payload bytes land in the time window can smuggle an expired or
  not-yet-valid operation, or wrongfully time-lock a valid one.
- Check the time-range semantics against the audit corpus before hunting:
  in mature codebases parts of this surface are already
  acknowledged-by-design (e.g. Safe's Ackee W2/I4). Documented behaviour
  dies at the known-issue gate, not in the lab.

## 4. Validation-phase state and storage

- Validation must not write account state that execution later trusts
  (cached signer, cached approval). Batch semantics make it exploitable:
  a second operation's validation overwrites the first's cache before
  either executes. Grep `validateUserOp` and everything it calls for
  SSTORE; any hit needs a userOpHash-keyed, deterministically cleared
  justification — and "prefer persisting nothing" is the default verdict.
- Validation also runs under ERC-7562 storage rules in simulation:
  reads/writes outside the account's own associated storage can make
  operations un-includable (a liveness finding against the account design)
  even though the EntryPoint would accept them on-chain. Stateless
  validation libraries exist precisely to satisfy this — when a target's
  validation path touches foreign storage, map exactly which slots and
  grade the DoS honestly (bundler-dependent, usually Low).

## 5. Prefund and error-path accounting

- Trace `missingAccountFunds`: who tops up the EntryPoint deposit, from
  whose balance, and is the amount the account *signed for* the amount it
  can be *charged*? Overcharge variants hide in asymmetric paths.
- Error paths are accounting paths. Where an account wraps execution in
  an error-bubbling helper (Safe's `executeUserOpWithErrorString` shape),
  probe long-returndata reverts, revert-in-callee with partial state
  change, and operations whose inner call fails after consuming value —
  the question is always whether the account can be made to pay beyond
  its signed limits or lose funds to a path the happy path forbids.
- Paymasters: never let core invariants ride on `postOp`. `postOp` can
  revert (bad state, arithmetic, external calls), and its revert does not
  undo the payment made during validation. The known drain shape: a
  paymaster pays the EntryPoint from a shared pool in validation, tries
  to charge the user back in `postOp`, and the attacker forces `postOp`
  failure during execution (e.g. by withdrawing from the pool) —
  repeatedly, until the pool is empty. Sound designs debit a per-user
  escrow during validation and treat `postOp` as minimal, bounded,
  non-reverting bookkeeping. Audit any paymaster against that standard:
  sponsorship decision must consider target, selector, and gas limits —
  not sender identity alone — and per-user spend must be settled before
  execution begins.

## 6. Execution entry points and module management

- Every fund-moving entry point must be gated to the EntryPoint (and to
  the account itself for administrative paths). An ungated `execute` is
  a full drain — this is the single most common critical in the class.
- Module/validator installation and removal are owner-grade operations:
  check they require the same authority as changing owners, and that a
  module cannot install another module. In modular accounts (ERC-7579
  shapes), audit each module type's install path separately.
- When the account delegates validation to a signer module, the module's
  own entry points inherit the account's authority — audit the module
  with the account's privilege, not its own.

## 7. ERC-1271 composition

- `isValidSignature` must bind the signature to **this account and this
  chain**: wrap the hash in an EIP-712 domain whose verifying contract is
  the account. A raw-hash recovery check replays across every account
  sharing the owner key, and across chains.
- Enforce the exact magic value (`0x1626ba7e`) on success; anything else
  is failure, including "truthy" returns.
- Mandatory negative tests: same signature against a sibling account with
  the same owner; same signature on a fork/other chain id; same signature
  after an owner or nonce change. All three must fail.
- Cross-context probe: where one signer serves both the 4337 validation
  path and the 1271 path, compare the two digest constructions field by
  field — structurally colliding hashes across contexts are a reuse
  candidate (see the passkey skill for the WebAuthn instance of this).

## 8. Factories, initialization, ERC-7702

- Counterfactual accounts: who can trigger deployment, with what init
  data, and can deployment be frontrun with attacker init data? An
  `initialize` callable on a fresh proxy before the intended owner's
  first operation is an ownership takeover.
- Implementation-instance takeover: if the shared implementation/logic
  contract can itself be initialized, upgraded, or destroyed by an
  arbitrary caller, every proxy pointing at it is bricked or captured.
  Check the implementation's own initialization state, not just the
  proxies'.
- ERC-7702: a delegated EOA runs account code in its own context, which
  re-opens the initialization race — an attacker who spots the delegation
  frontruns `initialize` and becomes owner. The sound pattern is init
  gated to `msg.sender == address(this)` plus a zero-owner check,
  single-use. Any 7702-compatible account without the self-call gate is
  a candidate.

## 9. Validation-input griefing

- Signature blobs are attacker-sized input consumed during validation,
  which the account pays for. Unbounded iteration over signature arrays,
  unchecked blob lengths, and padding-tolerant parsers are gas-grief
  surface (Safe has a paid Low for exactly this against core signature
  checking). Probe maximum-size and adversarially padded inputs and
  measure who pays.

## Kill signals — stop and re-grade before investing lab time

- The "bug" is enforced only by bundler policy (ERC-7562), mempool rules,
  or a specific bundler's simulation — not by the EntryPoint on-chain.
- The target is a module but the flaw lives in the EntryPoint itself
  (or vice versa) — scope decides whose bug it is; check the program's
  enumerated contracts first.
- The behaviour is already in the target's audit corpus as Fixed or
  Acknowledged, or in its past-bounties list (Safe's corpus is the model:
  screen literally, by root cause and function, before any lab work).
- Impact reduces to "operations cost more gas than ideal" with no path
  to charging beyond signed limits — that is the griefing Low band at
  best; do not dress it as an accounting bug.

## Sources (method, rewritten — no text or code copied)

- Trail of Bits, "Six mistakes in ERC-4337 smart accounts" (Mar 2026) —
  read in full: access control, gas-field binding, validation state,
  ERC-1271 replay, postOp economics, 7702 init race.
- EIP-4337 and ERC-7562 (public standards) — userOpHash construction,
  validationData packing, simulation rules.
- yAudit, "Security notes on ERC4337 and smart wallets" — pattern corpus
  of real audit issues (implementation destruction, paymaster replay,
  handleOps griefing). Corpus only: re-verify any specific case against
  its primary write-up before citing it in a report.
- Safe Foundation prepass corpus (house, `~/workspace/ef-bnb-prepass/SAFE.md`)
  — paid seam precedents and acknowledged items for the Safe 4337 Module.
