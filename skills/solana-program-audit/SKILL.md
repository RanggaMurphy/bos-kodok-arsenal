---
name: solana-program-audit
description: Use when auditing Solana programs (Anchor, native Rust, or Pinocchio) for authorized bug bounties or security review — the Sealevel account-model class: missing signer/owner checks, type cosplay, arbitrary CPI, PDA validation and canonical bump, reinitialization and revival, sysvar spoofing, plus the modern layers (oracle staleness/confidence, Token-2022 extension screening, donation/forced-balance accounting, durable-nonce replay on admin instructions, upgrade authority, off-chain trust boundary of events/keepers/fee payers). Static-first: account-struct scan, instruction-body scan, invariant pass. Trigger on "Solana audit", "Anchor audit", "Sealevel", "PDA bug", "Solana program review", "Pinocchio", "audit program Solana".
---

# Solana / Anchor Program Audit

House skill, written 2026-11-16 as original prose from sources read
first-hand that day (see `~/workspace/custom-skills/ADOPTIONS.md`,
Round 8): the Solana Foundation's official program+client security
checklist (solana-foundation/solana-com), two community audit
skills surveyed in full (gabrielkoerich's 66-vector taxonomy;
agentic-reserve's Sealevel checklist — both unlicensed, so nothing
was copied; the taxonomy below is re-derived and re-worded), and
the Trail of Bits six-pattern framing (arbitrary CPI, PDA
validation, owner/signer checks, sysvar spoofing).

Why this needed its own skill: our EVM instincts actively mislead
here. There is no `msg.sender`, no implicit caller identity, no
contract storage — **the caller supplies every account the
instruction will touch**, and the program's whole security job is
validating that supply. Assume the attacker controls every account
passed in, every instruction argument, transaction ordering, and
the CPI call graph. Every check the program skips is a check the
attacker performs for it, in reverse.

## Step 0 — framework triage (protections differ by stack)

- **Anchor**: protections exist *only* where the correct types are
  used — `Signer<'info>`, `Account<'info, T>` (discriminator +
  owner), `Program<'info, T>`, `Sysvar<'info, T>`. Every raw
  `AccountInfo<'info>` / `UncheckedAccount<'info>` in an Anchor
  program bypasses all of it and is a red flag demanding a manual
  validation trail (`/// CHECK:` comment + body checks).
- **Native Rust**: nothing is automatic; demand the full validation
  sequence per account — key → owner → signer → writable →
  discriminator → data — in that order.
- **Pinocchio**: zero-copy, no built-in discriminators or
  validation; same manual demands as native, plus manual
  instruction dispatch/tag checks.

Record the framework per program before scanning; a check that is
"missing" in Anchor may be satisfied by a type, and a check that
looks present in native code may run after first use.

## Pass 1 — account structs (most findings live here)

For every `#[derive(Accounts)]` struct (or native account list),
per account, ask:

1. **Signer** — is every authority an actual `Signer` / `is_signer`
   check? (Missing signer = anyone executes privileged ops with
   the real owner's address passed unsigned.)
2. **Owner** — typed `Account<'info, T>` or explicit
   `owner == program_id`? Without it, a counterfeit account with
   identical data and discriminator deserializes fine.
3. **Type / discriminator** — can an account of a *different* type
   with the same layout be substituted (type cosplay)? Native/
   Pinocchio: is the discriminator checked before data is read?
4. **Data matching** — `has_one` / explicit field-vs-account
   binding (stored authority == the signer account, mint ==
   token account's mint, pool == position's pool). A type-correct
   account from *another pool* passes every type check; identity
   must be bound by seeds or `has_one`, not by type.
5. **PDA hygiene** — seeds include the entity identifiers (user,
   vault, pool) — a PDA seeded only by a shared value (mint alone)
   is a master key across users. Bump is the **canonical** bump
   (`seeds` + `bump` / `find_program_address`), never a
   caller-supplied bump to `create_program_address`. Unique seed
   prefixes per account type (seed collisions across types).
6. **Duplicate mutable accounts** — can the same account be passed
   for two mutable parameters so sequential writes cancel or
   double-count? Demand an explicit `a.key() != b.key()` guard
   where two same-type mutables coexist.
7. **Remaining accounts** — every entry needs manual owner/
   discriminator/data validation; they arrive with none.
8. **Sysvars** — `Sysvar<'info, T>` or address-pinned; a sysvar
   deserialized from an unpinned account is spoofable (and for the
   instructions sysvar, pin `address = sysvar::instructions::ID`).

## Pass 2 — instruction bodies

- **CPI**: every `invoke`/`invoke_signed` target validated
  (`Program<'info, T>` or explicit program-id equality) — an
  unchecked target program is arbitrary CPI, the Wormhole class.
  Signer privileges forwarded to callees are the protocol's own
  PDAs, never user wallets. After any CPI that can modify an
  account read later: `.reload()` (Anchor structs are stale after
  CPI) and re-verify owner/balance (post-CPI drainage and closure
  are real). Lamport balances checked before/after CPI where value
  moves.
- **Arithmetic**: release BPF builds wrap silently — demand
  `checked_*()` everywhere or `overflow-checks = true` in
  Cargo.toml; multiply-before-divide; narrowing casts via
  `try_from`, never `as`; rounding direction deliberate (floor on
  withdrawals, never `round()` in share math — the SPL-lending
  rounding class). Saturating arithmetic in value paths is a
  silent-wrong-answer smell, not a fix.
- **Lifecycle**: `init` (never bare `init_if_needed` without a
  re-init guard — it permits overwriting live state); closure
  follows the full pattern — mark closed discriminator, drain
  lamports, and account for **revival** (a closed account topped
  up with lamports in the same transaction comes back; Anchor's
  `close =` handles it, manual closures usually don't).
  Realloc shrink+grow zeroes stale data (`zero_init`).
- **State machine**: explicit state enum with validated
  transitions — no skipping, no replaying a transition.
- **Slippage/deadline**: swaps carry `minimum_amount_out` +
  deadline; absence is frontrunning surface.
- **Ed25519 introspection** (signature-verification instructions):
  validate the instruction's position in the transaction, the
  pubkey, the message, and the nonce/context — partial checks are
  the bypass.

## Pass 3 — oracles and tokens

- **Oracles**: every price read bounded by staleness
  (`get_price_no_older_than` or equivalent) **and** confidence
  interval, exponent applied, feed account pinned by id/address
  and owner-verified. A spot-AMM or illiquid source as the price
  is a critical design flaw (one atomic transaction moves it,
  reads it, reverts — Loopscale's $5.8M lesson). Deprecated
  unchecked reads (`get_price_unchecked`) are findings on sight.
- **Token-2022 / SPL**: `InterfaceAccount` proves "a token
  account", not "a safe mint". Screen extensions before accepting
  arbitrary mints: **permanent delegate** (can burn your vault),
  **transfer fees** (received < sent — credit the *measured
  balance delta*, never the requested amount), **transfer hooks**
  (arbitrary code on every transfer — reentrancy and failure
  surface; checks-effects-interactions), freeze authority,
  `MintCloseAuthority` (mint can be closed and the address
  reused — re-validate mint state, don't cache the pubkey),
  non-transferable / interest-bearing / confidential amount
  semantics. Programs that hardcode the classic token program id
  while claiming Token-2022 support (or vice versa) have a
  confusion seam.

## Pass 4 — economic invariants (the code looks correct; the
## number it checks is attacker-movable)

This pass is reading, not grepping — but one grep is the
highest-signal in the whole audit: exact-equality checks against
live balances (`require_eq!` / `assert_eq!` over amount/balance/
supply/reserve).

- **Donation / forced balance**: anyone can transfer tokens or
  lamports into any account without consent. An invariant of the
  form *live balance == tracked bookkeeping* is broken forever by
  a 1-unit donation; if withdrawals sit behind it, funds are stuck
  until a program upgrade. Safe direction is `>=` (live ≥ tracked)
  plus a re-sync path. Share pricing off a live, donatable balance
  = first-depositor inflation; demand tracked denominators or a
  virtual offset, and rejection of zero-share deposits.
- **Paired accounting**: for every tracked quantity, build the
  write-site table for it and its counterpart (debt vs cap, fee
  base A vs fee base B). A field written in six paths whose pair
  is written in four is the finding; the missing paths are usually
  a fee path and an admin path.
- **Loss-blind refresh**: a refresh/accrue that *reverts* on an
  adverse observation doesn't prevent the loss — it freezes the
  pre-loss price while informed holders exit. Losses must be
  recordable, or exits must freeze; "revert" is neither.
- **Deltas, not sweeps**: credit `after − before` around your own
  CPI, never the whole account balance; refresh upstream rates in
  the same transaction before minting against them (JIT deposits
  against stale rates).
- **Exposure caps**: state the promise as one inequality and check
  the code enforces *that* inequality — cap measured against
  loss-absorbing funds (not a total that includes the liabilities
  themselves), grouped by real failure domain (shared bridge/
  adapter), not by asset name. Two "different" stablecoins counted
  at par is a par swap waiting for a depeg on every path that
  turns secondary value into a primary claim.

## Pass 5 — privileged surface and runtime

- **Durable-nonce replay**: a multisig proves *who* signed, never
  *when* it runs. Every privileged handler needs a
  program-enforced expiry and/or sequence number; without one, a
  signature obtained today (durable nonce, old hardware-wallet
  approval, social engineering) executes indefinitely — the Drift
  loss shape (~$270M). Enumerate the privileged surface yourself
  (resolve nested account structs; hardcoded-address gates are
  privileged too and invisible to config greps); check any
  nonce-block guard covers *all* of it, runs before state change,
  and that any opt-out flag's setter is itself guarded.
- **Authority transfer**: single-step transfers are one typo from
  a lost program; demand nominate/accept two-step.
- **Upgrade authority**: read it from the programdata account —
  single EOA = rug/single-point-of-failure finding; multisig +
  timelock or immutable is the bar. This check works on *deployed*
  programs with no source at all — run it in recon.
- **Randomness**: clock/slot/blockhash-derived randomness is
  predictable and validator-influenceable; VRF or it's a finding.
- **Compute**: unbounded loops over remaining accounts /
  collections are exhaustion surface; pagination or caps.

## Pass 6 — off-chain trust boundary (when the repo ships
## consumers)

Indexers, keepers, webhook receivers, and fee-sponsoring APIs
shipped with the program are in scope:

- Events must be built from `ctx.accounts` — an event whose
  identity fields come from instruction *arguments* carries
  whatever the caller sent.
- Consumers must not trust log provenance naively: any program can
  emit a `Program data:` line, and CPI log attribution breaks
  across invocation boundaries. The robust consumer refetches the
  transaction and reads signers from the message, not from an
  event or an unauthenticated webhook body (cross-ref
  `webhook-security-hunter`).
- A keeper key the program trusts is a privileged role; audit the
  input channel that steers it with the same rigour as the key.
- Sponsored fee payers: if the caller sets the priority fee /
  compute price, the caller sets the sponsor's loss — caps belong
  server-side, and the sponsor must decode before signing.

## Bounty adaptation

- **Static-first** (house rule): source or explorer-verified source
  only; PoCs are built locally (LiteSVM/Trident/local validator)
  against a fork or test deployment — never against mainnet state
  the program didn't authorize.
- Deployed-program recon without source: upgrade authority,
  programdata, and the IDL (if published) still yield Pass 5 and
  parts of Pass 1.
- Severity honesty: a missing check on a path no instruction can
  reach with attacker-controlled accounts is not a finding; trace
  reachability from an unprivileged signer before rating.

## What does NOT pay

- Best-practice deviations with no attacker path (the program is
  ugly but every account is validated where it matters).
- Findings already in the program's published audits — diff
  against them first (the Zellic/Certora lesson from our EVM work
  applies verbatim: audited-and-fixed classes are known-issue
  territory).
- "Anchor would have caught this" on a program that doesn't use
  Anchor for that path and validates manually — read the manual
  validation before claiming the gap.

## Reporting

Follow `bounty-report-triage`. Per finding: location, the account
or invariant involved, vulnerable code, the crafted-transaction
attack scenario (which accounts the attacker supplies and what
each check fails to stop), and the idiomatic fix for the actual
framework (Anchor constraint, native check sequence, Pinocchio
manual check). Group by severity; lead with anything that moves
funds with a single unprivileged transaction.
