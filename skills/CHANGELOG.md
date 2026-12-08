# Custom Skills — Changelog

## 2026-11-13 (later) — New skill: `injection-bug-hunter`

Ordered by the researcher ("upgrade your injection skills") while the GTM
pass was being set up. Classic injection classes only — SQLi, OS command
injection, SSTI, XSS (injection side), XXE, NoSQL/LDAP/XPath/EL injection,
header/log/email injection — written at methodology altitude: hiding spots,
detection signals, safe confirmation (boolean/timing differential, OOB to
our own canary, minimal deterministic proof), severity framing to proven
reach, never-pays traps (self-XSS, by-design container publishing), and the
house evidence/dup-check bar. Explicit boundary kept: prompt-injection
attack packages against AI products stay a closed lane (11 Nov 2026);
understanding prompt injection as a data-vs-instruction discipline is
unaffected. Note filed in the skill: the Nov 2026 Google $10,000 "AI VRP"
winner was **command injection** — a classic class in a classic lane.

## 2026-11-13 — Field-lessons upgrade + Google VRP playbook

Ordered by the researcher ("upgrade the skills, put the full bug-hunter
arsenal to work") after the 11–13 Nov pass chain (Safe Pass 2, 1inch,
Patchstack, Google classic + Cloud VRP). File work only; no live testing.

### Appended: "Field lessons (Nov 2026)" — one section each

Added to `web2-api-bug-hunter`, `client-side-browser-bug-hunter`,
`cloud-vrp-bug-hunter`, and `identity-sso-bug-hunter`. Existing bodies
untouched; each section is an operational checklist, tailored per skill:

- **(a) Corpus first, probes second.** Build the fixed-bug/disclosure
  corpus before probing; a candidate matching a known/documented issue is
  dead on arrival. Root precedent: Safe C1 rejected 13 Nov 2026 as a
  Candide-*documented limitation* (a real bug, unpaid). Per-skill twins:
  Looker cached-snapshot = documented cache behavior (client-side);
  Cloud `SOLO_*` error-shape quirk with no write landing (cloud); PKCE
  `plain` killed by the spec corpus (identity).
- **(b) Prepass quotes the AI-report policy verbatim.** Blanket ban
  (1inch, all six programs: "AI-generated reports will not be considered";
  BNB Chain §4.3) vs accuracy-only (Patchstack §6.7 sanctions only
  *incorrect* AI-generated assumptions).
- **(c) Lab/harness-verify end-to-end with raw evidence before drafting.**
  Below a program's impact bar = an observation in the notes, never a
  dressed-up report. Accuracy is money: Patchstack cuts the monthly
  bounty 1:1 by rejection rate (≥50% → one-month cooldown).
- **(d) Timestamp candidates at discovery** (Asia/Jakarta). Strict clocks
  exist — 1inch requires reporting within 24 hours of discovery.
- **(e) Check the latest audits/tags.** Outside maps missed fresh 2026
  audits three passes running (Safe: Certora, Nethermind, Ackee-final).
  Per-skill form: deployed framework/sanitizer behavior (client-side),
  cloud enforcement re-baseline per pass (cloud), silent IdP federation
  patches (identity).
- Identity skill additionally gains: **verify platform gates before
  building the lab** (Entra tenant wall AADSTS16000/50020 proven;
  Okta/Auth0 credential assignment pending days; IDV gates decide
  platforms).

### New skill: `google-vrp-hunter`

The unified Google playbook, structured like its siblings:

- Classic VRP + Cloud VRP scope and ROE in one place (own accounts/
  canaries only; functional PoC required; embargo pre-fix; Cloud hard
  lines: never test customer resources, Borg = hard stop, escapes proven
  locally only, the does-not-pay precedent list).
- Filed issues table: 584729096 (Looker revocation, P2), 584729346
  (Looker scheduled delivery), 584745259 (AppSheet co-author chain), plus
  the still-unread TC-08 verdict flagged as open.
- **DO-NOT-TOUCH registry** with exact IDs for every filed-evidence
  object: Looker LS-CANARY-A / DS-OWN / R-FULL + its 05:00 schedule /
  R-AGG / DS-VIEW / R-VC / B-side and P3 objects; AppSheet AS-CANARY-A /
  AS-CANARY-APP / B's copies; Cloud lab project msobb-cloudvrp-lab-a
  (baseline policy etag) and the msobb-canary SAs.
- Test identities (A/B/C) and the canary method, incl. the fresh-fetch
  vs cached-snapshot discriminator.
- **Tested-clean registry** (Looker TC-01..21, AppSheet sharing plane,
  Cloud IAM family, Cloud client-side family, S2f closed) — no pass
  re-treads them without a stated new angle.
- Panel-comms discipline (Buganizer; 3-business-day house answer clock;
  AI-triage comments are routing signals, not verdicts).
- Routing table: surface type → which arsenal skill leads.
- Standing flags: Google AI VRP closed by refusal (not parked); OSS VRP
  product reports paused by Google since 1 Oct 2026.

### Not changed

- `agentic-bug-hunter-web3`, `evm-fuzzing-economic-attacks`,
  `non-evm-l1-audit`, `mobile-app-bug-hunter`, `bsc-contract-audit`,
  `bounty-program-prepass`: read for this pass, no edits. Stale/framing
  issues found in them were reported to the parent agent, not silently
  rewritten.
