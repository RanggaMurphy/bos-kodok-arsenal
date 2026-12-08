---
description: Run slither static analysis on this repo's own Solidity contracts and triage every finding as real, false positive, or cosmetic. Use for a static security pass before any deploy or PR merge.
---

Run a static-analysis security pass on this repository's OWN Solidity contracts using slither, then triage every finding. slither emits hundreds-to-thousands of results (mostly from dependencies and known false-positive patterns) - the value is in filtering to this project's code and reasoning about each hit. Do NOT just dump raw slither output.

## 1. Setup
- Confirm the framework: look for `foundry.toml` (Foundry) or `hardhat.config.*` (Hardhat). slither auto-detects both.
- Install slither if missing: `pip install slither-analyzer` (or `pipx install slither-analyzer`). It needs a working solc via the project's compiler.
- Make sure the project compiles first (`forge build` or `npx hardhat compile`). If it won't compile, fix that before slithering.

## 2. Run
- Foundry: `slither . --foundry-compile-all 2>slither.log` (redirect - output is huge). If remappings trip it up, pass them explicitly with `--solc-remaps "$(cat remappings.txt | tr '\n' ' ')"`.
- Hardhat: `slither . 2>slither.log`.
- Single file (if project-wide fails): `slither path/to/Contract.sol --solc-remaps "<remaps>"`.

## 3. Filter to THIS project's contracts
- Identify the project's own source dir (`src/`, `contracts/`) - EXCLUDE `lib/`, `node_modules/`, and any vendored/audited dependency (OpenZeppelin, Uniswap, Solmate, etc. are already audited - out of scope).
- Grep the log for findings that reference the project's own files only. Ignore everything anchored in dependency paths.

## 4. Triage each project finding: Real / False-positive / Cosmetic (one line each, with reasoning)
Recognize these common slither FALSE-POSITIVE patterns and don't cry wolf on them:
- **divide-before-multiply** on AMM/price/fee math - usually intentional (fee applied first) and precision loss is negligible or rounds in the contract's favor. Confirm the rounding direction, then it's an FP.
- **strict `== 0` equality** - legitimate zero-guards (balance checks, dust early-returns) are fine; the dangerous kind is `==` on a manipulable balance used as a control-flow gate.
- **reentrancy** where the external callee is a TRUSTED contract (freshly deployed by the same tx, or a known audited token) and state is CEI-ordered or guarded by nonReentrant - FP. Only flag REAL reentrancy: external call to an attacker-controllable address before a state write, no guard.
- **unused return value** on calls whose return is genuinely not needed (e.g. an init that returns a tick you don't use) - cosmetic.
- **uninitialized local** that relies on Solidity's zero-default intentionally - cosmetic.

Flag as REAL only things that are actually exploitable or wrong. For anything ambiguous, read the surrounding code and decide - cite file:line.

## 5. If this is a swap router / AMM / DEX contract, specifically verify (these are the high-signal ones for that shape):
- **Reentrancy on token transfers** - CEI ordering, nonReentrant on swap/add/remove. Fee-on-transfer / rebasing tokens: does the code use balance deltas or trust the passed amount?
- **Unchecked transfer return** - raw `transfer`/`transferFrom` without SafeERC20 or a success check.
- **Slippage + deadline** - is there a `minAmountOut`/`amountOutMin` and a `deadline` on every user-facing swap? Missing = sandwichable.
- **Price / K-invariant math** - does the swap preserve x*y>=k (or the intended invariant) after fees? Rounding must favor the pool, never the trader.
- **Arbitrary external call / arbitrary token path** - can a caller make the router call an attacker contract or spend someone else's approval?
- **Access control** - any admin path to drain pooled funds or LP?

## 6. Output
A concise findings table: `severity | file:line | issue | verdict (real/FP/cosmetic) | why`. Lead with any REAL findings; if none survived triage, say so plainly ("slither surfaced only known FP patterns; no new real issues"). Note that this is the STATIC lens only - recommend pairing it with an adversarial manual review (reentrancy, invariant, access-control, economic exploits) for anything holding real funds, since static analysis misses logic/economic bugs.

$ARGUMENTS
