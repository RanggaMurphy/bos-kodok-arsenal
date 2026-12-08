---
name: safe-module-audit
description: Audit methodology specific to Safe (Gnosis Safe) modules and Safe-ecosystem contracts — corpus-first known-issue screening (audits, past bounties, vendor docs, newer-version changelogs), the module trust model, packed-struct accounting audits for spending-limit/allowance modules on pre-0.8 Solidity, delegate lifecycle and dual-leg payment accounting, and Safe program mechanics (enumerated scope, plain-text inline-PoC submission). Use for any Safe module target (Allowance, 4337, Passkey, Social Recovery successors, Safenet) or Safe core periphery work. Pair with erc4337-account-abstraction-audit for the 4337 module and webauthn-passkey-verifier-audit for the Passkey module.
---

# Safe Module Audit

Safe is the most heavily audited codebase in its class, and its bounty
program enforces "known issue" through **third-party documentation**, not
just its own pages. Our one Safe filing (Nov 2026) was rejected INVALID
because the behaviour was documented almost verbatim in the module
vendor's docs. On this target, the audit is won or lost at the corpus
screen — code reading is the second step, never the first.

## 1. Corpus-first discipline (non-negotiable order)

Screen every candidate, by **root cause + affected function**, against
all of these *before* lab time. A match is a NO-GO regardless of
severity:

1. The program page's out-of-scope list
   (docs.safefoundation.org/security/bug-bounty).
2. Past paid bounties (…/security/past-bounties) — those root causes are
   burned forever: MultiSend self-destruct, duplicate owners in setup,
   Safe-as-own-owner, `getModulesPaginated` gap, signature-size gas
   grief, **Allowance Module nonce-overflow transfer replay ($30K)**.
3. The audits index (…/security/audits) and every per-version report —
   findings of *any* status, including Acknowledged, are known.
4. The module's own in-repo docs: audit reports per version plus the
   CHANGELOG. Every CHANGELOG fix names a bug class that is dead on the
   pinned version — and its *fix invariant* is the thing to probe for
   edge variants (§4).
5. **Vendor documentation** — the step that killed our filing. Module
   vendors (Candide for Social Recovery) document version behaviour,
   limitations, and V1-vs-V2 differences in their own docs; Safe's panel
   treats that as published known issue. Read the vendor's docs for the
   exact pinned version before touching the code.
6. The newest version of the same component. Anything the newer version
   fixes is "fixed in a newer version" → expressly out of scope on the
   pinned one. Diff first, hunt second.
7. GitHub issues/PRs/release notes of the Safe repos, Safe's blog and
   forum, and our own pass records — a candidate already killed in our
   files must not be re-derived.

There is no public disclosed-report archive for this program, so private
duplicates cannot be screened: a candidate that survives the corpus
gets filed fast, not polished (house K6/K7).

## 2. The module trust model

- A module executes with the Safe's full authority via
  `execTransactionFromModule`. Module-internal authorization **is** the
  security model — the Safe core will not save a module that mis-checks
  its own callers.
- For every module entry point, write the expected caller set explicitly
  (the Safe itself via owner action / a named delegate or signer /
  anyone) and diff it against the actual checks. The recurring failure
  shapes: a function that assumes it is only reached through the Safe
  but is directly callable; a delegate/owner check performed against a
  caller-supplied address instead of `msg.sender`; state changes keyed
  by a parameter the caller chooses freely.
- Modules also call *back* into the Safe and into tokens: enumerate
  those trust edges too (return-data trust, token callback behaviour,
  fee-on-transfer and rebasing tokens against accounting that assumes
  standard ERC-20 semantics).

## 3. Packed-struct accounting — the Allowance pattern

Spending-limit modules compress an entire allowance into one storage
word (the v1.0.0 Allowance struct: two uint96 amounts, a uint32 minute
counter pair, uint16 nonce and token-count fields). Audit method:

- **Field inventory:** list every field, its width, and every writer
  function. Widths are attack surface: uint96 caps that truncate on
  assignment, uint32 *minute* counters that wrap on human timescales
  only via arithmetic the code itself performs, uint16 counters whose
  overflow behaviour is a designed fix (see §4) with edges of its own.
- **Pre-0.8 Solidity (0.7.6 here): no built-in overflow checks.** Every
  arithmetic operation on packed fields is a manual-audit item —
  especially modulo/division on time counters, additions into a packed
  field that can carry into its neighbour, and any multiplication done
  before a narrowing cast.
- **Reset-boundary derivation:** for time-windowed spend limits, derive
  `spent(t)` symbolically across a reset edge: which timestamp source,
  how the elapsed windows are computed (`(now − base) / period`-shaped
  expressions), and what happens at exact-boundary equality. Then the
  re-configuration probe: change the reset parameters (`resetTimeMin`,
  `resetBaseMin`) *after* partial spend in the current window and check
  whether the derivation lets the same funds count as unspent — a full
  second cap inside one real period. (The historical div-by-zero in
  this path is fixed; the re-configuration interaction is a different
  question and was never a finding.)
- **Boundary equality:** `spent + amount` vs the allowance — `>` vs
  `>=` decides whether the cap is a cap. Test at exactly the cap, one
  wei under, one wei over, on both legs (§4).

## 4. Dual-leg accounting and delegate lifecycle

- Allowance transfers carry **two legs**: the transfer `amount` checked
  against the token allowance, and a `payment` (relayer reimbursement,
  possibly a different token) checked against its own allowance. Audit
  the legs *jointly*: aggregate extraction across both, a payment token
  equal to the transfer token, and boundary values where one leg passes
  exactly because the other leg's check consumed the wrong field.
- **Payment destination:** in this design the payment leg pays
  `tx.origin`. That is documented behaviour — do not file it. The probe
  is composition: invoke a delegate transfer through an intermediary
  (a MultiSend bundle, another module) so the origin differs from the
  direct-call case, and ask whether the payment can be *diverted* to a
  party the design does not intend — diversion is a finding, the
  documented direct case is not.
- **Nonce domains:** replay protection is per (delegate, token) nonce,
  and the $30K paid bug was a nonce-overflow replay. The fix's invariant
  (nonce increments, including on paths where the transfer itself
  failed — the separate failed-transfer fix interacts here) defines the
  probe set: failed/reverted transfers and nonce movement, allowance
  resets and nonce movement, delegate removal and re-addition inheriting
  stale nonce/spent state.
- **Delegate lifecycle:** adding, removing, and re-adding delegates —
  removal must not leave executable residue, and the historical
  `removeDelegate` collision fix marks the class: identity/key
  collisions in the delegate-token mapping after removal. Enumerate the
  delegate × token state grid and check every transition, not just the
  happy path.

## 5. Version and scope gates specific to this program

- **Enumerated contracts only.** The program lists the exact module
  contracts in scope; sibling contracts in the same repo (experimental
  stacks, setup helpers, verifier deployments) are out until
  bounty@safefoundation.org confirms otherwise in writing.
- **Legacy versions:** a behaviour on v1.1.1–v1.4.1 counts only if it
  persists unchanged into the newest in-scope version (v1.5.0 core).
- **Submission mechanics are eligibility rules:** plain-text email,
  PoC inlined in the body, **no attachments and no external links** —
  violations are auto-rejected unread. Public disclosure before a fix
  kills eligibility. Severity and reward sit with the panel; the
  realistic module band is Medium (up to $50K), and the largest
  documented module payout is the $30K Allowance replay — budget
  effort to the band, not the $1M headline.

## Kill signals

- The behaviour appears in any corpus source in §1 — including a
  vendor's docs or a newer version's changelog — in any wording.
- The candidate is the documented design working as documented
  (tx.origin payment, no rpId binding, procedural mitigations the
  vendor ships, e.g. an opt-in invalidation function).
- The contract is a repo sibling that the program does not enumerate.
- Severity depends on owners being incapacitated or on social
  engineering — this panel grades mechanism, not scenarios.

## Sources (method, rewritten — no text or code copied)

- House prepass and pass records: `~/workspace/ef-bnb-prepass/SAFE.md`,
  `~/workspace/safe-pass/`, `~/workspace/safe-recon/` — program rules,
  corpus map, and our C1/W1 verdicts as the standing cautionary cases.
- Safe Foundation official pages (facts): bug-bounty rules, past
  bounties, audits index; module CHANGELOGs and in-repo audit reports
  in `safe-global/safe-modules`.
- Candide developer documentation — as a *screening corpus* (vendor
  docs are eligibility-killing), not as methodology.
