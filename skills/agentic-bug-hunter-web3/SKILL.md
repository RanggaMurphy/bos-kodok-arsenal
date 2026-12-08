---
name: agentic-bug-hunter-web3
description: Use when hunting smart-contract bug bounties on public repos — Guardian Defender contests and Immunefi programs — with local Foundry/Hardhat PoCs: recon and grounds selection, bug-class checklist, candidate validation gates, and submission-ready report writing. Trigger on "bug bounty", "cari bug", "hunt this contest/program", "audit this repo for bounties", "Immunefi", "Guardian Defender", "write up this finding", "is this finding submittable".
---

# Web3 Bug Bounty Hunting (Guardian Defender + Immunefi)

> **House venue rule (Nov 2026):** Immunefi is EXCLUDED for this researcher (paid submission + passport requirement). The live web3 venue is direct protocol programs (email/form) plus Defender contests. The Immunefi methodology below stays as reference only — do not route new hunts there.

Methodology cherry-picked and adapted from
[awarexone/Agentic-Bug-Hunter](https://github.com/awarexone/Agentic-Bug-Hunter)
@ commit `8060af0c1b0b6ecc6595ee3261f50aa613038620` (MIT), statically audited
SAFE WITH CONDITIONS on 2026-11-11 (audit: `~/workspace/quarantine/agentic-bug-hunter/AUDIT.md`).
Only text/methodology/templates were taken — **no code from that toolkit is
installed or run**. The toolkit itself is never installed; this skill is the extraction.

> **Round 4 deepening (2026-11-14):** the first-hour triage order, the failure-family
> working notes (access control/initialization, proxies, oracle mapping, message
> trust), and the fork-evidence standard were deepened from primary sources read
> first-hand: OWASP Smart Contract Top 10 (scs.owasp.org — 2025 list and the 2026
> ranking's incident data), OpenZeppelin's *Proxy Upgrade Pattern* docs, the Solidity
> documentation's *Security Considerations*, Chainlink's Data Feeds docs, and Nomad's
> own root-cause analysis of its 2022 bridge exploit as analysed by Veridise.
> Anything beyond those sources is labelled as such where it appears.

## Which skill when

- **This skill** — *offensive* bounty hunting: public contest/program repos, find a
  real vulnerability, prove it with a local PoC, write it up for reward.
- **`bsc-contract-audit`** — *defensive* due diligence on a BSC address the user
  might buy or mint from: is this token/mint/escrow a scam? Buyer-side verdict.
- **`fastmint-fcfs`** — firing a mint/claim at open. Not a hunt.

If the user hands over a live token address to judge → `bsc-contract-audit`.
If they hand over a repo/program to hunt → this skill.

## Operating principles (non-negotiable)

1. **Local only.** PoCs run on local forks / local test suites. Never test against
   a live protocol or public testnet deployment (Immunefi bans it; contests judge
   the code snapshot, not the chain).
2. **No PoC, no finding.** A candidate is real only when a runnable local test
   demonstrates the impact with numbers. Code reading alone is a lead, not a finding.
3. **Effective results only.** Report what the PoC actually moved/froze/broke —
   attacker balance delta, % of pool/TVL affected — never the theoretical maximum.
4. **Duplicates are the default.** Most surfaces are already burned by prior
   audits/contests. Build the duplication map *before* hunting, and root-cause-check
   every candidate against it before believing it.
5. **One bug per report.** Variants of one root cause = one report. Never split,
   never pad.
6. **Honest negatives are valid outcomes.** A ground probed clean is a result.
   Record it and move on; never inflate a Low into a Critical to justify effort.

## Workflow

### 1. Recon (before any code reading)

Fill the scope snapshot into the program's FINDINGS.md (see
[references/hunt-memory.md](references/hunt-memory.md)):

- [ ] Program/contest identity, platform, deadline, pool/reward structure
      (fixed prize vs % of affected funds — read the *actual* reward formula,
      including floors/caps and special cases)
- [ ] Exact in-scope assets: repo URLs + commit, contract list, chains.
      Out-of-scope code is context only
- [ ] The platform's **named impacts** — copy them verbatim. A finding that maps
      to no named impact is not submittable, however real it is
- [ ] Prior scrutiny: audit firms, contest history, published findings →
      start the **burned map** (finding ID/title, severity, root cause, status)
- [ ] Claimed-fix list: every issue marked Resolved/Fixed in prior reports.
      **Verify each fix is actually present in the judged code** — a fix claimed
      but absent is the highest-value pattern we have (RAAC C-1)
- [ ] Baseline: build + full test suite in a work copy (pristine clone untouched).
      Record pre-existing failures honestly — never attribute them to yourself or hide them

**Pre-dive kill check** (adapted target scoring): skip or time-box hard when the
codebase is small + multiply audited by top-tier firms on the *current* version,
the reward pool is shared/thin, or the scope is a narrow already-retested diff.
Say so in the memo instead of silently grinding.

### First-hour triage order (where the first hour goes)

The first hour is allocation, not reading. Line-by-line reading without maps
produces leads ranked by curiosity; the loss data says rank by failure family
instead. OWASP's Smart Contract Top 10 puts **access control at SC01** in both
the 2025 list and the 2026 ranking (2025 smart-contract-vector incident data:
~$220M across 30 incidents — the largest loss category), with business logic
the most *frequent* family. Spend the hour building three maps, in this order:

1. **Scope & impacts (0–10 min)** — §1 recon above. If no plausible finding maps
   to a named impact, the rest of the hour is wasted no matter what it finds.
2. **Permission map (10–25 min)** — every externally callable state-changing
   function × its guard × who can grant that role. Initializers and upgrade
   paths first: this is the SC01 surface, and it is mechanically enumerable,
   so it is the cheapest map with the richest history.
3. **Value-flow map (25–40 min)** — where funds enter, sit, and leave; which
   external calls move them; which prices/inputs steer them. The input column
   of this map is the seed of the oracle-dependency map in the family notes.
4. **Burned-map delta (40–55 min)** — diff the judged commit against the last
   audited commit; verify each claimed fix is present (our highest-value
   pattern); code new since the last audit outranks old code for §2 grounds.
5. **Pick grounds (55–60 min)** — write the §2 grounds into FINDINGS.md before
   any deep reading starts.

### 2. Grounds selection

Pick 2–4 hunting grounds — surfaces where value concentrates or semantics are
subtle. Rank by: (a) distance from the burned map, (b) value concentration,
(c) local testability. Use
[references/bug-class-checklist.md](references/bug-class-checklist.md) to pick
which classes to probe on each surface. Write the grounds into FINDINGS.md
*before* probing, with a one-line rationale each.

Standing high-yield patterns from our own hunts:

- **Remediation gaps** — claimed fix absent or partial in the judged snapshot
- **Cross-consumer inconsistency** — one consumer enforces a check (staleness,
  bounds, auth) that sibling consumers skip. *Inconsistency is proof*: if
  function A has the check and function B doesn't, that gap is the lead
- **Composition** — components audited/tested singly but deployed composed
  (multiple hooks/extensions, chained adapters)
- **Boundary arithmetic** — `>` vs `>=` at period/deadline/epoch edges, rounding
  direction on mint vs redeem, sentinel values

### Failure families — working notes

Class *lists* live in
[references/bug-class-checklist.md](references/bug-class-checklist.md); this
section is how to work the four families that decide most hunts. Economic and
invariant depth (flash-loan mechanics, AMM math, fuzz campaigns) belongs to
`evm-fuzzing-economic-attacks` — point there, don't re-derive it here.

**Access control & initialization (OWASP SC01).** Beyond the checklist §3
items, the recurring shapes are:

- Guard on the wrapper, not the internal path (or the reverse): an external
  function is gated, but a second public entry reaches the same state change
  ungated. The permission map from hour one is what makes this visible.
- Role-granting is itself a privileged surface: who can grant the role that
  can mint/withdraw/upgrade? A grant function gated by the role it grants is
  a self-escalation loop, not a design choice.
- `tx.origin` anywhere in an authorization decision — the Solidity docs are
  absolute: *never* use it for authorization. Any occurrence is a probe.
- Initialization lifecycle: initializer callable on the bare implementation,
  callable twice, or front-runnable in the gap between deployment and
  initialization. Remember constructors never execute in proxy context
  (OpenZeppelin), so whatever a constructor "would have set" sits at its
  default value behind the proxy until an initializer runs.
- **Default-value trust** — a security check that reads a mapping/slot whose
  default (`0`) means "trusted / allowed / proven". Grep for membership and
  equality checks where `0` can be a member of the trusted set. This is the
  Nomad shape (message trust below) and it recurs wherever "unset" and
  "approved" share an encoding.

*Probe standard:* one denial test per permission-map cell that should deny an
unprivileged caller. A call that succeeds where the map says deny = candidate.

**Upgradeability & proxies (OWASP's 2026 list adds this as its own category,
SC10).** Mechanics per OpenZeppelin's proxy documentation:

- `delegatecall` runs implementation code **in the proxy's storage context** —
  the implementation's own storage is meaningless. Every proxy bug is
  therefore a storage-interpretation bug, an authorization bug, or both.
- EIP-1967 unstructured slots protect proxy-vs-implementation collisions.
  They do **not** protect version-vs-version: a reordered or retyped variable
  in the new implementation silently reinterprets live state. When the
  snapshot includes an upgrade, diff the two implementations' storage layouts
  (`forge inspect … storageLayout`, or the OpenZeppelin upgrades plugin's
  validation) *before* reading the new logic.
- UUPS puts the upgrade function in the implementation: probe both
  directions — can a stranger call it (missing `_authorizeUpgrade` check), and
  does the *new* implementation still contain a working, authorized upgrade
  path at all (dropping it bricks upgradeability permanently)?
- Selector clashing: proxy admin functions and implementation functions are
  identified by 4-byte selectors that can collide across the pair. The
  transparent pattern resolves this by routing on `msg.sender` — which also
  means the admin can never reach implementation functions through the proxy;
  a logic function shadowed for the admin is a live functional lead.
- A new version's initializer (`reinitializer`) left callable post-upgrade
  is the initialization family wearing an upgrade costume — probe it as such.
- Stored internal function pointers do not survive a code update (Solidity
  docs: their values are invalidated); state variables of internal function
  type persisting across versions are a corruption lead.
- Venue reality check: "the owner *can* upgrade" is centralization — a
  rejected category on both platforms (§4). The finding must be that someone
  *other than* the intended admin can upgrade, or that the mechanism itself
  corrupts state.

**Oracle-dependency mapping.** Build this table in FINDINGS.md for every
price/data input before probing any of them:

| Consumer function | Source (feed / AMM spot / TWAP / signer) | Update mechanics | Consumer's validation | Failure mode |
|---|---|---|---|---|

For Chainlink feeds, the update mechanics are per-feed parameters, not
constants: per Chainlink's docs a new round opens on **whichever triggers
first — the deviation threshold or the heartbeat** — and a round only lands
if a minimum number of oracle nodes respond. Hunting rules that follow:

- Inside the heartbeat, the on-chain answer may legitimately sit a full
  deviation threshold away from the market. "Stale" inside that envelope is
  by design, not a finding. A consumer staleness bound *looser* than the
  feed's heartbeat is claimable only with the value-at-risk argument — or
  free, when a sibling consumer enforces a bound and this one doesn't
  (cross-consumer inconsistency, §2).
- Validation cells to check per consumer: answer `> 0`, `updatedAt` bound,
  round completeness (`answeredInRound >= roundId`), decimals read from the
  feed's own `decimals()` rather than assumed (answers are signed, feeds
  differ in decimals — a hardcoded assumption is silent mispricing), and on
  L2s a sequencer-uptime check with a grace period (a fresh `updatedAt`
  right after sequencer recovery can still carry a pre-outage price).
- AMM spot / reserve-derived prices are movable within a single transaction;
  the probe is a fork test that moves the price and shows the consumer
  acting on it. The economics of how far it can move → `evm-fuzzing-economic-attacks`.

**Cross-contract & cross-chain message trust.** Enumerate every entry point
that acts on another contract's word: token/NFT receive hooks, protocol
callbacks, keeper/relayer entry points, bridge message handlers. For each,
write the trust chain explicitly — *who attests, what exactly is checked,
what is assumed unchecked* — including same-chain cases: the Solidity docs
warn that a called contract can modify the state of *another* contract you
depend on, which is where cross-function and read-only reentrancy live.

For cross-chain handlers, three probes are mandatory before believing the
handler is sound — all must fail on the local deployment/fork:

1. **Unproven message** — a fabricated message with no proof at all.
2. **Replayed message** — a genuine message submitted a second time
   (nonce / nullifier / consumed-hash must reject it).
3. **Wrong-domain message** — a genuine message from another source chain
   or domain (domain binding must reject it).

The canonical failure is default-trust, and it is a *configuration* failure,
not a crypto failure — **Nomad, Aug 2022 (~$190M)**, per the project's own
root-cause analysis: a routine upgrade initialized the Replica's committed
root to `bytes32(0)`; unproven messages also read root `bytes32(0)` from the
messages mapping, so every unproven message validated and `process()`
executed fully fabricated withdrawals. Consequences for method:

- **Configuration is code.** Initialization values, trusted-root / relayer /
  guardian sets, and threshold counts set by deployment or upgrade scripts
  in the snapshot are attack surface — audit them with the same rigor as
  logic. (Same lesson as the claimed-fix pattern: verify the shipped state,
  not the intended state.)
- A threshold that is 1-of-n *and* lets that one party choose the recipient
  is a trust finding only if a named impact covers it; otherwise it is
  centralization and dies at the §4 gate. Decide which it is before probing.

**Privileged system contracts (genesis-deployed).** Chain system contracts
(BSC's genesis contracts, Greenfield's cross-chain contracts) break three
default assumptions of ordinary protocol audits — audit the deltas:

- **No deployer, no proxy admin.** They sit at hardcoded addresses from
  genesis; upgrades arrive through governance-proposal execution
  (GovHub-style), not an upgrade key. Audit the proposal-execution path
  (who can queue, what a passed vote can rewrite) instead of an admin key.
- **System-caller gating replaces ownership.** Entry points are gated to
  the system address, the current validator set, or a relayer set. The
  validator/relayer set *churns* — check membership reads at the exact
  block the state change lands, and what a just-removed member can still
  do inside the same epoch.
- **Block-cadence entry points.** Per-block / per-epoch functions
  (rewards distribution, slashing, validator election, cross-chain
  package relay) are timing-gated rather than caller-gated: anyone may
  trigger them, so the audit question is whether triggering early, late,
  twice, or with adversarial ordering changes who gets paid or punished.
- **Genesis state is configuration.** Initial validator sets, hardcoded
  addresses, and channel/sequence initial values ship in genesis files
  outside the contracts — the Nomad lesson applies verbatim: read the
  shipped state, not the intended state. For cross-chain system contracts,
  the three mandatory handler probes above apply unchanged, and the
  chain's own bridge incident history (BSC's 2022 proof-forgery class) is
  a known-issue corpus to screen against, not a template to re-derive.

### Deep playbook: Config write/read asymmetry — typed key-value stores (added 2026-11-18)

When a protocol splits configuration into several typed key-value mappings
(e.g. `uint256Values`, `uint16Values`, `addressValues`, `boolValues` keyed by a
name constant), the setter and every consumer are separate code paths — and a
guard is only as alive as the mapping it actually reads.

Check, for every config key that gates value or permissions:
1. **Writer/reader diff.** List every write site (which mapping, which key) and
   every read site (which mapping, which key). A key written to mapping A but
   read from mapping B reads the type's zero value — the guard silently
   evaluates with 0 / false / address(0), usually in the permissive direction.
2. **Type-capacity check.** Even when the mapping matches, can the read type
   hold the intended value? A duration of 30 days (2,592,000 s) stored through
   a uint16 path caps at 65,535 s (~18 h) — the intended restriction is
   unrepresentable, so the check is broken by construction.
3. **Initialization asymmetry.** Defaults written by an init/setDefault function
   are a claim, not a fact: verify each key's default lands in the same store
   the consumers read, at the commit actually deployed.

Field case (source: CD Security's disclosed audit finding [C-02], X post
12 Nov 2026, full text read by the operator): a Community Takeover guard
required 30 days of token inactivity. `setDefaultSettings()` wrote the 30-day
window into `uint256Values`, but `enableTokenCto()` read `minInactiveTime`
from `uint16Values`, never initialized → 0 → the wait was zero from launch;
the trigger also had no access control, so anyone could force a takeover
immediately, split the leaderboard ETH pool, and (via a separate pricing bug)
buy token ownership for $0.08. One wrong mapping killed a Critical-rated
mechanism. Lesson: pair this diff with the access-control question — a dead
guard on a permissionless trigger is the Critical shape; the same dead guard
behind an admin-only trigger is usually informational.

_Unverified against a live target at adoption. Provenance: public audit
write-up by CD Security (@CDSecurity_io), forwarded by Rangga 2026-11-18._

### 3. Probe

- Probe in the work copy only; probes are new test files, never edits to shipped code
- Each probe: name the class from the checklist, the exact claim, and what output
  would confirm vs kill it — *before* running
- Confirm surviving candidates **twice** (same result on re-run)
- Root-cause-check every survivor against the burned map: same root cause as a
  published finding, a declared-known behavior, or a hidden fix-pending item =
  **ineligible** — record it as a duplicate and move on

**Fork-evidence standard — what "proven" means here.** Operating principles 2
and 3 (no PoC, no finding; effective results only) made auditable:

- **Pin the fork.** Record the block number and RPC source in FINDINGS.md.
  State every seeded assumption (balances, roles, positions the test grants
  itself). An exploit that needs a balance or role nobody can actually obtain
  is a fixture artifact — it dies under Kill signals, not in the report.
- **Assert balances, not vibes.** The test asserts the attacker delta and the
  victim/pool delta in concrete units (and the % of pool/TVL those represent).
  Those exact numbers go into the report. Event logs and "it didn't revert"
  are not impact evidence.
- **Negative controls, both directions.** (a) The same test against the
  patched line (guard added / check restored) must *fail* — a PoC that also
  succeeds on fixed code proves nothing about the root cause. (b) The honest
  user flow must still *pass* on the unpatched code — a "bug" that only
  manifests because the test broke the protocol's normal operation is a test
  bug.
- **Determinism.** Re-run from a clean checkout. Fork tests that flake on RPC
  variance or wall-clock drift get pinned (`vm.roll` / `vm.warp` explicit,
  block fixed) or the candidate stays a lead, however promising it looks.
- **Local means local.** All state changes happen inside the fork/test
  environment. Fork *state reads* from a live RPC are fine; broadcasting
  anything is not (operating principle 1).

### 4. Platform gate (first filter — platform-specific)

**Guardian Defender (Critical Only contests)** — all three must be honestly YES:
1. Does it allow >20% of funds to be stolen or trapped within a short time?
2. Does it not rely on any mistake or malicious action from a trusted party?
3. Does the PoC reflect both of the above?
Plus: agree to contest terms. One NO = not submittable on Defender, full stop.

**Immunefi** — the finding must match a **named impact in scope** for the
program, at the severity that impact carries. Check primacy-of-impact rules and
the program's known-issues list. Centralization risk ("owner could…"),
third-party dependency bugs, and known issues are rejected categories.

### 5. 7-Question Gate (second filter)

Run every platform-gate survivor through
[references/triage-gate.md](references/triage-gate.md). One wrong answer = kill
or downgrade, before any report writing. This gate exists to protect validity
ratio and credibility: a falsely certified submission taints the real ones.

### 6. Report

Use [references/report-templates.md](references/report-templates.md):
- Guardian Defender: Title; `## Summary` / `## Vulnerability Details` /
  `## Steps to Reproduce` / `## Recommended Fix`; PoC pasted in the PoC field,
  **< 10,000 characters** (trim the PoC, keep probes summarized with exact results)
- Immunefi: title formula `[function] in [Contract] — [root cause] leads to
  [quantified impact]`; root cause + affected function, runnable Foundry PoC,
  impact selected from the program's impacts list and quantified
- Impact-first, no "could potentially / may allow" — either the PoC does it or
  the claim comes out
- **Submission is the user's action.** Deliver paste-ready text; the user
  submits from their own account. Never submit autonomously

PoC skeleton: [references/foundry-poc-template.md](references/foundry-poc-template.md).

### 7. Close out

- FINDINGS.md final state: per-ground verdicts (candidate / clean negative /
  blocked, with evidence), baseline counts, what was *not* covered and why
- Record the outcome where the user tracks it (memory/goal), including
  "nothing submittable" when that's the truth
- If a submission happened: record platform, submission ID/URL, status, and the
  exact files the texts came from, so follow-ups never re-derive them

## Kill signals (stop a line of inquiry fast)

- Candidate needs an admin/owner to act, err, or be malicious → fails the
  trusted-party gate on both platforms
- Root cause matches the burned map, a NatSpec-documented known behavior, or a
  declared known issue → duplicate, ineligible
- Impact exists only at parameters nobody deploys (fixture-only caps, zero TVL)
  → the *ratio/mechanism* must be the claim, and it must survive the triage gate
- PoC only shows "technically possible" (revert somewhere, dust amounts) with no
  quantified path to the named impact → downgrade or kill
- Oracle "staleness" that sits inside the feed's own heartbeat + deviation
  envelope → by design; kill unless the consumer's bound is absent where
  siblings enforce one, or looser than the value at risk can bear
- Cross-chain candidate that reduces to "the validator/guardian set could
  collude" with no code or configuration flaw → centralization, rejected
  category; kill unless a named impact explicitly covers it
- >2 unusual preconditions must hold simultaneously → kill (triage Q-gate rule)
- The fix is genuinely present and behaviorally verified → ground is clean; say so

## References

- [references/bug-class-checklist.md](references/bug-class-checklist.md) — merged
  EVM bug-class checklist for grounds selection and probing
- [references/triage-gate.md](references/triage-gate.md) — 7-Question candidate
  validation gate (second filter, after platform gates)
- [references/report-templates.md](references/report-templates.md) — Guardian
  Defender + Immunefi report templates and pre-submit checklists
- [references/foundry-poc-template.md](references/foundry-poc-template.md) —
  Foundry PoC skeleton (fork + local modes) and cheatcode quick list
- [references/hunt-memory.md](references/hunt-memory.md) — FINDINGS.md discipline,
  lead/pattern ledger rules, secret-redaction principles

Primary sources for the Round 4 sections (read first-hand, 2026-11-14):

- OWASP Smart Contract Top 10 — scs.owasp.org (2025 list; 2026 ranking and its
  incident-data methodology) — triage-order and family-priority grounding
- OpenZeppelin Docs, *Proxy Upgrade Pattern* — delegatecall/storage/selector
  mechanics behind the proxy family notes
- Solidity documentation, *Security Considerations* — CEI, `tx.origin`,
  authorized proxies, forced Ether, cross-contract state modification
- Chainlink Data Feeds documentation — deviation-threshold/heartbeat update
  model behind the oracle-mapping rules
- Nomad bridge root-cause analysis (project, 2022-08-05) with Veridise's
  analysis — the default-trust message-validation case
