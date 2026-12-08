---
description: Multi-agent adversarial security review of this repo's own smart contracts. Fans out specialist sub-agents by threat dimension, adversarially verifies every finding, reports ranked. Use for the logic and economic lens static analysis misses.
---

Run an adversarial security review of this repository's OWN smart contracts by fanning out specialist sub-agents (each attacking one threat dimension), then adversarially verifying every finding before it counts. This is the LOGIC/ECONOMIC lens that static analysis misses. Do NOT apply any fixes until the user reviews the report and confirms.

## 1. Scope
- Identify the project's OWN contracts (the code you wrote) - exclude `lib/`, `node_modules/`, and vendored audited deps (OpenZeppelin, Uniswap, Solmate, etc.). Those are out of scope.
- If reviewing a change (a branch/PR), scope to the diff vs the base branch, but read enough surrounding code to reason about it.
- Recon first (cheap): run `/audit:slither` (or slither directly) and skim the code so the specialists start informed. Note the contract's purpose, external integrations, privileged roles, and where value lives.

## 2. Fan out adversarial specialists (parallel sub-agents)
Spawn one sub-agent per threat dimension below. Give each: the exact files, its focus, and this standing order - "Be adversarial. Assume hostile actors, MEV, and malicious tokens/callers. Find REAL exploitable bugs with a concrete exploit scenario (inputs -> bad outcome). For each: severity (critical/high/medium/low/info), one-line title, scenario, affected file:line, suggested fix, confidence. If a path is safe, say so briefly with reasoning. Do NOT invent issues to seem thorough - a short list of real findings beats noise. You may write a scratch Foundry PoC to prove an exploit; do not modify the contracts." Tune the dimensions to the actual contract; the default set:

1. **Accounting & solvency / arithmetic** - can value be extracted or the contract made insolvent? Rounding/dust exploitation, division-before-multiplication with real impact, fee accounting exactness, over/underflow at edges, first-actor/empty-state edges, the core value invariant (e.g. contract balance == tracked reserves + fees).
2. **Reentrancy, external calls & integrations** - CEI ordering, nonReentrant coverage, callbacks (flashloan/hook/ERC777/ERC721 receiver), token transfers (fee-on-transfer, rebasing, unchecked returns), settle/take or router/DEX interactions, cross-function reentrancy via shared state.
3. **Access control, privileged roles, state machine & upgradeability** - enumerate EVERY privileged action; can an admin drain funds, brick the system, or trap user funds (pause griefing, no-exit paths)? Init-once/front-run, phase/state transitions (skip/reverse/replay), renounce/timelock, upgrade backdoors, signer/multisig logic (distinct signers, replay, nonce).
4. **Economic / MEV / griefing** - front-running and sandwich attacks despite slippage, oracle/price manipulation (spot-price reads, donation/first-depositor inflation), DoS/grief locks (revert-on-receive, unbounded loops), griefing a permissionless action, flash-loan-amplified attacks.
5. **Domain-specific** - add the dimension that matches the contract:
   - AMM/swap-router: K-invariant preservation after fees (rounding must favor the pool), slippage+deadline on every user swap, LP share accounting, fee-on-transfer path handling, arbitrary-token/arbitrary-call abuse.
   - Lending: liquidation math, bad-debt/health-factor, interest accrual rounding, oracle dependence.
   - Staking/rewards: reward-per-share accounting, JIT deposit/claim/withdraw drain, transfer-settles-debt.
   - NFT/token launch: mint gating, allocation math, graduation/migration integrity, LP lock.

## 3. Adversarially verify EVERY surviving finding
For each finding a specialist reports, before it goes in the report, verify it is REAL - either reason through it yourself against the source, or spawn a skeptic sub-agent prompted to REFUTE it ("try to prove this is NOT exploitable; default to false-positive if uncertain"). Kill findings that don't survive. Confirm the affected lines actually say what the finding claims. This verification step is what separates a useful audit from AI noise - do not skip it.

## 4. Report (do NOT auto-fix)
Produce a ranked report: verified findings most-severe first, each with severity, title, concrete failure scenario, file:line, and a suggested fix. State what was checked and found SAFE (with reasoning) so the user knows the coverage. If nothing survived, say so plainly. Then STOP and let the user decide what to fix - only apply fixes after they confirm. For anything holding real funds, recommend a human professional audit as the final gate; AI review (this) + static analysis are pre-audit hardening, not a substitute.

$ARGUMENTS
