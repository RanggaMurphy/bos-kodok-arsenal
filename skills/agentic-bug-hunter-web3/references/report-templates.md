# Report Templates — Guardian Defender + Immunefi

> Source note: Immunefi material adapted from awarexone/Agentic-Bug-Hunter
> @ `8060af0c1b0b6ecc6595ee3261f50aa613038620` — `skills/report-writing/SKILL.md`,
> `web3/05-triage-report-examples.md`, `docs/smart-contract-audit.md`.
> Guardian Defender structure is our own, proven in the RAAC contest
> (submission 2026-11-11). Merged and deduplicated.

## Writing rules (both platforms)

1. **Impact first.** Sentence 1 states what an attacker gets, in plain words,
   with numbers. Triagers skim; bury nothing.
2. **Never** "could potentially", "may allow", "could be used to". Either the
   PoC does it or the claim comes out.
3. **Root cause, not symptom.** Name the file, function, and line; quote the
   vulnerable code; give comparison evidence when it exists
   ("consumer A enforces X at line N; consumer B discards it").
4. **Quantify from the PoC output** — paste the before/after numbers, not
   "test passes". State scale assumptions explicitly (fixture scale vs
   deployed parameters; when the claim is a ratio, say so).
5. **One bug per report.** Variants of one root cause go in the same report
   as variants, never as separate submissions.
6. **Short.** If a section doesn't help the triager verify, cut it.

Title formulas:
- Defender: state the mechanism + the scale claim
  (`Stale appraisals accepted at full value by the LendingPool — one address
  can create bad debt exceeding 20% of pool funds`)
- Immunefi: `[function] in [Contract] — [root cause in ≤10 words] leads to
  [quantified impact]`

---

## Template A — Guardian Defender

Fields on the form: Issue Title · Issue Description · Proof of Concept
(optional, Markdown, **< 10,000 characters**) · Required Confirmations.

### Issue Title
```
[Mechanism] in [component] — [who] can [steal/trap] [amount or % of funds] ([context note, e.g. prior-finding remediation absent])
```

### Issue Description
```markdown
## Summary
[2–4 sentences: what the flaw is, where, and the demonstrated effect with
numbers — % of pool funds affected, health factor, amounts from the PoC.]

## Vulnerability Details
**Contract:** `File.sol` — `functionName()` (line N)
**Bug class:** [class from the checklist]

[Root cause. Quote the vulnerable code. Show the inconsistency/comparison
evidence. Explain why existing safeguards don't stop it — including why any
related prior finding's fix does not cover this code.]

## Steps to Reproduce
1. [Local setup: repo, commit, how the fixture mirrors the judged code]
2. [Run: exact command, e.g. `npx hardhat test test/probes/probe6.test.js`]
3. [Observed result, with the PoC's printed numbers]

## Recommended Fix
[Concrete change, before/after where short. Tie it to the root cause.]
```

### Proof of Concept field
- Paste the *essential* probe/test code + its printed output. Over 10,000
  chars gets rejected — trim: keep the gate-proving test in full; summarize
  supporting probes with their exact observed results and file paths.
- Must visibly demonstrate both Critical confirmations (scale + no trusted
  party), since confirmation 3 certifies the PoC reflects them.

### Pre-submit checklist — Defender
```
[ ] Title states mechanism + scale
[ ] Description uses the 4 headings above, no leftover template text
[ ] PoC field < 10,000 characters and runs from a fresh checkout
[ ] CONFIRMATION 1 honest: >20% of funds stealable/trapped, short window — PoC numbers prove it
[ ] CONFIRMATION 2 honest: no trusted party must err or act maliciously in the PoC sequence
[ ] CONFIRMATION 3 honest: the pasted PoC reflects both of the above
[ ] Contest terms read/agreed (checkbox 4)
[ ] Root-cause duplication check re-run against the final text (not from memory)
[ ] User submits from their own account — hand over paste-ready text only
```

---

## Template B — Immunefi

```markdown
# [function] in [Contract] — [root cause in ≤10 words] leads to [quantified impact]

## Summary
[2–3 sentences max: bug, location, what it enables, headline number.]

## Vulnerability Details
**Contract:** `Contract.sol`
**Function:** `functionName()`, line N
**Bug class:** [class]

**Vulnerable code:**
[quoted snippet with the flaw marked]

**Comparison evidence:** [sibling/consumer that does it correctly, if any]

**Root cause:** [why the flaw exists and why safeguards miss it]

**Attack path:**
1. [exact call + params]
2. [state change]
3. [attacker ends with …]

## Impact
**Impact in scope (verbatim from program page):** "[exact impact text]"
**Severity:** [per that impact's tier]

[Quantified: $X / Y% of TVL at risk, from PoC numbers. Preconditions listed.
Repeatability stated.]

## Proof of Concept
[Runnable Foundry/Hardhat test — pasted code, pinned block if forking,
console output with before/after numbers. Must compile and pass cleanly.]

## Recommended Fix
[Concrete change with before/after snippet.]

## References
- Vulnerable code: `Contract.sol` line N (deployed `0x…` / contest commit …)
- Related prior finding (if any): [why this one is DIFFERENT in root cause]
```

Immunefi rules that shape the text:
- PoC **must** be runnable code — steps/pseudocode are rejected
- Impact must be selected from the program's "Impacts in Scope"; quantify
  against it (e.g. % of funds directly affected drives % -based rewards)
- One bug per report; don't bundle variants of one root cause as separate reports
- Never test on mainnet/public testnet — local fork only (ban risk)

### Pre-submit checklist — Immunefi
```
[ ] Finding passed the platform gate AND the 7-Question Gate
[ ] Title follows the formula; first sentence = exact impact
[ ] Impact text quoted verbatim from the program page
[ ] PoC runs from fresh state; output numbers pasted
[ ] Fix is 1 concrete change, proves root-cause understanding
[ ] No "could potentially / may allow" anywhere
[ ] Known-issues list re-checked today (not from memory)
```

## If a triager pushes back (downgrade counters)

| They say | Counter with (only if true) |
|---|---|
| "Requires authentication / an account" | "Attacker needs only a free standard account — no role or permission" |
| "Limited impact" | "Affects [N] users / [X]% of pool funds / $[amount] at risk — from the PoC" |
| "Already known" | "Which report/finding ID? I searched [sources]; root cause differs because …" |
| "By design" | "Point to the documentation stating this is intended — the code's own [sibling check] shows it isn't" |
| "Not exploitable" | "The PoC output shows the exact resulting balances/state — reproducible from a fresh checkout" |

Never argue a point the PoC doesn't prove. Concede and accept the honest tier.
