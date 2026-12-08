# 7-Question Triage Gate (second filter)

Run **after** the platform gate (Guardian Critical confirmations / Immunefi
named impact) and **before** any report writing. Ask in order. One wrong answer
= kill or downgrade — do not write around it. Output one decision per candidate:

- **PASS** — all 7 answered correctly; proceed to report
- **KILL [Q#]** — failed at question N; record the reason in FINDINGS.md, move on
- **DOWNGRADE** — real bug, claimed severity/impact too high; restate honestly
- **EXTEND** — real only in composition with another behavior; prove the
  composed path end-to-end locally first, then re-run this gate

> Source note: adapted from awarexone/Agentic-Bug-Hunter
> @ `8060af0c1b0b6ecc6595ee3261f50aa613038620` — `web3/05-triage-report-examples.md`
> (web3 7-Question Gate), `skills/triage-validation/SKILL.md`,
> `bughunter/agents/validator.md`, `web3/01-foundation.md` (triager
> counter-questions). Re-based onto our platform gates and local-PoC workflow.

## The 7 questions

### Q1 — Can an attacker do this RIGHT NOW, step by step?
Complete, from the PoC (not from imagination):
```
1. Setup:  [accounts/roles/capital needed — all attacker-obtainable]
2. Call:   [exact contract, function, params, order]
3. Result: [what the attacker ends with that they didn't start with]
4. Cost:   [gas + capital + fees]
5. ROI:    [gain vs cost]
```
Cannot fill steps 2–3 from a *running* PoC → **KILL Q1**. Needs >2 unusual
preconditions at once → **KILL Q1**.

### Q2 — Does the impact still match the named impact claimed at the platform gate?
Re-read the program's impacts list and your quantified PoC numbers. The
mechanism may be real while the *tier* is wrong (yield vs principal, temporary
vs permanent, subset vs all users). Mismatch → **DOWNGRADE** to the honest tier;
no tier at all → **KILL Q2**.

### Q3 — Is the root cause really in the in-scope code?
Exact contract/file in the judged snapshot. Root cause in an unchanged upstream
fork region, an out-of-scope contract, or a third-party dependency (oracle
network, standard library) → **KILL Q3** (context is not scope).

### Q4 — Does it survive the trusted-party test *in practice*?
The platform gate asked this abstractly; here check the PoC's actual call
sequence: does any step quietly assume an owner/keeper/oracle does something
unusual, misconfigures, or goes malicious? "Admin can X" = centralization =
**KILL Q4**. Salvage only if the sequence triggers with privileged parties
behaving exactly as designed.

### Q5 — Is it already known — anywhere?
Check ALL of: the burned map built at recon; prior audit PDFs (search
"Acknowledged", "Risk Accepted", "Won't Fix", the finding IDs); the project's
own docs/NatSpec (documented known behavior, e.g. a NatSpec warning describing
exactly this misuse); disclosed reports / known-issues lists; the contest's own
fix-pending or remediation notes. Match on **root cause**, not title. Known →
**KILL Q5**. Edge case: an acknowledged issue plus NEW surrounding code creating
a NEW path is a new bug — but the report must prove the new path explicitly.

### Q6 — Is the economics real at deployable parameters?
Use the PoC's numbers: attacker profit (or funds trapped) vs cost, and the
affected share of the pool/TVL. Red flags: impact only at fixture-only caps or
zero liquidity; attack cost ≥ gain; loss bounded by an already-socialized amount
with no attacker trigger. Fixture-scale PoCs are fine **only** when the claim is
the ratio/mechanism and that ratio holds at realistic parameters — say so
explicitly. Fails → **KILL Q6** or **DOWNGRADE**.

### Q7 — Would a triager kill this in 60 seconds?
Run the triager's own checklist against your draft-to-be:
- [ ] Title names a named impact, not just a bug class
- [ ] Vulnerable function identified (file + function + line)
- [ ] Root cause explained; comparison evidence where it exists
      ("consumer A checks X, consumer B doesn't")
- [ ] PoC runs clean from a fresh checkout and prints the impact numbers
- [ ] Severity matches the quantified impact — when borderline, round DOWN
- [ ] Not on the program's known-issues list (re-checked, not from memory)
- [ ] Recommended fix is concrete and proves root-cause understanding
Any box you can't tick → fix before submitting, or **KILL Q7** if unfixable.

## Disprove-yourself pass (before Q1, 5 minutes)

Try to kill the finding first — one YES = kill:
1. Is there an upstream check I missed that actually prevents this?
2. Is this documented intended behavior (whitepaper, NatSpec, design doc)?
3. Does exploitation require admin/privileged access?
4. Is exploit cost greater than gain?
5. Was this flagged in a prior audit as acknowledged / risk accepted?
6. Is the "affected" value or data already public / already lost?

## Downgrade triggers (apply mechanically)

| Condition | Effect |
|---|---|
| Requires a specific admin configuration | −1 level |
| Impact limited to a small subset of users | −1 level |
| Needs a long window (>24h) to exploit | −1 level |
| Protocol can detect and pause before loss completes | −1 level |
| Yield loss, not principal loss | −1 level |
| Theoretical, no practical attack path | Info — do not submit as higher |
| Attack cost > attacker gain | Invalid — kill |

## Kill-fast rules

- **5-minute rule:** can't fill Q1's template in 5 minutes from the PoC → move on
- **Never certify around a failed gate:** ticking a platform confirmation you
  haven't proven risks the account's credibility and taints legitimate submissions
- **Fresh gate per bug:** a second finding gets its own full run — never
  "similar to my other report"
- **Overclaiming is a cost:** severity claimed > severity proven damages every
  future submission on that platform; honest Low beats invalid Critical
