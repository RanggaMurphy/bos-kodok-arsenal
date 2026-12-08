# Foundry PoC Template

Two modes. **Mode 1 (local snapshot) is our default** — Defender contests and
most program repos judge a code snapshot, so deploy the snapshot's own contracts
in the test and drive them. **Mode 2 (fork)** is for Immunefi programs where the
finding must be shown against deployed state at a pinned block.

Rules for every PoC:
- Lives in the work copy as a *new* test file; shipped code is never edited
- Prints before/after numbers — the printed output is the evidence
- Ends in an assertion on the *impact* (attacker delta / funds trapped / state
  broken), not on "didn't revert"
- Runs twice with identical results before it counts as confirmation
- Hardhat equivalent is acceptable when the repo is Hardhat-based (same
  structure: setup → attack steps → numeric assertions → printed deltas)

> Source note: adapted from awarexone/Agentic-Bug-Hunter
> @ `8060af0c1b0b6ecc6595ee3261f50aa613038620` — `web3/04-poc-and-foundry.md`
> (production PoC template), `skills/web3-audit/SKILL.md` (condensed template),
> `docs/smart-contract-audit.md` (PoC structure). Re-based to snapshot-first.

## Mode 1 — local snapshot deployment (default)

```solidity
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import "forge-std/console.sol";
// Import the snapshot's own contracts — paths relative to the work copy.
// import {Target} from "../src/Target.sol";

/**
 * @title [Program] — [one-line bug statement]
 * @notice Demonstrates [named impact] via [root cause in one phrase].
 *         Judged snapshot: [repo] @ [commit]. Run: forge test --match-test test_exploit -vvvv
 */
contract ExploitPoC is Test {
    // Actors: unprivileged attacker; a normal user for victim-side state.
    address attacker = makeAddr("attacker");
    address victim   = makeAddr("victim");

    function setUp() public {
        // Deploy the in-scope contracts exactly as the snapshot ships them,
        // with the snapshot's own default parameters. Record every deviation
        // from deployed reality here — a triager will ask.
        // Fund actors with deal() / mint as the protocol intends.
    }

    function test_exploit() public {
        // BEFORE — record and print the state the impact is measured against
        uint256 poolBefore = 0; // e.g. token.balanceOf(address(pool))
        console.log("pool funds before:  ", poolBefore);

        // ATTACK — exact calls, exact order, attacker only.
        // No owner/keeper/oracle step may do anything unusual (platform gate).
        vm.startPrank(attacker);
        // ... attack steps ...
        vm.stopPrank();

        // AFTER — measure the EFFECTIVE result, assert the named impact.
        uint256 poolAfter = 0; // re-read
        console.log("pool funds after:   ", poolAfter);
        // Example assertions — match the platform's impact definition:
        // theft:      assertGt(attackerGain, 0) and quantify % of pool
        // >20% gate:  assertGt(poolBefore - poolAfter, poolBefore / 5)
        // freeze:     assertTrue(the frozen path reverts / funds unrecoverable)
    }
}
```

Checklist for the snapshot setup:
- [ ] Parameters are the code's own defaults (or the program's documented
      launch params) — if a cap/limit is a launch parameter you cannot verify,
      state that in the report and make the claim the *ratio/mechanism*
- [ ] Attacker starts with only what any unprivileged account can obtain
- [ ] The impact assertion uses effective deltas (balances/state after − before),
      never the amounts *requested* by the calls

## Mode 2 — fork of deployed state (Immunefi live programs)

Same skeleton; replace `setUp()` with a pinned fork and load deployed contracts:

```solidity
uint256 constant ATTACK_BLOCK = 18_000_000; // pin for reproducibility
address constant TARGET = 0x...;            // deployed, in-scope address

function setUp() public {
    vm.createSelectFork(vm.envString("MAINNET_RPC_URL"), ATTACK_BLOCK);
    vm.label(TARGET, "Target");
    // Fund the test contract / attacker with deal(token, who, amount)
}
```

- Pin the block; print it. An unpinned fork PoC is not reproducible
- Local fork only — never broadcast anything to the live chain

## Cheatcode quick list

```solidity
vm.prank(who) / vm.startPrank(who) / vm.stopPrank()  // caller control
deal(token, who, amount)          // set ERC20 balance (forge-std)
vm.deal(who, amount)              // set ETH balance
vm.warp(ts) / vm.roll(block)      // time / block control (staleness, deadlines)
vm.expectRevert(bytes)            // assert a path is blocked (freeze proofs)
vm.store(addr, slot, value)       // write storage (setup only — disclose it)
vm.mockCall(addr, data, retval)   // mock an external dependency (disclose it)
vm.sign(pk, digest)               // signature/replay PoCs
vm.snapshot() / vm.revertTo(id)   // A/B paths in one test
```

Any `vm.store`/`mockCall` used to *create* the vulnerable condition (rather
than to set up ordinary state) invalidates the PoC — the condition must arise
from the contract's own logic.

## Passing output looks like

```
[PASS] test_exploit() (gas: 1234567)
Logs:
  pool funds before:   10000000
  pool funds after:    5999999
  attacker gain:       4000001   (40.0% of pool funds)
```

Paste this output into the report. If the numbers don't show the claimed
impact tier, the finding isn't ready — back to the triage gate.
