---
name: google-vrp-hunter
description: Use when hunting or resuming work in Google's Vulnerability Reward Programs — classic VRP (web products: Looker Studio, AppSheet, Workspace-class surfaces) and Google Cloud VRP — or when touching the filed issues 584729096 / 584729346 / 584745259, the Looker/AppSheet canary objects, or the Cloud VRP lab project. Owns the unified Google ROE, the two-test-account canary method, the DO-NOT-TOUCH evidence-object registry, the tested-clean registry (never re-tread), panel-comms discipline (Buganizer), and the routing table to the specialist arsenal skills. Trigger on "Google VRP", "Bughunters", "Buganizer", "Looker Studio", "AppSheet", "Cloud VRP", "TC-08", "Root-in-Cloud".
---

# Google VRP Hunting (Classic VRP + Cloud VRP, unified playbook)

This skill is the Google front door for the arsenal. It does not replace the
specialist skills — it owns everything that is *Google-specific*: the two
programs' scope and rules of engagement, the house test identities and
canary method, the evidence objects backing our three filed issues, the
surfaces already proven clean (so no pass ever re-treads them), and how we
talk to the panel. Bug-class technique lives in the routed skill (see the
routing table); program eligibility discipline lives in
`bounty-program-prepass`; the field-lessons checklist (corpus first,
verbatim AI-policy quote, lab-verify before drafting, discovery timestamps,
latest-audit check) lives in the four web-facing skills and applies here in
full.

Standing researcher facts: Bughunters profile **[legal name redacted]**,
bounty mailbox **bebekanjing094@gmail.com** (all Google issue mail lands
there; check it manually while active — the daily-summary cron is paused).
Google AI VRP: closed by refusal 11 Nov 2026; **REOPENED by the owner's
explicit order 6 Dec 2026 ("buka lagi aja, gas cari critical google, yang
penting in scope")** — prompt-injection work against Google AI products is
authorised again, in-scope surfaces only, own accounts and canary data only.
Google OSS VRP: product reports paused by Google since 1 Oct 2026.

## Rules of engagement (non-negotiable)

### Both programs
1. **Own accounts and canary data only.** Every test runs between identities
   we hold, against objects we created, filled with synthetic canary rows.
   Never access, enumerate, or modify a real user's data; if a probe would
   touch a stranger's object, stop and re-scope.
2. **Functional PoC required.** No-PoC reports are non-qualifying in both
   programs. A candidate is real only when the cross-account effect is
   demonstrated end-to-end with the exact steps/requests, then timestamped
   (Asia/Jakarta) in the pass note at discovery.
3. **No disclosure before a fix.** A filed or candidate finding is
   embargoed: no sharing, no hints, no "thin" spills — even to seed another
   project. Sharing the *method* is fine; sharing a *finding* pre-verdict
   kills validity. Post-fix publication only per the program's terms and
   only after coordination.
4. **Submission is the researcher's action** on Bughunters/Issue Tracker —
   deliver paste-ready drafts; the researcher files from his own profile.

### Classic VRP (web products)
5. Scope is per-product on bughunters.google.com; Workspace/Google Cloud
   products route to their own programs (Cloud products → Cloud VRP).
   Severity/priority is the panel's call: our three issues were initially
   triaged by Google's Gemini-backed AI agent (P/S ratings are triage, not
   verdicts; the panel's formal severity determination runs 7–14 days from
   submission and AI triage does not set the reward).

### Cloud VRP (hard lines — from the official rules, read 12 Nov 2026)
6. **NEVER test customer projects/resources** — no probing, scanning, or
   access of other customers' instances, DBs, buckets, or apps. Customer
   domains include `*.appspot.com` and `*.bc.googleusercontent.com`;
   customer IP ranges are off-limits. A report is **ineligible** if
   finding/verifying touched customer resources.
7. **Borg = HARD STOP.** Any code execution or access inside Google
   production: stop immediately, no lateral movement, no credential
   harvesting. Such findings are evaluated at the maximum potential impact
   of the initial compromise — the stop *is* the report.
8. **Sandbox/isolation escapes are proven locally only** (own sole-tenant
   nodes, own GKE node root, local gVisor). Never live-test escapes on
   shared multi-tenant services (e.g. Cloud Run); submit analysis + local
   repro instead.
9. **What does not pay** (rules precedents): activity inside your own
   provisioned resources (root in your own instance is not a bug unless it
   affects others/Google infra); customer misconfiguration /
   shared-responsibility issues; flaws entirely in customer-deployed app
   code; UI-vs-API discrepancy alone (API is source of truth) unless it
   demonstrates a security-boundary bypass; project-ID leaks; version
   banners; bare user enumeration; third-party code at S1 or lower.
10. Recent acquisitions carry a 6-month blackout (Wiz exempt). The
    researcher is responsible for agent/tool traffic: strict target
    boundaries and rate limits on everything automated.

## Filed issues (pending — evidence objects below back them)

| Issue | Product | Finding | State at 13 Nov 2026 |
|---|---|---|---|
| 584729096 | Looker Studio | Data-source ACL revocation does not propagate to reports: attached reports keep serving fresh data under the owner's stored credentials | AI triage P4 → **P2**; severity determination pending |
| 584729346 | Looker Studio | A report Editor can view/edit/delete the owner's scheduled email delivery silently | P4/S4; severity determination pending |
| 584745259 | AppSheet | An "Edit app" co-author (non-owner) can invite arbitrary users who then read the owner's data; the grant is unattributed, and removing the co-author does not revoke the users they added | AI triage P4/S4 (12 Nov); pending. Routed 12 Nov into the **Google Cloud VRP queue (component 1609699)**; generic queue-delay notice (comment #3, mass-posted, blames unverified AI-report flood) + AI-triage note (comment #4: Gemini triage does not affect reward; human review still to come) |
| 585360527 | Tag Manager | Invitation grant is effective before acceptance and is NOT revoked when the invitee declines: full container read (workspace drafts, tag contents, versions, settings, activity log, server-generated export) persists until the admin manually removes the "Invitation rejected" row. Verified 2 containers × 2 cycles with controls; export artifact in google-pass-3/evidence/. Lab fixtures (MSOBB GTM Lab 6404755752, GTM-MLNGNLFL canary, GTM-NHG64W52) are evidence — do not alter | Filed 13 Nov 2026 12:10 WIB as "Permissions Bypass"; **DUPLICATE of canonical 1469 — closed same day ~12:24 WIB, no reward/credit** (bug confirmed real; an earlier private report predates ours). Do not re-file variants of this finding |
| 585392783 | YouTube Studio (Pass 4, YS-04) | Channel-permission invitation acceptance is not bound to the invitee: opening the accept link while signed in as ANY account marks the invitation accepted and activates the INVITEE's membership at the invited role (clicker is refused for their own use); invitee performs no action, has no decline path, and receives no notification. Verified end-to-end twice with instrumented baselines (invites #3, #4) plus a control (invite #1) on lab channel MSOBB YT Lab UClm-A21LEm7Kjm9xlKEeFsA; extraction/sign-in/timer triggers ruled out. Draft: google-pass-4/REPORT-EMAIL.txt | Filed 13 Nov 2026 14:14 WIB as "Permissions Bypass"; private, no attachment. **VERDICT ±14:21 WIB same day: INFEASIBLE — not tracked as a security bug** (clicker gains nothing; activation benefits only the invited account; no path to another user's data — below the VRP confidentiality/integrity bar). Standing lesson: invitation-lifecycle flaws with invitee-only activation are below Google's bar; future seams must give the WRONG party access/data. Do not re-file variants |
| 585367846 | Looker Studio (TC-08) | Report-access revocation does not propagate to the scheduled email delivery: a removed Editor kept receiving the full report as a PDF on the daily 05:00 run (~22.5 h post-revocation, verified in both inboxes 13 Nov). Third leg of the Looker schedule family; relationship to 584729096/584729346 disclosed in the report body. Drafts: google-classic-vrp-pass/REPORT_3_DRAFT.md + REPORT_3_EMAIL.txt | Filed 13 Nov 2026 12:40 WIB as "Permissions Bypass"; intake P4/S4, Status New, private, no attachment. Severity determination pending |

TC-08 (scheduled-delivery-after-revocation, the third leg of the Looker
schedule family) — **VERDICT READ 13 Nov 2026 12:22–12:26 WIB: FINDING.**
The 12 Nov control passed (both A and B received the 05:00 delivery while B
was a legitimate Editor); B was revoked from R-FULL on 12 Nov 06:26; B still
received the 13 Nov 05:00 delivery with the full report as a PDF (~22.5 h
post-revocation). The delivery pipeline does not re-validate recipients
against the report ACL at send time. **FILED 13 Nov 2026 12:40 WIB on
Rangga's word as Issue 585367846** ("Permissions Bypass", intake P4/S4).
R-FULL and its 05:00
schedule stay in the DO-NOT-TOUCH registry (the daily deliveries are the
live evidence). The Looker matrix is now fully closed.

## ⛔ DO-NOT-TOUCH registry — filed-issue evidence objects

**Never modify, re-share, unshare, delete, rename, or "tidy" any object
below.** They are the live evidence behind the pending issues; changing
their state can void a verdict. Read-only observation only, and only when
a panel question requires it. (Full records:
`~/workspace/google-classic-vrp-pass/RUN_SHEET.md`,
`~/workspace/google-classic-vrp-pass/appsheet/RUN_SHEET.md`,
`~/workspace/google-cloud-vrp-pass/LAB.md`.)

### Looker Studio (owner A = lab-account-a@redacted.example)
- Sheet **LS-CANARY-A** `1qMCu1BbxNC8PDw5aUml6H1G02UPHEb3gTCFXcYfZBGA` —
  canary dataset (rows CANARY-PUB-001/002, CANARY-PRIV-001..003), private
  to A, never shared.
- **DS-OWN** `1ddcb5af-1916-4905-9264-5d4a88ceec23` — Owner's-credentials
  data source on LS-CANARY-A. Evidence for 584729096.
- **R-FULL** `01ae0ea4-6e26-4187-aae4-4e6e000c493e` — full-table report on
  DS-OWN, **plus its daily 05:00 (GMT+7) scheduled email delivery** —
  the schedule stays exactly as set; sharing is A-only since the 12 Nov
  revocation. Evidence for 584729346 and the open TC-08 verdict.
- **R-AGG** `12d74069-2a29-451b-b14e-b10574e68798` — aggregate-only report.
- **DS-VIEW** `f7dd5518-2fdb-43fb-a482-9120a09ac44a` — Viewer's-credentials
  data source; **R-VC** `91151916-e325-418f-9773-5aaaa92657fd` — its report.
- B-side objects: **B-ON-DSOWN** `3d093bd2-eb75-45b8-a84a-b3c20bda21f6` and
  B's copy of R-AGG `34ddd89b-61d2-46d1-85f0-976b1afecb00`.
- Sacrificial P3 objects: **R-PUB** `b4451d7d-593a-4522-9663-8d94106bbb60`,
  **R-DL** `e3b97bfb-168e-420b-b1ef-f955751276a0`,
  **R-XFER** `4f1e7018-555f-481e-a3e0-695052442ae4`,
  **R-LOCK** `90dcaec9-c582-4872-9029-41670722c7f5`.

### AppSheet (owner A)
- Sheet **AS-CANARY-A** `1g2NftOuLgj53B6GBh8VXkcS-OXIL2WXCglRdAzdWEEU` —
  never shared; canary rows ASROW-PUBLIC-001/002, ASROW-PRIVATE-001..003.
- App **AS-CANARY-APP** `3ea41f01-2177-468f-9f5f-dfe861da1edc` (prototype,
  not deployed). Evidence for 584745259.
- B's copies: `05d6db06-b8d5-4e31-943f-72be57d0721e` (data snapshot) and
  **AS-CANARY-APP-LIVE-B** `2faf1813-31e0-426c-8c97-f8d2764820fa`.

### Cloud VRP lab (preserve intact)
- Project **msobb-cloudvrp-lab-a** (number `328340656524`), owner A; B
  (lab-account-b@redacted.example) = Viewer. Baseline IAM policy = exactly those
  two bindings (etag `BwZgDzWm1sI=` at the 12 Nov close) — any drift from
  that baseline must be explained before new probes run.
- Canary service accounts `msobb-canary@` and `msobb-canary2@`
  (zero roles, no keys). They carry planted, harmless XSS-marker strings
  in their profile fields from the client-side family — **leave them**.

## Test identities and the canary method

- **A (owner/author)** = lab-account-a@redacted.example — browser profile
  "VRP Test A". **B (collaborator/attacker)** = lab-account-b@redacted.example —
  profile "VRP Test B". **C (outsider, Cloud + AppSheet chains)** =
  lab-account-c@redacted.example, zero relationship to A/B.
- Browser sessions for A/B historically **do not survive overnight** —
  plan sittings so sign-in (researcher, via takeover) and the decisive
  checks land in the same session; verdict evidence that arrives by mail
  (e.g. scheduled deliveries) persists in the inboxes and can be read later.
- **Canary method:** synthetic datasets with unique marker rows — public
  rows (B-attributed markers) and private rows (A-only markers) — never
  shared at the source. A finding = private markers reaching B/C/anonymous
  through a path the product's own permission model forbids. Distinguish
  **fresh fetch from cached snapshot** before claiming anything: force a
  fresh query (sort/filter/refresh) and watch the data timestamp — frozen
  pre-revocation timestamps with every fresh request denied = documented
  cache behavior, **not** a finding (Looker TC-06/TC-07 precedent).
- Run the four-cell harness (A-on-A success / B-on-A denied / B-on-B
  success / anonymous denied) per the routed skill, and keep a symmetry
  control (A-as-Viewer on B's object) before filing anything.

## Tested-clean registry — do not re-tread

A pass may extend these surfaces only with a genuinely new angle, stated
up front; re-running the same matrix is wasted motion.

- **Looker Studio sharing/ACL matrix (TC-01..TC-21) — COMPLETE, Nov 2026.**
  Pass: direct-ID access, viewer edit/reshare attempts, link downgrade
  (cold sessions), embed gating, download/print disablement, editor-lock,
  transfer mechanics, public→restricted downgrade, viewer-credentials
  isolation. Filed: the revocation-propagation leg (584729096) and the
  scheduled-delivery leg (584729346). **Open item: the TC-08 verdict read**
  (see Filed issues) — an unread verdict, not a clean result.
- **AppSheet sharing plane — COMPLETE, Nov 2026.** Pass: no-grant access,
  Use-app baseline, editor-URL denial, copy-with-live-link after
  revocation (platform checks the copier's own credentials — the Looker
  shape does not reproduce). Filed: co-author invite chain (584745259).
- **Cloud VRP IAM family — CLEAN NEGATIVE, 12 Nov 2026.** ±20 probes across
  CRM v1+v3, IAM API, IAM Credentials (getAccessToken/signBlob), IAM v2
  deny policies, workload-identity pools, and the console UI: every
  write/token path denied for the Viewer principal; project policy
  byte-identical throughout. Noted quirk (observation, not a finding):
  owner-role mutations on org-less projects return `SOLO_*` validation
  errors instead of 403s — no write lands. Untested by design:
  billing-gated service surfaces (GCS/GKE/Run APIs) and the C-outsider
  baseline (needs C's Cloud Shell verification).
- **Cloud VRP client-side family — CLEAN NEGATIVE, 12 Nov 2026.** Stored
  payloads in SA displayName/description render fully escaped in the
  console; DOM probes on `?project=`, `/search?q=`, `/apis/library/…`
  encoded or stripped; Cloud Shell dialog link injection neutralized
  (`javascript:` → `unsafe:` prefix; breakout string → relative href).
- **Claimable-resources (S2f) — CLOSED by the researcher's decision**
  (12 Nov 2026): no confirmed claimable resource; the Minibroker lead is
  **not** watched. Do not revive without a fresh instruction.

## Panel-comms discipline

- All case traffic runs through **Buganizer / Issue Tracker** and the
  bounty mailbox. Comments on our own issues (supplements, evidence
  updates) are fine; never edit the filed evidence objects to "improve"
  a supplement — append comments, like the TC-18 corroboration posted to
  584729096.
- If the panel asks a question, it becomes the top of the queue: answer
  **within 3 business days** (house clock) with evidence, not argument.
  If a reply needs the researcher (account action, sign-in), surface it
  the same day it arrives.
- AI-triage comments (Gemini-backed agent) are routing signals only —
  component moves and P/S changes are not verdicts and not reward signals.
  Quote them accurately; never report a triage rating to the researcher
  as an outcome.
- Embargo (ROE 3) covers panel traffic too: nothing about a pending issue
  leaves the case thread.

## Routing table — surface → arsenal lead

| Surface in front of you | Lead skill | Notes |
|---|---|---|
| Classic-VRP web app / REST / GraphQL API (Looker, AppSheet, other products) | `web2-api-bug-hunter` | A/B/anon harness + BOLA/BFLA playbooks; this skill owns objects/comms |
| Browser-side classes (XSS, DOM, XS-Leaks, CORS, cache) in any Google product | `client-side-browser-bug-hunter` | Google grids price cross-site classes on their own rows — read the product grid first |
| GCP product / IAM / service-account / federation behavior | `cloud-vrp-bug-hunter` | Own-tenant proof only; ROE 6–9 above are its hard lines |
| Login, OAuth/OIDC, SAML, account linking/recovery on Google surfaces | `identity-sso-bug-hunter` | Full-chain ATO proof on our own identities only |
| Android/iOS app in Play/App scope | `mobile-app-bug-hunter` | App = recon surface; payable effect usually proven via the web2 harness |
| Smart-contract / protocol code (rare in Google scope) | `agentic-bug-hunter-web3` (+ `evm-fuzzing-economic-attacks` / `non-evm-l1-audit` as fits) | Local PoC only |
| New Google program/surface never touched | `bounty-program-prepass` first | Eligibility + verbatim rules/AI-policy quotes into the pass note before any probe |

## Kill signals

- Private markers reach B only through a path B was legitimately granted
  (documented semantics — e.g. a data source shared to B exposes its rows)
  → by-design; record and move on
- Effect exists only in a warm/cached context while every fresh request is
  denied → documented cache behavior; kill (TC-06/TC-07 precedent)
- Candidate matches the tested-clean registry or a documented behavior →
  dead on arrival; the corpus check happens before any new probe
- Proof would require touching a customer resource, another user's object,
  or a DO-NOT-TOUCH object state change → hard stop, re-scope or abandon

## References

- Classic pass record: `~/workspace/google-classic-vrp-pass/` (RUN_SHEET.md,
  TEST_PLAN.md, FINDINGS_P2.md, appsheet/)
- Cloud pass record: `~/workspace/google-cloud-vrp-pass/` (PROGRAM.md —
  official Cloud VRP rules + reward ladder incl. the Root-in-Cloud
  deterministic proof; LAB.md; PROBES.md; S2F.md)
- Rules (live): https://bughunters.google.com/about/rules/ (classic) and
  the Cloud VRP rules page linked from the Cloud pass PROGRAM.md
- Companion skills: `cloud-vrp-bug-hunter`, `web2-api-bug-hunter`,
  `client-side-browser-bug-hunter`, `identity-sso-bug-hunter`,
  `mobile-app-bug-hunter`, `bounty-program-prepass`

## Pass 5 — Google Groups (13 Nov 2026) — tested outcomes
- GG-INV-01 (invitation bearer redemption): mechanism CONFIRMED (any account opening the accept link activates the INVITEE's membership; contradicts Help 11280936's documented error) — NOT FILED: same impact class the panel ruled INFEASIBLE on Issue 585392783 (clicker gains nothing). Held as evidence only.
- GG-ROLE-01: Manager direct-add as Owner REJECTED server-side ("Hanya pemilik yang dapat mengubah pemilik grup") — clean.
- GG-REV-01: removal propagates instantly on web; email plane clean WITH positive control (member-period canary delivered, post-removal canary not). Ban enforced on self-join (generic error), invite, and direct-add ("1 person is banned from the group") — clean.
- GG-INV-02: revoked invitation refused at redemption with explicit revoked wording — clean. Expiry leg planted (invite sent 13 Nov; recheck ~20 Nov 2026). Post-ban pending leg not constructible (bans apply to members only).
- Records: ~/workspace/google-pass-5/ (RECON.md, PLAN.md, LAB.md, PASS-1.md).
