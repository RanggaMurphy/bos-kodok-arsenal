# Check a Bug Bounty Program Before Hunting

Gate checklist, deepened in Round 4 (2026-11-14) with a kill-pattern corpus built from our own case history (Patchstack, huntr, Safe, YouTube Studio, GTM, Google Groups, Immunefi, Telegram — cited inline). Thin by design: this file screens; it does not hunt.

## Verify eligibility from the official source

- Open the official program page, scope page and submission rules before you start any probing.

- Copy the eligibility rules verbatim into the pass note with the source URL and the date you checked them.

- Record whether identity verification or KYC is required and whether it happens before submission, at submission or only at payout.

- Check Indonesia in the KYC issuing country list before any probing.

- Check which document types the live KYC flow offers for Indonesia and record the result as Indonesia absent or passport only or KTP accepted.

- Confirm the live flow while logged in without submitting a document and record the verbatim live flow evidence with the date you checked it.

- Treat Indonesia absent or passport only as NO-GO when the user has no passport and bring the gate to the user before hunting.

- Read the target program own logged in page for the minimum reputation and compare it with the current reputation and record both before probing.

- Treat KYC alone as acceptable and treat a paid submission gate as a blocker, and stop the pass when payment is required to submit.

- Pause at a material eligibility gate and report it to the user instead of offering a workaround around the gate.

- Record the reward currency, the payout range and any platform that must host the submission before you probe.

- Check the fee gate on the **specific program's** page, never at platform level. Worked example — Immunefi (verified 14 Nov 2026): pay-to-submit is per-program, and each program page carries its own "Pay to Submit" field (Cosmos and Lombard charge a non-refundable USDC fee from a verified wallet; MagpieXYZ is free). A platform-wide assumption is wrong in both directions. A paid field on the target program = blocker, per the house rule; a free field = proceed. Note any fee-credit scheme (Immunefi Credits, from 2 Nov 2026, refund the fee as credit for valid reports including duplicates and private known issues) — it softens the cost of a paid program but does not lift the house blocker.

- Record which researcher name the program context requires: **"Rangga Murphy"** where there is no KYC, **"[legal name redacted]"** where KYC applies (house rule, 12 Nov 2026). Get this wrong and attribution or payout paperwork breaks later.

- Verify the payout rail can actually reach the researcher (Indonesia) from the official source — e.g. the rail's supported-recipient country list — and record it. Where the rail is unpublished (Telegram: no rail stated anywhere official), record UNVERIFIED and treat the first payout as the proof point: that caps the verdict at GO-WITH-CONDITIONS and argues for one solid first report rather than a batch.

## Verify the live product, not the rules text

- Guidelines, FAQ and landing pages are marketing-age text; the live board and product are the program. Before any hunt time, open the actual submission surface (board, form, portal) and confirm it exists and accepts reports today.

- Case — huntr (14 Nov 2026): the prepass passed on guidelines text (GO-WITH-CONDITIONS), but the live check found the bounty board gone (`/bounties` 404). The front was dead before any signup. Permanent lesson, recorded in MEMORY.md: guidelines/FAQ text ≠ live product — live-board verification is a mandatory gate.

- If the live surface cannot be verified from the prepass environment (JS-gated board, login wall), the verdict caps at **GO-WITH-CONDITIONS** and hunt start is blocked until it is verified in a real browser or session. Never let a rules-text GO start lab time.

- Extend the check per target, not just per program: where amounts or pools are set per asset (huntr per-repo pools), confirm the specific target's pool is live and non-zero before investing in it. A $0 or exhausted pool discovered after a pass is a prepass failure.

- Stale-text rule: where an old official post and the current program page disagree, the live page governs. Worked example — Telegram: 2013/2015 blog posts quote a $500 floor; the current program page says $100. Record the disagreement and use the live figure.

## Sweep duplicates beyond audits and repos

- Build the duplicate sweep before you read code for a finding, and record every source you checked even when it returns nothing.

- Search the official blog, incident announcements, security advisories, governance forum and post mortems for the same root cause.

- Search prior audit reports, contest findings, published findings and the program known issues list for the same root cause.

- Compare each candidate against the sweep by root cause, affected function and affected accounts, and treat a match as a duplicate.

- Use the Hifi miss as the worked example, where a 29 Oct 2026 governance attack post on the official blog was missed because the sweep covered only the audit report and the public repo.

- Record the wallet addresses, transaction hashes or finding IDs from any matching incident so a later check can tell a new incident from the old one.

## Cross-check scope against bounty-targets-data

- Cross-check the official scope against **arkadiyt/bounty-targets-data** (machine-readable scope dumps for HackerOne, Bugcrowd, Intigriti, YesWeHack, Federacy and HackenProof, refreshed roughly every 30 minutes; adopted 2026-11-14). Use it to catch assets the brief page renders poorly and to diff scope between passes.
- The feed never overrides the live brief: when the two disagree, the official program page wins and the disagreement itself is recorded in the pass note.
- A wildcard entry in the data does NOT prove every subdomain is in scope — the dataset carries that caveat itself. Confirm per-asset-class against the brief before recon treats a host as in scope (see `bounty-recon`, gate zero).

## Check tracker dates and your own history before ranking a program fresh

- Treat a tracker change date as a first snapshot date, not a program change, until the live program page confirms a change.

- Open the live program page, the live submission surface and the live reward or scope text for every program a tracker flags as recently changed, and record what the live source shows with the date you checked it.

- Drop a tracker flag when the live source shows no change, and record the flag as a snapshot artifact in the pass note so the next sweep does not rank the same program fresh again.

- Read your own tracked notes and closed front records for the program before you rank it or present it as ready to hunt.

- Treat a program or lane that closed negative clean as closed, and do not present it as the ready lane until a new mechanism, a new surface or a documented trigger reopens it.

- Name the trigger that reopens a closed front in the pass note, and bring the reopening to the user before any lab time starts.

- Case in point: six programs flagged as changed in seven days in the 21 Nov sweep proved to carry tracker first snapshot dates, not program changes, including Nomad, Bucket, SNS, Liquity, HyENA and Klima.

- Case in point: the Liquity periphery was presented as ready to hunt on 21 Nov although it had closed negative clean on 17 Nov with 14 hypotheses and 0 candidates, and the hunt was stopped after the user had already said to start it.

## Known kill-patterns — screen every program and every candidate

Run this list at prepass time and again at candidate-selection time. Each pattern names the tell, our case, and the decision it forces.

- **K1 — The class sits in a carve-out of the program's own accepted-types list.** Tell: the rules enumerate accepted classes *with conditions* (role, impact object, tier), and the candidate matches the class name but not its conditions. Case — Patchstack Pass 3 (rejected 13 Nov 2026, §18.6): a real, lab-verified broken-access-control bug in WP Job Openings 4.2.2 was rejected because PII/attachment-only exposure is processed only for mVDP-scope software and accepted BAC must reach significant objects (API keys/secrets, password hashes, backup/SQL files). Decision: **candidate NO-GO** unless class *and* every stated condition match literally. Screen candidates against the accepted-types list literally (§3.9 in Patchstack's rules), not by class-name resemblance.

- **K2 — The carve-out is already recorded in your own prepass and selection ignored it.** Tell: the pass note quotes the condition, but the candidate was chosen by class name anyway. Case — same Patchstack rejection: our PROGRAM.md had the mVDP/PII carve-out written down before the pass started; it was not applied at selection time. Decision: the literal screen (K1) is a **per-candidate step at selection**, not a per-program step at prepass. A prepass that records a condition nobody re-reads is decoration.

- **K3 — The behaviour is documented, or matches a published finding with an accepted mitigation.** Tell: a prior audit/finding/known-issue describes the same root cause, or the docs describe the behaviour and its (possibly procedural, opt-in) mitigation. Case — Safe W1 (killed at recheck, 13 Nov 2026): the stale-confirmation takeover was real, proven end-to-end, and takeover-grade — and identical in root cause to the published Ackee W1 finding, whose "fix" is an accepted opt-in mitigation (`invalidateNonce()`); the program counts known issues as ineligible. Decision: **NO-GO regardless of severity.** A documented behaviour dressed as a bug is a rejection (and on some programs a credibility/ban risk), not a finding.

- **K4 — The wrong party gains nothing.** Tell: walk the impact and ask who ends up with access or data; if the party who should not benefit gains neither, the mechanism being broken is not enough. Case — YouTube Studio issue 585392783 (verdict INFEASIBLE, 13 Nov 2026): the bearer invite-redemption flaw was real, but the clicker gained no access — membership activated only for the originally invited account — so it fell below the VRP bar. Decision: **NO-GO.** At prepass, prefer programs whose grid pays for the impact shapes your lanes actually produce; at selection, name the gainer or kill the candidate.

- **K5 — Same impact class as a fresh adverse verdict on the same program.** Tell: a sibling finding was just judged infeasible/invalid there, and the new candidate differs in mechanism but not in who-gains-what. Case — Google Groups GG-INV-01: bearer-redemption verified in the lab, but **HELD from filing** (Rangga's decision, 13 Nov 2026) precisely because it is the same impact class as the YouTube Studio INFEASIBLE verdict, with an expiry recheck planted instead. Decision: **HOLD** — file only with a differentiator that changes the impact answer, or on the user's explicit word. Do not spend a filing to re-ask a question the program answered this month.

- **K6 — The duplicate is private and cannot be screened out.** Tell: the program has no public tracker/corpus for the relevant component, so no sweep can prove novelty. Case — Google Tag Manager issue 585360527 (13 Nov 2026): verdict **DUPLICATE of private canonical 1469** arrived 14 minutes after filing; the bug was real and confirmed by the verdict itself. Decision: **proceed, but file immediately once verified** — speed is the only mitigation — and never sink extra passes into polishing variants of an unfiled candidate on such a program.

- **K7 — No usable disclosure corpus exists.** Tell: the program publishes no disclosed-report archive (Telegram publishes none; dup screening is third-party CVE lists + fix-commit history + write-ups), so known issues can be invisible. Decision: **GO-WITH-CONDITIONS** — per-candidate screening against every partial corpus that exists is mandatory, filing is fast (first-report-only, no partial credit), and expected value is discounted for the blind-dup window (huntr's ~90-day embargoed reports are the same shape).

- **K8 — Headline range is not the in-lane band.** Tell: the advertised ceiling belongs to a different discipline or asset class than the hunt. Case — Telegram: the $100,000 end is MTProto protocol/crypto money; the documented 2026 app-level data point is $500, in-lane band $100–$10,000. Case — huntr: amounts are per-repo and some pools are small or exhausted. Decision: **proceed only on the documented in-lane band**; budget effort to it, and verify the specific target's live amount/pool (see the live-product section) before lab time.

- **K9 — Platform-level assumptions about gates and fees.** Tell: the prepass records "platform X requires payment/KYC" (or the reverse) from reputation or another program's page. Case — Immunefi (above): the fee lives in a per-program field and differs between programs on the same platform. Decision: **re-read the gate on the target program's own page**; the field, not the platform's reputation, decides.

- Reputation is a per program gate like the fee gate. NAVI needs reputation above 100 while the current reputation is 80 and SynFutures sits exactly at 80, so record the minimum and the current value before probing and stop when the minimum is above the current value.

- **K10 — The KYC document gate excludes the researcher nationality or ID.** Tell: the help text promises a document type while the live KYC flow for the researcher country offers a different document type or offers no country at all. Case — Tapbit (15 Nov 2026): no Indonesia in the KYC country list. Case — WhiteBIT (15 Nov 2026): help said ID card, passport or residence permit while the live flow for Indonesia offered passport only and the user has no passport. Decision: **NO-GO before hunting for exchange programs under the house rule of 15 Nov 2026** and bring the gate to the user with the verbatim live flow evidence.

## Record the prepass and stop when it fails

- Write the eligibility quote and the duplicate sweep into the pass note before you probe any ground.

- Start probing only when eligibility is verified and the sweep shows no matching duplicate.

- Stop the pass and record the reason when eligibility fails or a duplicate matches, and do not spend probing time on a blocked program.

- Bring an ambiguous gate to the user with the verbatim quote and the source, and wait for a decision before you continue.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Pick a different program when the first program is blocked by a paid gate or a duplicate, and run the same prepass on the new program before you probe it.

- Ask the user to confirm a gate that only appears inside a logged in account area, and record the answer with the date before you continue.
