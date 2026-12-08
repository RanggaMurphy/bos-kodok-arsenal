---
name: bounty-report-triage
description: Use when a bug-bounty finding is CONFIRMED and must be turned into a submission that survives triage — HackerOne, Bugcrowd, Intigriti, YesWeHack, direct-email programs, Google VRP/Bughunters, MSRC portal. Covers per-platform reputation/validity economics (H1 N/A −5 vs self-close 0, Bugcrowd accuracy >50%/90d, Intigriti duplicates raise validity, YesWeHack RTFS), the two-part N/A test, title formula, canonical report body order, the 6-clause impact anatomy, the 8 CVSS over-scoring mistakes, the 16-point Needs-More-Info pre-emption checklist, and post-submission mechanics (self-close, duplicate disputes, mediation cooling periods). Trigger on "write the report", "file this finding", "submit", "triage", "N/A", "duplicate dispute", "laporan bug", "kirim laporan".
---

# Bounty Report Writing & Triage Survival

Methodology cherry-picked and rewritten in our own words from
theakshat1/bug-bounty-harness `report-writer` (read in full and verified
2026-11-14; see `~/workspace/custom-skills/ADOPTIONS.md`), fused with house
field lessons (Patchstack, YouTube Studio, GTM, Across, MSRC). Deepened
in Round 4 (Nov 2026) from our own verdict ledger: every decided filing
cited below carries its issue/case ID; filings still pending are marked
pending and prove nothing yet. A proven,
novel bug pays nothing if a triager closes it N/A, Informative, or stalls it
in Needs More Info. Write against the platform's published rubric, not
against your own excitement.

## Refuse to draft until all four hold

- The finding is CONFIRMED by reproduction, not suspected (house recheck
  rule, 13 Nov 2026: re-verify it is not a built-in feature, not a cache
  artefact, not a known issue — before any report file exists).
- The impact crosses a real boundary: the WRONG party gains access, data,
  or money. A flaw where the wrong party gains nothing is below the bar
  (YouTube Studio 585392783, INFEASIBLE — the invite-link clicker gained
  nothing; only the legitimate recipient was activated).
- The vuln CLASS is literally in the program's scope list (Patchstack
  lesson: a real bug in an out-of-scope class = rejection, no payout).
- Evidence was produced on an in-scope asset, with our own test accounts.

## Pre-file recheck gate — the explicit checklist (13 Nov house rule)

Run in order, before any draft exists. Any FAIL stops the filing;
record the kill and move on. Each check carries the case that taught it.

1. **Feature or bug?** Check the behaviour against the product's own
   docs and help text first. Documented behaviour dressed as a bug is
   a rejection (and on some programs a ban risk) — YouTube YS-06b
   (Manager-issued invitation effect) read as a flaw, checked against
   the docs, killed as documented behaviour, never filed.
2. **Cache artefact?** Re-run cold: fresh session, different account,
   cache-busting request. The effect must persist server-side.
3. **Known issue?** Search the program's known-issues list, changelog,
   published audits, and disclosed reports for the same root cause.
   Safe W1 family: real, PoC-proven, takeover-grade — and identical
   to the already-published Ackee finding, whose accepted mitigation
   was procedural. Killed pre-file. Variants of one root cause do
   NOT reset novelty.
4. **Documented design?** Vendor docs, admin guides, and platform
   notes describe behaviour that looks broken (Firebase pass: the
   ±1-minute IAM propagation lag is documented IAM behaviour, not a
   finding). If the docs promise it, it is not a bug.
5. **Fixed in a newer version?** Most programs make fixed-in-newer
   ineligible (Safe's scope states it outright). Pin the tested
   version in the evidence either way.
6. **Class literally in scope?** Quote the scope line. If the class
   needs an argument to fit, it does not fit — Patchstack Pass 3:
   real bug, class outside the accepted types for a non-mVDP plugin,
   rejected under §18.6 with no payout and no CVE.
7. **Wrong-party test.** Name, in one sentence, the party who gains
   access, data, or money and should not. If the honest answer is
   "the legitimate recipient, activated oddly," stop — that is the
   YouTube 585392783 shape, judged INFEASIBLE.
8. **Walk the FULL flow.** Gates and checks can sit one click deeper
   than the first dialog (Polyester lesson: the social-verification
   gate appeared only deeper in the flow). Concluding eligibility —
   or impact — from the first screen is how checks 1–7 get fooled.

A candidate that survives all eight is CONFIRMED. Only then does
drafting start.

## The economics you are writing against

- **HackerOne reputation:** Triaged/Resolved +7 · Informative 0 ·
  **N/A −5** · duplicate after public disclosure −5 · duplicate of an N/A
  −5 · Spam −10 · **self-closed 0**.
- **The N/A two-part test:** a report is N/A-eligible when it "doesn't
  contain a valid reproducible issue, AND the security implications have
  not been demonstrated." A report that reproduces perfectly but merely
  ASSERTS impact is −5-eligible, not 0. Asserted impact is a reputation
  penalty, not a style flaw.
- **A machine may read it first.** Hai auto-triage closes clear duplicates
  and non-issues; title + weakness class + severity + first paragraph are
  its inputs. Severity is also a routing input: under-scoring buries you
  behind other people's Highs; over-scoring routes you to a senior triager
  who downgrades and remembers you.
- **Bugcrowd:** Accuracy = Valid/(Valid+Invalid); **>50% over 90 days is
  required for private invites.** Informational/P5 counts as VALID. Out of
  Scope and Not Reproducible count as invalid — and Not Reproducible is
  almost always a *reporting* defect, not a finding defect.
- **Intigriti:** a **Duplicate INCREASES your validity ratio**; Out of
  Scope decreases it. Don't suppress a submission out of duplicate fear —
  be precise about asset selection instead.
- **YesWeHack:** the **RTFS state** ("Read The Fine Scope") punishes not
  reading the brief, distinct from the finding being wrong.

## Title

Formula: `[Vuln class] in [specific component/parameter] — [concrete
consequence] ([auth context])`, ≤140 characters. **No hedging** —
"possible", "potential", "might", "suspected" read as low confidence to a
scanning triager and feed automated dedupe/routing. No URL in the title on
Intigriti (separate endpoint field).

- ✅ "Stored XSS in User Profile Comments Allowing Account Takeover"
- ✅ "SQL injection in reports.example.com parameter filter="
- ❌ "Possible IDOR" · ❌ "XSS in app.example.com" · ❌ "RFI Injection found"

Per-class instantiations of the same formula:

- **Authz / IDOR:** "Broken access control in [endpoint] lets a
  [low role] [read/modify/delete] another user's [object] ([scale])"
- **XSS:** "Stored XSS in [field] executes in [victim context] —
  [demonstrated session/data consequence]"
- **SSRF:** "SSRF in [parameter] reaches [internal target] —
  [what actually came back]"
- **XXE:** "[Blind] XXE in [surface] — [proven rung only: OOB
  exfiltration of X / read of Y]"
- **Injection:** "SQL injection in [endpoint], parameter [name] —
  [data class demonstrably extractable]"
- **Business logic:** "[Flow] computes [value] from
  [attacker-influenced input] — [per-transaction money consequence]"
  (Across filing shape: the fee mismatch WAS the title.)
- **Invitation / permission lifecycle:** "[Product] [object]
  invitation grants [right] before acceptance and survives rejection"
  — filed twice by us in exactly this shape. Honest titles did not
  rescue either filing (GTM: private duplicate; YouTube: impact bar).
  A title's job is routing, never rescue.
- **Smart contract:** "[Contract/function] lets [actor] [effect] —
  [fund consequence]" (PoC is the evidence; the title carries the
  consequence, not the mechanism.)

## Body, in this order

1. **Summary** — 2–3 sentences: what boundary breaks, who is affected,
   what the attacker gains. Concrete nouns. Never the class name as impact.
2. **Affected asset** — named EXACTLY as the program lists it; quote the
   scope line (automated out-of-scope classifiers read asset selection
   first). Endpoint as TEXT (METHOD /path), component/version, dates.
3. **Preconditions** — accounts needed (count, roles, how created),
   each precondition labelled DEFAULT / COMMON / UNUSUAL; reproducibility
   class (deterministic, or timing-dependent with success rate over N).
4. **Steps to reproduce** — one instruction per line, numbered, minimal;
   name the account used at each step; plant a canary in the victim's
   data (`CANARY-B-7f3a`) so the proof is unambiguous.
5. **Request/response evidence** — raw HTTP as TEXT in fenced blocks,
   tokens/cookies redacted, every URL copy-pasteable. Never screenshot a
   request.
6. **Expected vs actual** — stated separately, one line each.
7. **Impact** — see the anatomy below. Demonstrated and potential in
   SEPARATE paragraphs, potential explicitly marked "not demonstrated".
8. **Mitigations considered** — WAF, CSP, SameSite, CSRF token, rate
   limiting, MFA: each addressed, or "not applicable because…".
9. **Severity** — band + full CVSS vector string + one-line justification
   PER METRIC, plus the honest cap: "Capped at <band> because <limiting
   factor>." Bugcrowd: lead with the VRT entry (Category → Sub-Category →
   Variant), CVSS as support. H1/Intigriti: lead with the CVSS vector.
10. **Remediation** — 2–3 concrete sentences; name the check and where it
    belongs. (Google house rule: keep "Suggested fix" SHORT and
    high-level; Google drafts are plain text like Word, no markdown
    asterisks.)
11. **Testing metadata** — window timestamps, source IP, client versions,
    prior-art check (nearest non-matching disclosed report named), "same
    root cause also affects X, Y, Z" in THIS report (one report per root
    cause — five subdomains sharing one library bug is ONE report; filing
    separately manufactures self-duplicates), conduct note (what you
    read/wrote in accounts you don't own, artefacts removed).

## The impact section is where reports die

**Closed Informative** names a class and asserts textbook consequences
("an attacker could steal cookies and take over accounts" after showing
only `alert(1)`). **Paid** demonstrates six clauses, every one traceable
to a repro step: (a) the specific asset and data, (b) the trust boundary
crossed, (c) the attacker's starting privilege, (d) what the attacker
ends up holding, (e) scale, (f) why existing mitigations don't stop it.

Rule that avoids −5: where you have the primitive but not the chain, SAY
SO explicitly and score accordingly. Claiming an undemonstrated chain is
exactly what converts a would-be Informative (0) into an N/A (−5).

Low-baseline classes that must terminate in a boundary you actually
crossed (shown, not asserted): self-XSS, clickjacking on logged-out
pages, open redirect, missing headers, improperly scoped cookies, HTML
injection claimed as XSS without a WAF bypass, CVE references without a
working PoC, unverified scanner output. For XSS, prove execution with
`document.domain`, not `alert(1)`.

## Evidence-pack minimums per class

The body order above is generic; these are the floor per class — a
draft missing its class minimum is not ready, however good the prose.

- **Authz / IDOR:** A-vs-B request pair against the same object ID,
  B's authenticated-session proof, a canary planted in A's object,
  one control (B's own object behaving normally).
- **XSS:** payload, execution proof in the victim's context
  (`document.domain`, not `alert`), the victim-account view, and the
  CSP/mitigation note.
- **SSRF:** canary server logs (DNS + HTTP, timestamped), the
  internal target's response or a stated timing differential, one
  external control request.
- **XXE:** the internal-entity differential pair, canary logs, the
  minimal impact artefact (hostname-class file first).
- **Injection:** a benign extraction proof (version / current
  database / one canary row), the baseline-vs-injected request pair.
  Never a bulk dump as "proof of scale".
- **Business logic / fee:** the control pair — correct path vs flawed
  path on identical inputs — the arithmetic shown, the per-unit
  excess, and the reproduction count (Across: 4 reproductions +
  clean control).
- **Invitation / permission lifecycle:** two full cycles
  (grant → reject → right still effective), replicated on a second
  container/tenant, timestamps proving the effect precedes
  acceptance (GTM filing shape: 2 cycles × 2 containers).
- **Smart contract:** a runnable PoC (test file) PLUS a control case
  proving the flaw — not the harness — causes the effect (Safe C1:
  4/4 tests including the valid-request control).

## The 8 CVSS over-scoring mistakes

1. `S:C` on a same-app issue (scope change needs a security-authority
   boundary; the metric doesn't exist in CVSS 4.0 at all).
2. `AC:L` when a victim must be logged in or an unguessable token is
   needed (that's `AT:P` in 4.0).
3. `PR:N` when any authenticated session is required — a self-registered
   free account is `PR:L`.
4. `UI:N` on reflected XSS / CSRF / clickjacking.
5. Maxing C:H/I:H/A:H off one leaked field — one user's email is not
   total confidentiality loss.
6. `AV:N` for something only reachable internally.
7. Scoring the chain you imagined rather than the one you demonstrated.
8. Ignoring existing mitigations.

Under-scoring hurts too: severity drives routing, and scoring the
CATEGORY ("IDOR = Medium") instead of the INSTANCE wastes the VRT
"Varies" upside.

**Honesty anchors from our own filings:**

- An invitation-lifecycle flaw where the wrong party gains nothing is
  not a low CVSS — it is below the filing bar entirely (Google:
  INFEASIBLE). Do not score what you cannot file.
- A value-computation mismatch (Across) scores the demonstrated
  per-transaction excess and its integrity impact on users who sign
  the output — not a hypothetical aggregate drain.
- Blind XXE with a DNS hit only scores the SSRF-to-nowhere rung; the
  score rises only when a §4 route in `xxe-bug-hunter` actually
  returns data.
- One record of one user's PII is not C:H. Bulk reach must be
  demonstrated, or the claim comes out of the impact paragraph too.

## 16-point Needs-More-Info pre-emption checklist

Before submitting, confirm all sixteen are answered in the draft:
1 account preconditions · 2 exact endpoint + full raw HTTP as text ·
3 every URL copy-pasteable · 4 expected vs actual separate · 5 asset
named exactly as listed, scope line quoted · 6 severity vector +
per-metric justification · 7 mitigations addressed one by one ·
8 reproducibility class (+ success rate if non-deterministic) ·
9 environment (browser/OS/client/region) · 10 timestamps + source IP ·
11 non-destructive confirmation, what you read/wrote · 12 PoC files
attached ON-PLATFORM, not external links · 13 one report per root cause ·
14 prior-art check stated, nearest non-match named · 15 remediation ·
16 for "Varies"/chains: the facts that elevate it above baseline.

Final checks: the **paper test** (Intigriti) — printable on one sheet and
still understandable; images are guidance, never required. On HackerOne,
run Report Assistant's "Run checks" before submitting (free, grades
against H1's own rubric, not shared with the program pre-submission).
Write so the SUMMARY survives: Bugcrowd's ASE team may edit your text
before the customer sees it; on H1 a Hai summary is what lands in the
engineer's ticket. Your first paragraph is what reaches the decider.

## After submission — mechanics worth knowing

- **Heading for N/A on HackerOne? Self-close instead.** Self-closed = 0,
  N/A = −5. The most underused mechanic on the platform.
- **Needs More Info auto-closes Informative after >30 days** (safe but
  zero bounty). Answer in days.
- **Disputing a duplicate:** argue ROOT-CAUSE and EXPLOIT-PATH
  divergence, never surface similarity. Strong grounds: different code
  path; materially greater privilege crossing; the original was closed
  N/A or Informative (a dup of an N/A costs you −5 — the most urgent
  dispute); the original was already resolved before you filed; your
  submission predates theirs; you were duped against a disclosure that
  postdates you (flips −5 to +2). Never argue "mine is better written" or
  "I found it independently" — first-to-find doesn't care. If duped
  without participant access, ask to be added as an external participant.
- **Mediation cooling (H1):** comment first, wait 5 business days, then
  mediate; never within 7 days of an update; never after 3 months closed.

## When the verdict lands — response playbook (our ledger)

- **DUPLICATE, especially a private canonical (Google):** accept
  immediately. The verdict CONFIRMS the bug is real; there is no
  appeal basis and no credit to chase. Never refile a variant of the
  same root cause — a variant is a self-duplicate. Embargo continues
  until the fix ships. (GTM 585360527: duped 14 minutes after filing
  against private canonical 1469; bug real, reward zero.)
- **INFEASIBLE / below the impact bar:** read the panel's stated
  reason literally. The appeal door is exactly as wide as NEW
  demonstrated impact — impact where the wrong party gains access or
  data. A variant that changes who holds rights but still exposes no
  data is not new impact: YouTube 585392783's Editor/Manager variant
  was assessed after the verdict and no appeal was filed, correctly.
  With no new impact, accept, log the class, and let it steer target
  selection.
- **HOLD is a verdict too:** a verified finding whose impact class
  matches a decided below-bar verdict is deliberately NOT filed —
  evidence preserved, revisit date set. (Google Groups GG-INV-01:
  verified bearer-invite redemption, held from filing because it is
  the 585392783 impact class.)
- **INVALID / documented / known issue:** accept; the failure was in
  our recheck gate, not the panel. Feed the miss back into the gate
  above. (Safe C1: rejected INVALID 13 Nov — documented limitation.
  Safe W1 family: the same miss, caught by the gate pre-file.)
- **Out-of-scope class:** accept when the program's taxonomy is
  explicit; appeal against an explicit taxonomy is not recommended.
  (Patchstack Pass 3, §18.6: real bug, wrong class, closed.)
- **PENDING is a state, not a problem:** MSRC Review/Repro, a Google
  "New" with human review underway, a judging window — log it and
  wait; no nudges, no duplicate filings "to check". Our pending
  ledger at the Round 4 writing: RAAC C-1 (judging to 9 Dec 2026),
  MSRC Case 180669, Across (sent 14 Nov), Hifi, Google 584729096 /
  584729346 / 584745259 / 585367846.

## House channels (not H1/Bugcrowd-shaped)

- **Google VRP / Bughunters:** file via the Bughunters issue tracker,
  plain-text body, evidence as attachments, short high-level Suggested
  fix. Expect fast private-duplicate risk (GTM 585360527 duped in 14
  minutes against a private canonical) — verify hard, file fast, and do
  not re-file variants of a duped finding. Verdicts and comments land in
  the bounty Gmail; the daily bounty-mail check watches them.
- **Direct-email programs** (Across, UMA, Curve, Telegram…): the report
  IS the email — same body order as above, scope line quoted in the
  opening, evidence summary attached as a file, raw artefacts offered
  "on request". Follow the program's own requested format when they
  publish one. Payout routing is stated once, at the end: crypto to the
  personal EVM address or PayPal to the bounty mailbox.
- **MSRC:** portal-only communication; case number + CRM receipt are the
  record; status Review/Repro means no action from us.
- **Embargo (Rangga, 12 Nov 2026):** a filed bug is never shared,
  hinted, or spilled anywhere until verdict/fix — a leak can void the
  report. Methods may be shared; the specific unfixed finding may not.
- **Researcher name:** without KYC use "Rangga Murphy"; with KYC use
  "[legal name redacted]". Settle which applies BEFORE the draft is written —
  it appears in the report header and the platform profile.

## Human-pass checklist — filing prose (added 2026-11-19)

Run this over every filing draft (report body, follow-up email, any prose
a program will read) AFTER the evidence is locked and BEFORE the draft is
shown as final. It codifies the standing human-pass rule (AGENTS.md,
17 Nov 2026) into checkable steps. Order matters: house rules first,
structure second, sentences last.

### 0. House rules outrank everything below
- No internal method or skill names, no house workflow jargon, anywhere
  in the artifact — including code comments in the PoC.
- Fact-lock: every name, number, date, address, and figure stays exactly
  as the evidence states it. Never invent a detail to make prose livelier.
  A claim the evidence only correlates, the draft states as correlation.
- Program-mandated disclosures (AI-use declarations, subject prefixes)
  stay exactly as the program demands. This checklist never removes them.

### 1. Rhythm pass (do this before touching any word)
- Vary sentence length on purpose: short blunt sentences mixed with
  longer ones. No three consecutive sentences of the same length class,
  and none over three clauses — split at four.
- Rotate sentence openers; never three in a row opening the same way.
- Vary paragraph weight; three same-weight paragraphs in a row is a tell.
- After cutting a word or phrase out of a sentence, re-check that
  sentence's shape — a cut that leaves the rhythm MORE uniform made it
  worse, not better.

### 2. Surface tells (English filing prose)
- Inflated significance: "marks a turning point", "plays a vital role",
  "-ing" tails that add no fact ("...highlighting its importance").
  State the fact and stop.
- Vague attribution: "experts say", "industry reports suggest". Name the
  source or drop the claim.
- Reflexive groupings of three, negative parallelism ("not just X, but
  Y") more than once, false ranges, elegant variation (cycling synonyms
  for one thing instead of repeating its correct name).
- Inflated copulas and vocabulary: "serves as", "represents", "delve",
  "pivotal", "crucial", "robust", "seamless", "leverage", "utilize",
  "landscape" (figurative), "showcasing", "highlighting". Prefer plain
  "is/has" and plain verbs. One instance is nothing; a cluster is the tell.
- The same connective ("moreover", "furthermore") more than once.
- More than one em dash as a parenthetical break in a piece; recast with
  commas, a colon, or a full stop.
- Formatting residue: bold-term bullet lists for prose that reads fine as
  sentences, emoji as structural markers, decorative tables, generic
  template headings that do not name the actual content under them.
- Chatbot residue in the deliverable: greetings, "I hope this helps",
  offers to continue, cutoff hedging, process narration ("a review of the
  sources shows..."). State the finding, not the research.

### 3. Structural checks (reports are structured by genre — the tell is
convergence and restatement, not structure itself)
- Theme restatement: the impact point is stated once, where it lands
  hardest. A summary that re-teaches the lesson at the end of every
  section gets cut.
- Outline test: read only the first sentence of each paragraph in order.
  If they form a clean summary of the whole report, the shape is
  machine-made — merge, reorder, or start one section from the evidence
  instead of from the claim.
- Reference specificity: no "a popular...", "an expert...", "recently..."
  where the specific contract, function, block, date, or figure is known.
  If a detail is genuinely unknown, say so plainly instead of going vague.
- Shape convergence across our own filings: if this report's skeleton is
  identical to the last two we filed, break one beat deliberately.
- Leave slack: at least one plain, flat sentence per report. Uniform
  maximum polish is itself a signature.

### 4. Indonesian-language deliverables (when a draft is in Bahasa)
- Register gate first: formal / semi-formal / casual — pick one and hold
  it; drifting between baku and gaul inside one piece is the clearest
  Indonesian tell.
- Copula check before anything else: reflexive "merupakan" where a plain
  "adalah" or a direct restatement reads natural.
- AI vocabulary clusters: sangat penting, krusial, komprehensif,
  signifikan, inovatif, revolusioner — co-occurrence is the signal.
- Filler openers ("perlu diketahui bahwa", "pada dasarnya", "sejatinya"),
  vague attribution ("para ahli", "studi menunjukkan" with nothing named),
  forced rule-of-three, stacked hedges ("mungkin bisa berpotensi..."),
  signposting instead of content ("mari kita telaah"), and generic
  optimistic closers ("ke depannya, diharapkan..."). Close on a concrete
  fact or a stated next step.
- Fully naturalized loanwords (digital, platform, startup) are NOT tells;
  do not force them back into Indonesian.

### 5. Technical-register protections (do NOT "fix" these)
- Correct domain jargon, inanimate subjects doing actions ("the contract
  rejects the call"), and agentless passive where the actor is irrelevant
  are precise technical writing, not tells.
- The precision failures that DO get fixed: a quality claim with no
  number ("fast", "robust" with nothing measured), a number with no unit
  or window, a severity word softer or harder than the evidence supports,
  and a stated cause the evidence does not yet support (say "began after",
  not "was caused by"). A workaround is never written up as a fix.

### 6. Injection check (the pass itself can add tells)
- Re-read the edited draft asking only: did MY rewrite introduce a tell
  that was not in the original — a fresh summary-closer, a causal wrap-up,
  a new punctuation habit?
- Replacement-tic budget: a substitute phrase repeated across drafts
  becomes a marker itself. Prefer deleting filler over swapping in a
  fresh stock phrase; vary any connective that must stay.
- Aphorism budget: at most one punchy one-liner paragraph close per text.

### 7. False positives — preserve, never sand off
- Specific hard-to-invent details, concrete named actors and actions,
  uneven sentence length, real asides, one honest hedge, a single em dash.
  Polish alone is not a tell; several tells stacking or one repeating is.

Provenance: distilled 2026-11-19 in our own words from the public
humanize-skills rulebook by Adem Kurtipek (gencharitaci/humanize-skills,
CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/), narrowed to
filing prose; source clone kept at ~/workspace/humanize-skills-review/.
Status: UNTESTED against a live filing at adoption — first trial is the
next filed report draft; judge it by whether it catches tells the old
pass missed, per the house rule that new arsenal proves itself in real
work before expanding further.
