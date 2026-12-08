# Web3 Bug-Class Checklist (EVM)

Use during grounds selection (which classes fit which surface) and while probing
(check each class against the surface before calling the ground clean). Every
entry: pattern → what to check → fastest grep. A class is only "covered" when
you can say *how* you checked it.

> Source note: merged and deduplicated from awarexone/Agentic-Bug-Hunter
> @ `8060af0c1b0b6ecc6595ee3261f50aa613038620` — `skills/web3-audit/SKILL.md`,
> `web3/02-bug-classes.md`, `web3/01-foundation.md`, `docs/smart-contract-audit.md`,
> `web3/12-dex-lp-attacks.md`. Adapted to offline contest/program repo audits.

## The one rule

Read **all sibling functions**. If `vote()` has a modifier, check `poke()`,
`reset()`, `harvest()`, `claim()`… The missing check on the sibling IS the bug —
inconsistency between siblings is proof the check was intended.

## Per-function sweep (10 attacker questions)

For every external/public function, ask:

1. `amount = 0` — reverts, or silently passes and corrupts state?
2. Called twice in the same block / re-entered mid-execution?
3. Called before `initialize()` / before the system is fully configured?
4. Front-run — does ordering against another tx change the outcome?
5. External call inside fails — is state half-updated?
6. Fee-on-transfer or rebasing token — received ≠ sent breaks the accounting?
7. `address(0)` or a malicious contract as an address parameter?
8. `type(uint256).max` / extreme values as numeric parameters?
9. Flash-loan capital available — does zero-cost capital change the math?
10. Does a sibling function lack the modifier/check this one has?

## 1. Accounting & index desynchronization

Two values that must stay in sync; one path updates A and forgets B → phantom
value, stale index, or claims computed off a dead rate.

- Early return / fast path that skips updates the slow path performs
  (fee, earmark, weight, index, totalDebt…)
- Update order: shares/price computed *before* the balance change they depend on
- Index/accumulator (`rewardPerShare`, exchange rate, debt index) not advanced
  on one of: deposit, withdraw, transfer, liquidate, harvest, fee change
- Claims not marked down after a loss is socialized (claim > backing)
- ERC4626 share transfer that moves shares but not the lock/stake records
- Donation: pricing off raw `balanceOf(address(this))` — direct transfers
  inflate the rate; first-depositor (1 wei → donate → victim rounds to 0 shares)

```bash
grep -rn "totalSupply\|totalShares\|totalAssets\|totalDebt\|rewardPerShare\|cumulative" contracts/
grep -rn "return" contracts/ -B3 | grep -B3 "if"   # early returns: which updates are skipped?
grep -rn "balanceOf(address(this))" contracts/    # donation-sensitive pricing
```
Kill signal: every path (incl. early returns and transfers) advances both sides
identically — verify with a two-path differential probe, not by reading one path.

## 2. Oracle & price

- Staleness: `latestRoundData` consumer discards `updatedAt`, or checks it in
  *one* consumer but not siblings; future `updatedAt` underflows a subtraction
- Revert-isolation: a reverting feed/round poisons `getPrice()` even though a
  healthy fallback exists (incomplete rounds accepted, tier fallthrough broken)
- Pyth: `getPriceUnsafe` / confidence interval ignored (`conf` not bounded vs price)
- Spot price: `slot0`, `getReserves`, `getAmountsOut` used as a price → flash-loan
  manipulable; TWAP window < ~30 min
- Single-source pricing with no cross-check/deviation bound
- Sentinel/stall values (e.g. 65534/65535-style markers) that halt or pass
  through inconsistently across consumers
- Sequencer-uptime check missing on L2

```bash
grep -rn "latestRoundData" contracts/ -A5 | grep -v "updatedAt"
grep -rn "getPriceUnsafe\|getPrice" contracts/ -A8 | grep -v "conf"
grep -rn "slot0\|getReserves\|getAmountsOut" contracts/ -A3
```
Kill signal: staleness + deviation + fallback behavior verified at the boundary
(exactly at the threshold fresh, +1s stale, revert in the primary falls through).

## 3. Access control & initialization

- Missing modifier on one sibling (see the one rule)
- Existence check instead of ownership (`_requireOwned` where owner-of-caller
  is required); approval check on the wrong subject
- Silent modifier: `if (cond) { _; }` with no revert — non-privileged callers
  "succeed" doing nothing, or worse, partial effects run
- `initialize()` without `initializer`, implementation initializable directly,
  constructor missing `_disableInitializers()`
- `tx.origin` used for auth; role granted by default to deployer EOA and live
- Unprotected `upgradeTo`/`_authorizeUpgrade`, `delegatecall` to user-influenced target

```bash
grep -rn "function vote\|function poke\|function reset\|function claim\|function harvest" contracts/ -A2
grep -rn "modifier" contracts/ -A8 | grep -B3 "if (" | grep -v "require\|revert"
grep -rn "function initialize" contracts/ -A3; grep -rn "_disableInitializers" contracts/
grep -rn "tx\.origin\|delegatecall" contracts/
```
Kill signal: modifier sets identical across each function family, probed with
an unauthorized caller, not just read.

## 4. Reentrancy & composition

- Classic CEI violation: external call before the state write it depends on
- Cross-function: re-enter a *sibling* that reads the stale state
- Cross-contract / callback: ERC721/1155 `onReceived`, ERC777 hooks, flash-loan
  and flash-swap callbacks, oracle callbacks
- Read-only: a view used by another contract returns stale values mid-callback
- Composition-only flaws: multiple hooks/extensions/adapters deployed together
  whose interaction no single-component test covers (ordering, shared
  watermarks/counters, one component's revert rolling back — or *not* rolling
  back — another's writes); direct calls to a shared component poisoning
  per-pool/per-user keyed state
- Flash-loan amplification: any read-price-then-act in one tx, governance
  without snapshot delay, borrow limits checked pre-manipulation only

```bash
grep -rn "\.call{value\|safeTransfer\|transfer(" contracts/ -B10
grep -rn "function withdraw\|function redeem\|function claim" contracts/ -A2 | grep -v "nonReentrant"
grep -rn "onReceived\|onERC721Received\|onERC1155Received\|flashLoan\|onFlashLoan" contracts/
```
Kill signal: state zeroed/written before every interaction on every path, and
composed configurations probed with an atomic sequence mirroring the real call order.

## 5. Rounding, precision & boundary

- Division before multiplication; rounding direction favors the caller on both
  mint *and* redeem (1-wei leaks that compound — Balancer pattern)
- `unchecked {}` blocks: each one manually justified?
- Off-by-one: for every `if (A > B)` ask "what happens at A == B — is that correct?"
  Period/epoch ends, `block.timestamp == deadline` (locks or unlocks?), loop
  breaks, `i <= length`, exact-full-withdrawal `>= amount`
- Zero-output: an input that legitimately produces 0 (dust swap, empty vault)
  flowing into a subtraction/division that assumes non-zero → underflow/DoS
- Sentinel and cap arithmetic: values near `type(uint256).max`, fee bps at
  10000, rates at their configured extremes

```bash
grep -rn "unchecked {" contracts/
grep -rn "Period\|Epoch\|Deadline\|deadline" contracts/ -A3 | grep "[<>][^=]"
grep -rn "\.length\s*-\s*1\|i\s*<=\s*.*\.length" contracts/
```
Kill signal: boundary probes at exactly threshold, threshold±1, and extremes —
all behave as the spec's own words require.

## 6. Lifecycle edges

- Incomplete code path: create/place/deposit does X; update/cancel/withdraw
  lacks the reverse (refund of the *other* asset on partial fills, fee return,
  record cleanup). Run the **function-family comparison test**: list state
  changes + transfers of A, check B reverses each one
- `mint()`/`deposit()` pair where one bypasses the other's validation
- First user / last user: empty-system and drained-system states (rate = 0/0,
  division by totalSupply = 0, last withdrawer eats the dust or the bad debt)
- Pause/emergency paths: fee or accounting behavior that changes under pause
  in a way a caller can arbitrage; liquidation/finalization that hard-depends
  on idle cash being present and reverts (funds trapped) when it isn't
- Upgrade/migration: storage collision (impl vars before proxy vars), new
  initializer callable post-upgrade, state carried across versions misread
- Signature lifecycle (where present): missing nonce, missing chainId/domain,
  `ecrecover` == address(0) accepted, permit front-run DoS

```bash
grep -rn "function place_\|function create_\|function add_\|function open_" contracts/ -A5
grep -rn "function update_\|function modify_\|function cancel_" contracts/ -A5
grep -rn "function deposit\|function mint\|function withdraw\|function redeem" contracts/ -A10
grep -rn "ecrecover\|ECDSA\.recover" contracts/ -B20; grep -rn "nonces\[" contracts/
```

## 7. Token-handling quirks (check on every value-moving surface)

- Fee-on-transfer: accounting credits `amount`, contract received `amount - fee`
- Rebasing (stETH-style): balances move without transfers; snapshot accounting drifts
- Non-standard ERC20: no return value (old USDT) → unchecked `transfer()` silently fails
- Blocklistable/pausable tokens: a frozen transfer mid-flow strands the operation

## Grounds-selection shortcut (by protocol shape)

| Shape | Probe first |
|---|---|
| Lending | oracle (§2), liquidation seam + idle-cash dependence (§6), index (§1) |
| Vault / ERC4626 | donation + first depositor (§1), share-transfer records (§1), rounding (§5) |
| DEX / AMM | spot/TWAP pricing (§2), pool-math rounding (§5), fee accounting with fee-on-transfer (§7) |
| Staking / rewards | index/accumulator on every entry+exit (§1), claim-after-loss (§1), epoch boundaries (§5) |
| Bridge / messaging | replay (nonce/nullifier/chainId) (§6), validator/guardian checks (§3) |
| Fork of a known protocol | **diff vs upstream** — every delta, and every *removed* check |
| Anything with hooks/extensions | composition (§4), shared-component state keying (§4) |
