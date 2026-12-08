# Rigorous Hunt Method — Evidence-Driven Bug Bounty Operating System

Distilled 2026-11-16 from a full day of guided hunting (NiceHash gate
investigation + Trezor preflight), taught step-by-step by Rangga's
bug-bounty friend and ratified live by Rangga. This is the house method
for any serious hunt: it governs how evidence is gathered, how
experiments are designed, and how verdicts are worded. Companion skills
screen programs (`bounty_program_prepass`) and shape reports
(`bounty-report-triage`); this skill governs the work in between.

## 1. Evidence classes — never merge them

- Keep three classes strictly separate: (A) official documentation,
  (B) live API/system responses, (C) UI observation. Never assume they
  agree. When they disagree, record an AMBIGUITY — never guess which
  one is right and never silently pick the convenient one.
- A platform's public pages systematically hide gates (fees, residency,
  status). Ground truth lives in the logged-in dashboard, the live
  flow, or the system's own replies. A prepass verdict is provisional
  until a live check confirms it.
- Verbatim quotes with sources and timestamps beat paraphrase.

## 2. Baseline before change

- Record the complete baseline (state, requests, responses, balances)
  BEFORE changing any configuration. Never ruin a baseline to rush a
  result or chase an HTTP 200.
- Verify EFFECTIVE values from receipts and post-state reads, never
  from the request you sent (msg.value != absorbed value; a SENT label
  != delivery; a 200 != correct state).

## 3. Controlled experiments

- One deliberate change, one retry, one untouched control. Isolate a
  single variable; everything else byte-identical to the baseline
  attempt (same key, endpoint, body, object).
- Write the interpretation table BEFORE running: for each possible
  outcome (success / same error / new error / change fails to save),
  state in advance what it would prove. A new error after a change =
  the validation stage moved; interpret it separately, do not retry in
  a loop.
- A change that fails to save or persist invalidates the experiment —
  no retry follows from an invalid setup.
- Conclusions stay scoped to the account, endpoint, operation, and
  conditions actually tested. Never generalise one test into a claim
  about a whole system.

## 4. Controls and scoped verdicts

- Every cross-account/negative test is paired with an owner positive
  control on the SAME object. No positive control = the verdict is
  INCONCLUSIVE, never "blocked" or "clean".
- A denial proves the access control worked on that test only.
- Access success is not a vulnerability until the object is proven
  private AND the access genuinely improper; public-by-design access
  is a negative result.
- Existence oracles and similar observations are documented as
  observations, explicitly NOT findings, when practical impact is
  negligible (e.g. unguessable UUIDs).

## 4b. Reach, receipt, effect — prove each stage separately

For any message-passing or relay trust boundary, three stages are
routinely conflated and must be evidenced independently:
(1) the attacker can SEND a message to the channel,
(2) the victim component actually RECEIVES it,
(3) the victim receives AND USES an attacker-chosen value (origin,
identity, amount) in a downstream trust decision.
Success at stage 1 proves nothing about stages 2 or 3. Record every
variant's result per stage, and name the exact stage where it stopped.
A failed attacker variant is only interpretable against a working
legitimate baseline: control worked, or experiment broken — the
baseline decides which.

## 5. Proof tiers — tier by local proof, never by scariness

- Tier A: proven locally, end-to-end, with impact — report-ready.
- Tier B: mechanism verified, impact unproven — a work queue item,
  not a finding.
- Tier C: suspicion closed with evidence — negative-clean, scoped.
- Candidates are experimental questions, not bugs. One lane, one
  verdict; one root cause, one provenance — never split one root
  cause into two reports, never merge two lanes' candidates early.

## 6. Corpus first — the exclusion map

- Screen every candidate against the public corpus (audits, resolved
  lists, advisories, writeups) BEFORE developing it. Old areas are an
  exclusion map, not a hunting ground.
- Absence of a public report is not evidence of a fresh candidate.
  Undisclosed-but-paid findings are a documented blind spot; say so.
- Motto: fresh attack surface, distinct root cause, demonstrable
  impact. A candidate in an old bug family stops before it becomes a
  duplicate. Re-skinning an old bug with a new input or trigger path
  is not a new root cause.
- Duplicate economics vary by program (e.g. shared-reward splits);
  a possibly-shared reward never substitutes for a genuinely new
  root cause.

## 7. Surface mapping discipline

- Fresh surfaces are labelled UNVALIDATED SURFACE, never "candidates".
  Preparation must not silently turn into hunting before a gate opens.
- Something suspicious noticed during mapping is recorded as a
  location-only note ("noticed, not examined") — no opportunistic
  probing.

## 8. Gates before hunting

- Preflight/prepass gates are decided one by one with a three-way
  taxonomy: PASS (succeeded with repeatable evidence), FAIL teknis
  (the thing itself failed), BLOCKED lingkungan (a dependency, resource,
  or external prerequisite is unavailable — e.g. this VM's cell-wide
  UDP block killing the Trezor emulator test transport).
- A blocked gate is a legitimate terminal state: record it as
  environment-blocked; never force the work around it, never dress a
  block as a success, never quietly rewrite platform policy (firewall,
  safeguards) to unblock yourself — that is an owner's decision.
- Hunt-start conditions are written down in advance (e.g. Lane 2 opens
  only when: capability officially available + account past gate 1 +
  one own baseline object created + read-back path working). Work
  does not start because conditions feel close.

## 9. Escalation beats guessing

- When passive investigation reaches its limit (public evidence cannot
  distinguish the remaining hypotheses), stop spending requests and
  ask the system owner ONE narrow, factual question: state what was
  confirmed, the exact error, and the precise question. No vulnerability
  speculation in the question.
- An undocumented error code is not a finding. Never convert an
  unexplained gate, however sloppy its documentation, into a bounty
  report without proof of a security boundary violation and impact.
- Follow the owner's decision table for the reply (official procedure
  -> follow it, then validate the baseline; global disablement ->
  environment-blocked; temporary -> wait for recovery confirmation;
  extra prerequisite -> evaluate before acting; no reply -> stay on
  hold, invent nothing).
- Never bypass an organisational restriction by manipulating identity
  or borrowing someone else's organisation. The goal is understanding
  the official prerequisites.

## 10. Choosing surfaces — five criteria, not ceiling size

Compare candidate surfaces on: (1) scope that is actually eligible,
(2) public corpus and duplicate families, (3) room for distinct root
causes (untested trust boundaries), (4) PoC reproducibility in OUR
environment (check the transport/toolchain facts early — cf. the UDP
lesson), (5) submission friction vs our rules (free email intake, no
KYC wall, no video call, verified-report standards). A smaller ceiling
with a controllable reproduction path beats a bigger ceiling behind
an environment block.

## 11. Correspondence and identifiers

- Identifiers keep their true labels forever (an Organization ID is
  never written under a "User ID" label, even with a clarifying
  parenthesis). Let the counterparty match identifiers to their
  internal identity themselves.
- Ongoing correspondence is answered by replying in the same thread.
  If the reply tool fails, say so openly before using a fallback send.
- Verify the recipient from the send echo before reporting delivery.

## 12. The closing principle

Close with evidence, not with a forced report. Zero findings is a
valid audit outcome. A lane that dies gets its reason recorded and
work continues per dependency. Findings are never manufactured to
justify time spent — one well-contextualised response is worth more
than twenty extra requests that answer no new question.

## Worked precedents (16 Nov 2026)

- NiceHash 5051->5096: baseline (toggle OFF -> 5051) vs single-change
  experiment (toggle ON, byte-identical request -> 5096) proved the
  "Buying Hashrate" switch was the 5051 gate, causally, in tested
  scope. Funded re-test (0 -> 0.01 TBTC, response unchanged) then
  eliminated the balance hypothesis the same way. Both times: one
  variable, one call, interpretation fixed in advance.
- Trezor preflight: three gates PASS (pin, pinned-nightly toolchain,
  emulator build) and reproducibility honestly recorded BLOCKED
  lingkungan (VM UDP policy) instead of being forced or hidden —
  which immediately redirected the surface choice to Suite/Connect vs
  Blockbook on reproducibility grounds.
