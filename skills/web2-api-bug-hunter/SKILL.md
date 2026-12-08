---
name: web2-api-bug-hunter
description: Use when hunting web2 bug bounties (Meta/Facebook, GitHub, Telegram, HackerOne/Bugcrowd-style programs) or testing a web app / REST / GraphQL / JSON-RPC API for bounty: IDOR/BOLA, broken access control, auth and session flaws, OAuth/JWT issues, SSRF, race conditions, GraphQL abuse, mass assignment, business-logic flaws. Also use for API/node security testing under strict program rules (testnet-only, no load testing), e.g. L1 programs like Hyperliquid. Trigger on "web bug bounty", "IDOR", "API testing", "GraphQL", "SSRF", "race condition", "test this API", "Meta bounty", "HackerOne".
---

# Web2 / API Bug Bounty Hunting

Methodology cherry-picked and rewritten in our own words from the sources
statically audited on 2026-11-12 (see `~/workspace/custom-skills/ADOPTIONS.md`):
OWASP Web Security Testing Guide (CC BY-SA 4.0), OWASP API Security Project —
API Security Top 10 2023 (CC BY-SA 4.0), shieldfy/API-Security-Checklist (MIT),
KathanP19/HowToHunt practitioner guides (GPL-3.0), and the PortSwigger Web
Security Academy (web reference). **Text only — no code, payload files, or
tooling from any source repo was installed or run.**

This skill complements `agentic-bug-hunter-web3`: that skill owns the shared
discipline (recon, duplicate/burned-map thinking, evidence standards, honest
negatives, user-submits-the-report). This skill adds the web/API bug-class
playbooks and the two-account testing method.

## Rules of engagement (non-negotiable)

1. **Own accounts only.** Test with accounts we control — the house standard is
   two accounts (A = owner/victim, B = other user/attacker) plus one anonymous
   session. Never access, enumerate, or modify another real user's data; if a
   probe would touch a stranger's object, stop and re-scope to A/B objects.
2. **Program rules outrank curiosity.** Read the program's scope, out-of-scope
   list, and testing limits first. No automated scanning, fuzz storms, or load
   testing where the program forbids it; respect rate limits even when not
   stated. One careful request beats fifty loud ones.
3. **State-changing tests only on our own objects.** Create, mutate, and delete
   A/B-owned resources freely; read-only methods against shared surfaces.
4. **Proof = cross-account effect.** A finding is real when B (or anonymous)
   reads/writes something of A's that the product's own permission model says
   B should not reach, demonstrated with the exact requests and responses —
   not when a response merely "looks odd".
5. **Stop on real-user data.** If a response unexpectedly returns data that is
   not A's or B's, stop, do not page further, record only what proves the
   issue, and report promptly.

## Workflow

### 1. Recon and surface map

- [ ] Program: scope domains/apps/APIs, out-of-scope, severity/reward model,
      disclosure rules, test-account provisions (some programs issue whitehat
      test accounts — use them when offered)
- [ ] Surface inventory: web app, mobile API, GraphQL endpoint, websockets,
      file upload, webhooks, OAuth/SSO, admin/support planes, legacy API
      versions (`/v1` vs `/v2`), undocumented endpoints visible in JS bundles,
      OpenAPI/Swagger specs, mobile-app traffic
- [ ] Role matrix: anonymous / free user / paid user / moderator / admin /
      business-or-page roles (Meta-class targets: Page, Business Manager,
      ad-account roles are separate ACL planes — test each plane separately)
- [ ] Duplicate map: the program's disclosed reports, the vendor's known-issues
      notes, and public write-ups for the same surface. Access-control planes
      are picked over in big programs — prefer the newest feature, the newest
      API version, and the least-documented role transition

### 2. Two-account harness

For every feature, run the same action four ways and compare:

| Actor | Expected |
|---|---|
| A (owner) on A's object | success |
| B (other user) on A's object | denied |
| B on B's object | success |
| Anonymous on A's object | denied |

Any cell that deviates from the product's stated permission model is a lead.
Replay A's exact request with B's credentials (and vice versa) — do not rely
on the UI hiding a button; the API is the ground truth.

### 3. Bug-class playbooks

**BOLA / IDOR (API1).** Swap object identifiers (numeric IDs, UUIDs, slugs,
usernames) in path, query, body, and headers across A/B. Probe nested objects
(`/users/{A}/orders/{id}` with B's token), indirect references (file IDs,
invoice numbers, share tokens), and ID predictability after create flows.
Check read *and* write verbs separately — read-only leaks and write IDORs are
different severities.

**Broken function-level authorization (API5/BFLA).** Call privileged
functions with a low-privilege token: admin endpoints, role-change, ban/unban,
payout, export, internal/debug routes. Try verb tampering (GET↔POST↔PUT),
method override headers, and the same function on the older API version.

**Mass assignment / property-level flaws (API3/API6).** Add fields the UI
never sends to create/update bodies: `role`, `is_admin`, `verified`,
`balance`, `owner_id`, `price`, `status`. Watch for excessive data exposure in
responses — fields returned that the UI never displays (emails, tokens,
internal flags) are findings when they cross accounts.

**Auth and session.** Password-reset: token predictability/reuse, host-header
poisoning of reset links, reset not invalidating sessions. MFA: response
tampering, backup-code flows, remember-me cookies, race on code attempts
(within program limits). Session: no rotation after login/password change,
logout not invalidating, token in URL, long-lived tokens surviving revocation.
JWT: `alg=none`, algorithm confusion (RS256→HS256 with the public key), `kid`
traversal/injection, weak-secret signing keys, missing `exp`/`aud` checks.
OAuth: `redirect_uri` validation gaps, missing/weak `state`, code reuse,
account linking that lets B attach A's identity.

**SSRF.** Any feature that fetches a URL (link preview, avatar import,
webhook test, PDF/image proxy): point it at our own callback server first,
then test internal ranges, cloud metadata addresses, redirect chains
(open-redirect → internal), DNS rebinding, and URL-parser differentials
(credentials in URL, `@`, fragments, alternate IP encodings). Blind SSRF is
proven by our callback hit, never by guessing internal responses.

**Race conditions.** One-time state transitions are the hunting ground:
coupon/promo redemption, bounty or reward claims, balance transfers,
withdrawals, votes/likes with rewards, inventory purchase of the last item,
email/username change confirmation. Send the same request in parallel
(single connection burst where tooling allows) and measure the *effective*
result — N successes where the rules allow 1. Respect program limits: a
handful of parallel requests on our own accounts is a test; a flood is not.

**GraphQL.** Introspection on/off in production; field-level authorization
(query A's private fields as B — schema-wide auth is commonly enforced at the
resolver level unevenly); batching and aliasing to multiply sensitive queries;
nested-query depth against expensive resolvers (only to the extent program
rules allow — demonstrate with a shallow proof, not exhaustion); mutations
with swapped object IDs (BOLA in GraphQL clothing); error messages leaking
schema/SQL details.

**Business logic.** Price/quantity tampering (negative, zero, fractional,
huge), currency and rounding differentials, workflow skipping (call step 3
without step 2), coupon stacking, refund/return abuse, limit bypass by
splitting across accounts/objects, time-based edges (trial extension, expiry
boundaries). State the invariant the product itself implies, then break it
with A/B accounts and quantify the gain.

**Supporting classes (probe when the surface offers them).** Stored/reflected
XSS in fields other users view (profile, comments, filenames), CSRF on
state-changing GETs or missing token validation, CORS reflecting arbitrary
origins with credentials, file-upload type confusion leading to stored XSS or
overwrite, cache deception/poisoning on authenticated pages, subdomain
takeover on dangling DNS in scope.

### 4. API / node security under strict program rules

For L1/node programs (Hyperliquid class) where the payable surface is the
node/API itself and the rules say **testnet only, no load testing**:

- **Map the RPC surface on testnet:** enumerate JSON-RPC namespaces and
  methods (`web3_*`, `net_*`, `eth_*`, and especially any `debug_*`,
  `admin_*`, `txpool_*`, or vendor-specific namespaces) exposed on public
  endpoints; a method that should be operator-only and answers strangers is
  the lead class.
- **One request at a time.** Every probe is a single, well-formed (then
  deliberately malformed) request: oversized params, wrong types, deep
  nesting, batch requests with mixed valid/invalid entries — watching for
  panics, stack traces, inconsistent state, or the node falling behind.
  Never parallelize against shared infrastructure; the finding is "this
  single input causes X", not "volume causes X" (volume findings are
  usually out of scope and against the rules).
- **Local node first.** Where the node software is public, run it locally and
  break it there; use testnet only to confirm the deployed version behaves
  the same. Local crash > testnet crash > mainnet speculation, in evidence
  value and in rule safety.
- **Websocket/subscription surfaces:** subscription leaks across accounts,
  unbounded subscriptions per connection (prove with two, not two thousand),
  filters returning other users' data.
- **Severity translation:** map the result to the program's own language
  (e.g. "single request panics the API server" = availability impact;
  "method returns data the requester is not entitled to" = logical error).
  If it does not reach the program's stated impact bar, it is not a finding
  for that program, however interesting.

### 5. Evidence and report

- Full request/response pairs for the deviating cell of the harness, with
  account labels (A/B/anon) and timestamps; redact our own tokens in the
  filed copy but keep them in the local notes.
- Impact stated as the effective cross-account effect (what B could read/
  change of A's, at what scale the same request pattern reaches), never as
  the theoretical maximum.
- One root cause per report; reproduction must work from a clean session.
- **Submission is the user's action** — deliver paste-ready text (house rule).

## Kill signals

- Deviation disappears when replayed from a clean session → client-side
  artifact, not a finding
- "Exposure" is the object's owner-visible-by-design data (public profile
  fields, share-link semantics the product documents) → by-design, record
  and move on
- Requires a real victim to perform an unlikely sequence of actions, or
  physical access → downgrade or kill per the program's severity model
- Same root cause already in the disclosed-reports map → duplicate
- Proof needs volume/rate abuse the program forbids → out of rules, kill

## References

- OWASP WSTG — https://github.com/OWASP/wstg (test-case IDs `WSTG-*` are a
  good naming scheme for probe notes)
- OWASP API Security Top 10 2023 — https://github.com/OWASP/API-Security
- shieldfy checklist — https://github.com/shieldfy/API-Security-Checklist
- HowToHunt — https://github.com/KathanP19/HowToHunt
- PortSwigger Web Security Academy — https://portswigger.net/web-security
  (race conditions and access-control labs are the canonical deep dives)
- Payload corpus (consult, never bulk-fire): swisskyrepo/PayloadsAllTheThings

## Field lessons (Nov 2026)

Hard rules earned on live passes (Safe, 1inch, Fireblocks, Bugcrowd programs);
they outrank the playbooks above wherever they overlap.

- [ ] **Corpus first, probes second.** Before the first probe against any
      surface, build the fixed-bug corpus for it: published audits, disclosed
      reports, known-issues repos, vendor/changelog fix notes, and
      **third-party partner docs** — not just the vendor's own. A candidate
      whose root cause matches anything in the corpus is **dead on arrival**:
      kill it, record the match, do not polish it. Precedent (Safe C1,
      13 Nov 2026): a real, PoC-proven bug was rejected unpaid because the
      behavior was a *documented limitation* in a partner's (Candide's) docs.
      The bug being real does not matter; the documentation existing does.
- [ ] **Quote the AI-report policy verbatim in the prepass.** Regimes differ
      and the wording decides how reports may be produced: blanket ban —
      1inch, all six programs: *"AI-generated reports will not be
      considered"*; BNB Chain §4.3 likewise — vs accuracy-only — Patchstack
      §6.7 sanctions only reports containing *incorrect* AI-generated
      assumptions ("hallucinations"). Record the exact clause in the pass
      note; never assume one program's regime from another's.
- [ ] **Nothing is a finding until it is verified end-to-end in our own
      harness with raw evidence** (full request/response pairs, both
      accounts). Below the program's impact bar = an *observation*: record
      it in the notes, never dress it up in a report. An unverified or
      inflated claim costs real money in accuracy-economics programs
      (Patchstack cuts the monthly bounty 1:1 by rejection rate; ≥50%
      rejected triggers a one-month cooldown) and credibility everywhere.
- [ ] **Timestamp every candidate at discovery** (Asia/Jakarta in the pass
      note, immediately). Strict discovery→report clocks exist — 1inch
      requires reporting **within 24 hours of discovery**. A candidate you
      sat on can be ineligible before it is wrong.
- [ ] **Check the LATEST audits and release tags before trusting any map.**
      Outside target maps repeatedly missed fresh 2026 audits (Safe Pass 2:
      three consecutive misses — Certora, Nethermind, Ackee-final were
      invisible from outside). If the surface carries a fresh audit or a
      newer tag than your notes assume, rebuild the corpus before probing.

## Deep playbook: Race conditions (added 2026-11-14)

Distilled from zxq092/RedBee `hunt-race-condition` (built from 12
disclosed reports; Kettle DEF CON 31 single-packet + RyotaK/Flatt
Security 2024 "first sequence sync" expansion). The class mention above
is the summary; this is the working playbook.

**Two firing primitives — sequential sends never win a race:**
- **Identical-copies race** (limit-overrun): fire N identical requests
  in one synchronized window (coupon/gift-card double-spend, quota
  overrun). Success = ≥2 return 2xx.
- **Different-requests race** (partial construction): fire a LIST of
  different requests in one window, repeated over rounds — for
  register-then-confirm / TOCTOU windows where the object is usable
  mid-creation (canonical: register an arbitrary email, then confirm
  with a BLANK token during the window where the row exists but its
  verification token is not yet set).
Tooling: Burp Repeater "Send group in parallel", Turbo Intruder
(`engine=Engine.BURP2`, gate sync, last-byte release), or asyncio with
pre-built connections. Verify HTTP/2 support first — the single-packet
attack needs it.

**Where to look:** URL shapes /redeem /apply-coupon /claim /vote
/upvote /purchase /checkout /transfer /withdraw /invite /referral
/upgrade /activate /trial /follow. Stack signals: Rails without
`with_lock`, Node async read-then-write chains, PHP without
`SELECT … FOR UPDATE`, Redis counters without Lua/INCR atomicity,
microservice check-in-A-act-in-B splits, JS that merely disables the
button client-side. Root causes are one idea in 8 costumes:
check-then-act without an atomic operation.

**Method:** enumerate one-time/limited actions → map the state machine
(read → validate → write; the gap is the window) → capture a clean
single-use baseline → fire 10–50 in one window → verify EFFECT in
state (credit applied twice? count +2?), not just status codes →
re-run at 5/3/2 parallelism to characterise the window → record
success rate over 5 independent attempts.

**Defenses and their bypass shape:** pre-action rate-limit checks (all
racers pass before any is counted) · idempotency tokens (omit the
token, or race the uniqueness check itself) · DB unique constraints
(catch duplicates AFTER two successes are honoured — check partial
fulfilment) · app-layer mutexes (not shared across load-balanced app
servers) · queue serialisation (multiple workers re-parallelise it).

**Gate 0 before reporting — all three:** (1) demonstrate the one-time
action succeeding more than once, with state evidence; (2) name the
victim's concrete loss (excess credits issued, manipulated ranking with
real value, access beyond entitlement) — a counter incrementing twice
pays only if the counter is worth something; (3) reproducible from a
fresh account in ~10 minutes at ≥3/5 attempts, else the exploitability
claim is weak. Respect program load rules — many briefs cap request
rates; a 20-request burst inside the brief's limits is the ceiling,
never a stress test.

## Deep playbook: GraphQL (added 2026-11-14)

Beyond the class summary above (scope per cybermukesh `graphql-audit`,
index-verified 2026-11-14):
- **Fingerprint & schema:** graphw00f for the engine; introspection if
  open; if introspection is disabled, **field suggestions** leak the
  schema anyway (clairvoyance-style: "Did you mean…?" responses) —
  a disabled-introspection claim with live suggestions is not a
  boundary.
- **BOLA via structure:** node/global-ID swapping, **aliasing** (same
  field, two aliases, two object IDs — one query compares your object
  and the victim's), batching (array of operations in one request
  multiplies a per-request rate limit or a one-time check).
- **Depth/complexity:** nested-relationship depth bombs and alias
  bombs are DoS-shaped — most briefs exclude DoS; test only to the
  proof the brief allows, usually "complexity controls absent" shown
  with a modest query, never an actual outage.
- **Injection through arguments:** GraphQL is a transport, not a
  sanitizer — resolver backends still take SQL/NoSQL/EL injection
  (route to `injection-bug-hunter`).
- **Auth gaps:** mutations reachable without the UI's auth context,
  persisted queries whitelisting bypasses, GET-based mutations
  (CSRF-shaped), subscription (WebSocket) auth checked once at
  connect then never per-operation.

## Deep playbook: File upload (added 2026-11-14)

Taxonomy shape per bobriva/claude-bug-bounty file-upload tree
(structure-verified 2026-11-14), fused with house practice. Test in
this order — cheapest decisive checks first:
1. **Extension controls:** double extensions (`file.php.jpg`,
   `file.jpg.php` on misconfigured stacks), case tricks, trailing
   dot/space/null-byte legacies, alternate executable extensions for
   the stack (.phtml, .php5, .jsp, .aspx, .svg as script-adjacent).
2. **Content-Type / MIME:** declared-type spoofing vs server sniffing;
   magic-byte checks that read only the header (polyglot files: valid
   image header + payload body).
3. **Content classes that pay without code exec:** SVG with script
   (stored XSS on the serving domain), HTML upload served inline,
   XML → XXE on parse (route to injection skill), archive extraction
   (zip-slip path traversal on unzip), CSV formula injection for
   spreadsheet consumers.
4. **Storage & serving:** upload lands on a domain/bucket with weaker
   controls than the app; predictable URLs + no auth on "private"
   files (IDOR cousin); CDN caching of a "temporary" file.
5. **Chains:** upload → Phar deserialization (see
   `deserialization-bug-hunter` §PHP), upload → race (swap the file
   between validation and use — see the race playbook above),
   upload → stored XSS → admin context.
A file that uploads but is never served, parsed, or reachable is an
observation, not a finding — show the serving/parsing step or don't
file.

## Deep playbook: CORS (added 2026-11-18)

Payoff gate, checked FIRST: High exists only when an attacker-controlled
origin can perform a **credentialed** cross-origin read of sensitive
authenticated data, proven in a real browser. Two hard browser rules
kill most "findings": `Access-Control-Allow-Origin: *` cannot combine
with credentials (the browser refuses the read — wildcard alone is
Informational unless the data is sensitive unauthenticated), and
`Access-Control-Allow-Credentials: true` alone proves nothing without
reflection of YOUR origin plus a readable body. curl ignores CORS —
header-diffing is a lead, never the proof.

Detection order:
1. Probe with GET (some servers emit CORS only on GET): `Origin:
   https://evil.com` + session cookie; watch for reflected ACAO + ACAC.
2. Null origin: `Origin: null` reflected as `ACAO: null` + ACAC:true =
   exploitable from any sandboxed iframe / `data:` document.
3. Trusted-origin regex bypass — identify WHICH flaw before choosing the
   payload (wrong class = false negative): missing dot separator
   (`.*target.com$`) → register `eviltarget.com`; missing end-anchor →
   `x.target.com.evil.com`; prefix-only → `target.com.evil.com`;
   unescaped dot (`.` = any char) → `evilZtargetZcom` shapes; parser
   quirks `%60` / backtick. A correctly anchored, escaped regex has no
   bypass — pivot to subdomain takeover (see bounty-recon).
   `evil.target.com` reflecting is NOT a bug unless you control a
   `*.target.com` host.
4. Trusted insecure origin: an `http://` origin reflected with ACAC:true
   is itself the flaw (MITM on that host reads the authed body) if the
   origin is not HSTS-preloaded.
5. Pre-flight: `OPTIONS` with `Access-Control-Request-Method: PUT` and
   custom `Access-Control-Request-Headers` — reflected ACAO + ACAC +
   reflected Allow-Methods/Headers = cross-origin authed state change.
   Always also test the real GET/POST; pre-flight ≠ real request.
6. Browser PoC (mandatory): `fetch(url, {credentials:"include"})` from
   the evil origin; `BLOCKED`/TypeError = not a finding. Null-origin PoC
   via `<iframe sandbox="allow-scripts" srcdoc=...>` posting the body to
   the parent. Blind contexts: exfil to an OOB host with a unique marker.
7. postMessage audit (adjacent class): grep JS for `addEventListener(
   "message"` without `.origin`; weak checks — `indexOf("target.com")`,
   `endsWith("target.com")`, `startsWith("https://target")` — all pass
   attacker lookalikes.

Chains: reflected read of `/api/csrf` → forge state changes; read of
`/api/tokens`/`/api/me` → token/PII theft toward ATO; XSS or takeover on
a trusted subdomain → run the PoC from there. Severity: reflect+creds+
sensitive body browser-proven High; null-origin Medium–High; reflection
without creds Low–Info.

## Deep playbook: Open redirect (added 2026-11-18)

Standalone value is Low at most programs — the class earns its keep
chained: into OAuth `redirect_uri` (code theft → ATO, High/Critical),
into a server-side fetch (SSRF), or as the trusted-domain leg of a
phishing flow. Hunt it as a chain component, not a trophy.

Surface: params `redirect next url return returnTo continue dest
destination go forward location target redir redirect_uri callback
checkout_url success_url cancel_url`; paths `/logout?returnTo=`,
`/login?next=`, `/sso?callback=`. Discovery: `gf redirect` over the URL
corpus + grep for the wider name set (`to|jump|out|link`).

Bypass payload set (exact): `https://evil.com` · `//evil.com` ·
`/\evil.com` · `https://target.com@evil.com` · `//evil.com/%2F..` ·
`%2Fevil.com` · `evil.com%00target.com` · whitespace `evil.com%09` /
`%20` · `javascript:window.location=...` · `data:text/html,...` ·
`https://target.com.evil.com` · `https://evil.com#.target.com`.

Detection: swap the value, `curl -I --max-redirs 0`, record status +
`Location:`. Then the DOM sink check (server greps miss it): JS patterns
`location =`, `location.(href|assign|replace)(`, `window.open(` fed by
`location.(hash|search)`, `URLSearchParams`, `referrer` — confirm in a
browser via `#https://evil.com` or the query param.
OAuth chain test: `redirect_uri=https://target/redirect%3Furl%3Dhttps
%3A%2F%2Fevil.com` on the authorize endpoint — a code delivered to the
attacker is ATO. Server-side escalation: if the app FETCHES the target,
aim the chain at cloud metadata.
Confirmation: the `Location` header points at an attacker-controlled
domain AND a browser follows it there.

## Deep playbook: Response over-exposure — population and field scope (added 2026-11-18)

Field case: a course-discussion endpoint (`POST /api/v1/discussions/
loadStreams.do`) returned a `usersInfo` array carrying full email
addresses and internal numeric IDs for **every user enrolled in the
course** — not just discussion participants — including trainers and
administrators. Registration needed no email verification and free
courses were open to anyone, so any outsider could reach the data;
across free courses the exposure totalled 14,000+ unique addresses.
Reported May 2026, fixed within a week, rewarded July 2026.

Two distinct scope errors to test on every aggregate/list response:

1. **Population scope** — does the returned set match the feature's
   actual need? A discussion view needs the people who posted; the API
   returned the whole enrollment roster. Test: enroll account B in the
   container (course/group/project), have B perform ZERO interactions,
   then call the feature endpoint as account A — if B's record appears,
   the population is over-broad. Repeat for privileged roles: are
   trainer/admin/staff records in the same response?
2. **Field scope** — does each record carry fields the UI never renders
   (email, phone, internal IDs, roles)? Diff the raw JSON against what
   the page actually displays; unrendered PII fields are the exposure,
   and exposed internal IDs feed enumeration tests on other endpoints.

**Scale is the severity argument — prove it by counting, not
collecting.** Work out the cheapest outsider path to the endpoint
(unverified registration? free tier? open enrollment?) and state it
explicitly; then quantify with per-response counts (array length, role
coverage present) across a few instances of the container. House data
discipline binds here: counts plus one redacted sample prove scale —
never aggregate or retain the victim list itself.
Kill rule: if the "extra" population or fields are ones the caller is
legitimately meant to see (a class roster shown to classmates by
design), it is documented behaviour, not over-exposure — check what the
UI and docs promise before developing it.

*Source: xAbraham write-up, "One API Request Exposed 14,000+ Email
Addresses" (Medium); full text supplied by Rangga by paste on
2026-11-18 after Medium's Cloudflare check blocked agent-side reads.
Unverified against a live target at adoption.*
