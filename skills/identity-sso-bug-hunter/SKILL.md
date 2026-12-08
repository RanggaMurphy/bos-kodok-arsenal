---
name: identity-sso-bug-hunter
description: Use when hunting identity/SSO bug bounties: OAuth 2.0 and OpenID Connect flaw classes, SAML assertion attacks, JWT deep issues beyond the basics, password-reset and account-recovery chains, SSO account-linking and pre-account-takeover, email-change flows. For Google/Microsoft/Meta-class VRPs where account takeover is the top grid row. Trigger on "OAuth", "OIDC", "SSO", "SAML", "JWT", "account takeover", "password reset", "account linking", "login flow", "host header", "reset poisoning".
---

# Identity / SSO Bug Bounty Hunting

Methodology cherry-picked and rewritten in our own words from the sources
statically audited on 2026-11-12 (see `~/workspace/custom-skills/ADOPTIONS.md`,
Round 2): the OWASP Cheat Sheet Series' OAuth2, SAML, and JWT entries —
defensive checklists inverted into attack probes (CC BY-SA 4.0) — read
against the IETF OAuth 2.0 Security Best Current Practice (RFC 9700) and
the PortSwigger Web Security Academy's OAuth/JWT tracks, both used as web
references. **Text only — nothing installed or run** (jwt_tool and SAML
tooling were evaluated as tooling and rejected; see the ledger). Round 1's
`web2-api-bug-hunter` covers JWT/session basics; this skill goes deep on
federation and recovery, where the account-takeover chains live.

## Rules of engagement (non-negotiable)

1. **Both ends of every flow are ours.** Identity attacks are demonstrated
   with our IdP-side account and our SP-side account (A = victim identity
   we own, B = attacker identity we own). Never initiate a reset, link, or
   SSO flow against a real person's account, and never let a proof leave a
   real account linked, reset, or locked.
2. **Account takeover = the full chain, proven on A.** A finding is a
   demonstrated path by which B ends up authenticated *as A* (or controlling
   A's recovery channel), executed end-to-end with our accounts. A suspicious
   parameter is a lead, not a finding.
3. **Program grids rule.** Serious VRPs price full ATO at the top and pay
   little or nothing for login-page cosmetics, open redirects alone, or
   "weak password policy". Open redirect counts when it is the load-bearing
   step of a code/token theft chain — hunt it as a component, file it as a
   chain.
4. **Token hygiene.** Tokens captured in testing are our own accounts';
   redact them in filed reports, keep raw values only in local notes, and
   revoke test sessions when a pass ends.

## Workflow

### 1. Recon: map the identity system

- [ ] Program: ATO rows of the grid, whether third-party IdP behavior is in
      scope, test-account provisions, exclusions (e.g. "social engineering",
      "ATO requiring user interaction beyond one click" downgrades)
- [ ] Flow inventory: local password auth, each SSO button (which IdPs,
      OIDC vs SAML vs proprietary), registration, invite flows, password
      reset, email/phone change, account linking/unlinking, MFA enrollment
      and recovery, remember-me, magic links, API tokens minted from sessions
- [ ] Trust map per flow: what proves identity at each step, what is checked
      server-side vs merely hidden client-side, which identifiers are
      asserted by whom (email from IdP vs typed by user)
- [ ] Duplicate map: disclosed ATO write-ups for the same product — identity
      planes are picked over; prefer linking/recovery corners and the
      newest IdP integration

### 2. Harness

Four identities, all ours: A-SP (A's account at the target), B-SP, A-IdP
(A's account at the identity provider), B-IdP — plus anonymous. Most chains
are: *B-IdP's assertion + a flow flaw → session as A-SP*. Record every flow
as a message sequence (who sends what to whom) before mutating anything;
identity bugs hide in the step nobody diagrammed.

### 3. Bug-class playbooks

**OAuth 2.0 / OIDC.** (a) `redirect_uri` validation: prefix/suffix/subdomain
matching, path traversal on the registered URI, open redirect *on the
registered URI* chaining onward, URI parameter injection — goal is code or
token delivered to our origin while the victim flow completes. (b) `state`
missing/weak/not session-bound → login CSRF: B's code completes in A's
browser, binding A's SP session to B's identity (or the reverse). (c) Code
hygiene: code reuse, code not bound to client/PKCE verifier, PKCE absent or
downgradeable (plain method, verifier not checked), implicit/hybrid leftovers
on a code-flow client. (d) Token audience/scope confusion: a token minted for
one client/resource accepted at another (cross-client acceptance inside the
same IdP is a classic intra-vendor chain). (e) OIDC specifics: `nonce` not
verified (id_token replay), issuer (`iss`) confusion across tenants,
`email_verified` trusted from an IdP that doesn't verify, account creation
keyed on an unverified email claim. *Verify:* the code/token actually lands
or the session actually binds — capture the flow at our own redirect endpoint.

**Account linking / pre-account-takeover.** The richest modern class.
(a) *Link-by-email*: SP auto-links an SSO login to an existing local account
by email alone, where the IdP-side email is attacker-changeable or
unverified → B sets B-IdP email to A's, SSO-login, lands in A-SP. (b)
*Pre-registration*: B registers a local account with A's email; A later
arrives via SSO and is merged into B's pre-made account (classic
pre-account-takeover) — or the reverse merge leaves B's credentials valid.
(c) *Linking while logged in*: linking an IdP to A-SP without re-auth, or
link initiation CSRF. (d) *Unlink asymmetry*: unlinking the password leaves
B's SSO path alive. *Verify:* B authenticated as A-SP through the link,
with A-SP's pre-existing data visible; then unlink/reset everything back.

**Field case: linking-callback CSRF with a decorative `state`
(added 2026-11-18).** Google Jules, Google VRP, $10,000 (researcher
Avinash S). The GitHub-linking callback (`GET /auth/github?code=...&
state=...`) carried a `state` value that looked meaningful
(`currentJulesAuthUser=0`) but was **static across users and ignored by
the backend**. Attack: attacker runs Connect GitHub on his own account,
intercepts *his own* OAuth code, builds the callback URL with that code,
and gets the victim to open it while signed in to the product — the
attacker's GitHub silently binds to the victim's product account (the
victim saw only a "Sign in to GitHub" page and closed the tab). Because
the integration syncs code, everything the victim later pushed through
the product landed in the attacker's repository. Lessons banked:
(1) a present `state` proves nothing — the test is cross-session replay
of a self-captured code into a second account's session; constant,
predictable, or server-ignored `state` is functionally absent `state`.
(2) Price the linking CSRF by the integration's data flow, not by the
CSRF label: link targets that carry sync/backup/publishing/payment
flows inherit those flows' impact. (3) The near-zero victim-visible
effect is part of the impact story — say so explicitly in the report.
Provenance: write-up at medium.com/@avinash_; full text supplied by
Rangga by paste on 2026-11-18 after Medium's Cloudflare check blocked
every agent-side read route. **Unverified against a live target at
adoption** (the Jules flow is presumably fixed); the replay test itself
is the generic playbook item (c) above, now with a priced field case.

**SAML.** (a) Signature validation gaps: unsigned assertions accepted,
signature not covering the whole assertion (wrapping — XSW family: a valid
signed assertion plus an attacker assertion positioned where the app reads),
signature verified against a cert supplied *in* the message. (b) Recipient/
audience (`Destination`, `Recipient`, `AudienceRestriction`) unchecked →
an assertion minted for one SP replayed at another (use two SPs we control
accounts on, or our own IdP metadata against the target SP). (c) Comment/
parsing differentials (`<!---->` truncation of NameID in some parsers),
NameID formats trusted without verification, assertion replay past
`NotOnOrAfter` or repeated use of one assertion ID. (d) XXE in the SAML
parser itself (assertions and metadata are pre-auth XML) — run the
`xxe-bug-hunter` skill's confirmation ladder against every
unauthenticated XML surface; a negative here does not close (a)–(c),
and a wrapping negative does not close XXE. *Verify:* a session as
A-SP from a mutated/replayed assertion, with the original valid assertion
as the control (it must also work — proving we mutated the right thing).

**JWT — deep issues.** Beyond Round 1's basics (`alg=none`, RS→HS
confusion, weak secret): `kid` pointing at attacker-controlled keys (URL/
file/JWK injection via `kid`/`jku`/`x5u` pointing at *our* JWKS endpoint —
the server fetching it is the proof), embedded `jwk` header trusted,
claim-level flaws (`aud`/`iss` not checked enabling cross-service replay —
mint at the low-value service, spend at the high-value one), tokens without
expiry or with expiry not enforced on refresh, and session JWTs surviving
password change/logout at the *verification* layer (stateless tokens the SP
cannot revoke, where the program counts that). *Verify:* a forged/modified
token accepted for A-SP's data while signed with a key we generated.

**Password reset & recovery.** Token predictability/reuse/no expiry,
reset link host poisoning (Host / X-Forwarded-Host shaping the emailed
link — proven when the email to *our* inbox carries our host), reset that
doesn't invalidate existing sessions (note it; pays only in some grids),
response differentials that enumerate accounts (usually informational —
chain or drop), OTP/MFA recovery weaker than MFA itself (backup-code flow
accepting session-less attempts without rate limits *within program
limits*), support/agent recovery flows out of scope unless the program
names them. *Verify:* B completes a reset of A-SP using only the flaw,
logs in as A, then we restore A's credentials.

**Password-reset poisoning — the host-header playbook** (deepened
Round 4, Nov 2026; the one line above, expanded). Root cause: the
emailed reset URL is built server-side from *request* metadata
instead of a configured origin. The token can be cryptographically
perfect — the flaw is the delivery URL, a workflow bug, not a crypto
break. Real programs file it as Sensitive Data Exposure → Weak
Password Reset Implementation → Token Leakage via Host Header
Poisoning, P2-class (a paid verdict in exactly that taxonomy is this
playbook's trigger; the screenshot's program and amount are
unverified, motivation only).
- **Probe ladder — two test accounts only.** Poisoning a stranger's
  reset is an attack, not a test: B requests the reset, the poisoned
  email must land in an inbox WE control, the click is ours.
  (1) Baseline reset for B; record exactly how the emailed URL's
  origin is formed. (2) Re-request with `Host: <our-canary>` — three
  outcomes, all informative: the emailed link carries our host
  (confirmed, skip to step 5); the request errors (504/500 class) —
  the host value reached the URL builder and broke routing, a strong
  "header is used" signal, keep going; link unchanged (client Host
  not trusted — next rung). (3) Override-header family, one at a
  time: `X-Forwarded-Host`, `X-Host`, `X-Forwarded-Server`,
  `Forwarded: host=…`. Middleware and frameworks often build absolute
  URLs from these even when the real Host is validated — the
  "poisoning via middleware" variant, and the most common production
  shape. (4) Dangling-markup variant: if the host value is reflected
  into the email body unsanitised, append markup through the Host
  value so the victim's click on an apparently-correct link still
  lands on our origin. (5) Close the proof: our listener's log shows
  the victim-side click arriving with `?token=…`; redeem the token
  ONCE, on the real origin, against B; restore B's credentials.
  Tokens typically expire in 15–60 min — run the ladder in one
  sitting.
- **Generalise beyond reset.** Any emailed or displayed absolute URL
  built from the same helper is the same cell: email-verification
  links, workspace/team invites, magic login links, email-change
  confirmations, shared-file notifications. A reset that resists
  poisoning does not clear the invite flow built by a different team.
- **What does not pay:** host reflected only in non-actionable
  contexts (canonical tags, sitemap output) with no tokenised URL;
  poisoning that only works on our own account with our own token
  (no cross-account redemption = no finding); a "poisoned" link the
  application generates but the mail template discards.

**Email/phone change & session lifecycle.** Change-email without re-auth or
without verifying control of the *new* address combined with reset → ATO;
change notifications sent only to the new address; sessions (and API
tokens, SSO links) surviving an email change or password reset that should
have revoked them; concurrent-session behavior across A/B on one account.

### 4. Evidence and report

- The flow diagram (as-run), marking the exact step where the check failed
- Captured artifacts at our own endpoints (codes, assertions, links landing
  on our origin), with our tokens redacted in the filed copy
- The end state proof: B operating A-SP (a screenshot/pair showing A's
  canary data), then confirmation the test accounts were restored/unlinked
- Impact in the grid's language: full ATO vs partial (session-only,
  requires one victim click, requires a pre-existing local account) —
  stated exactly, since grids price those shapes very differently
- **Submission is the user's action** — deliver paste-ready text (house rule)

## Kill signals

- Chain needs the victim to paste a token, disable a protection, or use a
  third party outside program scope → downgrade or kill per the grid
- "Linking" behavior is the product's documented, verified-email-only design
  and the IdP in the test actually verifies → by-design; record, move on
- Forged token accepted only by an endpoint that returns the caller's own
  data anyway → no boundary crossed; kill
- Same root cause in the disclosed map (identity planes are well-picked) →
  duplicate; hunt the adjacent flow instead

## References

- OWASP Cheat Sheet Series — https://github.com/OWASP/CheatSheetSeries
  (OAuth2, SAML Security, JSON Web Token, Forgot Password entries — read
  the defenses as the test plan)
- IETF RFC 9700, OAuth 2.0 Security Best Current Practice (web reference)
- PortSwigger Web Security Academy (web reference) —
  https://portswigger.net/web-security (OAuth and JWT tracks)
- Evaluated, tooling rejected: ticarpi/jwt_tool (its wiki playbook is a
  fair *reading* reference; the tool and its wordlists were not adopted),
  SAML debugger/raider-class browser plugins (same ruling) — see
  ADOPTIONS.md Round 2
- Companion skills: `web2-api-bug-hunter` (session/API basics),
  `mobile-app-bug-hunter` (SSO inside apps), `cloud-vrp-bug-hunter`
  (workload-identity federation)

## Field lessons (Nov 2026)

Hard rules earned on live passes (MSRC identity groundwork, Okta/Auth0
prepass, Safe, 1inch); they outrank the playbooks above wherever they
overlap.

- [ ] **Corpus first, probes second.** Build the fixed-bug corpus before
      diagramming flows: disclosed ATO write-ups, vendor security
      bulletins, IdP changelog/fix notes, and the current RFC/BCP text. A
      candidate matching documented behavior is **dead on arrival**.
      Precedent (Safe C1, 13 Nov 2026): a real, PoC-proven bug rejected
      unpaid as a *documented limitation*. Identity twin: the PKCE
      `plain`-method hypothesis was killed by the corpus/specs before any
      live test — spec-allowed behavior is not a finding, however odd it
      looks.
- [ ] **Verify platform gates before building the lab.** Identity hunting
      dies at structural walls that recon must catch first: personal
      Microsoft accounts cannot create Entra tenants (AADSTS16000/50020 —
      proven, do not retry), credential-assignment programs sit unassigned
      for days (Okta/Auth0 via Bugcrowd), and IDV gates decide which
      platforms exist at all (Bugcrowd IDV done; HackerOne Veriff still
      the open question). A gate found mid-pass is a recon failure.
- [ ] **Quote the AI-report policy verbatim in the prepass.** Blanket ban
      (1inch: *"AI-generated reports will not be considered"*; BNB Chain
      §4.3) vs accuracy-only (Patchstack §6.7 sanctions only *incorrect*
      AI-generated assumptions). Record the clause per program.
- [ ] **Verify end-to-end with raw evidence: B authenticated as A, or it
      is a lead, not a finding.** Capture the full flow at our own
      endpoints (codes/assertions landing on our origin, session binding
      observed), then restore/unlink the test accounts. A suspicious
      parameter, an accepted-but-unused token, or a flow that "should"
      chain is an *observation* — recorded, never dressed up. Accuracy is
      money (Patchstack cuts the monthly bounty 1:1 by rejection rate).
- [ ] **Timestamp every candidate at discovery** (Asia/Jakarta, in the
      pass note, immediately). Strict clocks exist (1inch: report within
      **24 hours of discovery**), and identity evidence (codes, assertions,
      reset links) is perishable — capture it when it lands, not later.
- [ ] **Check the LATEST audits, tags, and IdP behavior.** Outside maps
      missed fresh 2026 audits three passes running (Safe). IdPs patch
      federation behavior silently; re-run the baseline flow (the
      un-mutated control must work, per the SAML playbook) at the start
      of every pass instead of trusting an older flow diagram.
