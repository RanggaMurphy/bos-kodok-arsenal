---
name: client-side-browser-bug-hunter
description: Use when hunting client-side/browser bug bounties beyond checklist basics: XSS class taxonomy (stored/reflected/DOM/mutation), DOM clobbering, XS-Leaks and XS-Search side channels, modern CSRF variants, CORS misconfiguration with credentials, web cache deception and poisoning, HTTP request smuggling concepts, clickjacking-adjacent framing leaks. For Google/Microsoft/Meta-class web VRPs where cross-site impact is rated in the program's own grid. Trigger on "XSS", "DOM clobbering", "XS-Leaks", "CSRF", "CORS", "cache poisoning", "cache deception", "request smuggling", "client-side".
---

# Client-Side / Browser Bug Bounty Hunting

Methodology cherry-picked and rewritten in our own words from the sources
statically audited on 2026-11-12 (see `~/workspace/custom-skills/ADOPTIONS.md`,
Round 2): the XS-Leaks Wiki (Apache-2.0, the Google-launched community
knowledge base at xsleaks.dev), OWASP Cheat Sheet Series entries for the
client-side classes (CC BY-SA 4.0), and the PortSwigger Web Security Academy
used as a web reference (its XSS, CSRF, CORS, cache, and request-smuggling
tracks are the canonical deep dives). **Text only — nothing installed or
run.** Round 1's `web2-api-bug-hunter` owns the API/auth playbooks; this
skill owns everything that happens *in the victim's browser*.

## Rules of engagement (non-negotiable)

1. **The victim in every PoC is our own browser profile.** Cross-site
   findings are demonstrated with two origins we control (attacker page on
   our domain/localhost, target session = our account A in a browser we
   drive) plus account B and anonymous as controls. Never lure, message, or
   test against a real user.
2. **Self-XSS is not a finding** in serious VRPs unless chained (e.g. into
   CSRF-less account actions, login CSRF, or another user's view). Say so
   up front; hunt the chain or move on.
3. **Program grids rule severity.** Google-class VRPs pay cross-site classes
   on their own rows (XSS, CSRF/XSLeaks/clickjacking tiers, domain-tier
   multipliers) and exclude plenty (XSS on sandboxed domains, missing
   headers alone, clickjacking on non-sensitive pages). Read the grid for
   the exact target domain before rating anything.
4. **Cache and smuggling proofs stay tiny and ours.** One poisoned entry on
   a URL we created, verified from a second clean profile, then stop —
   never seed a shared cache with anything that could reach real users;
   prefer targets/paths the program names, and our own test pages wherever
   the platform allows.

## Workflow

### 1. Recon

- [ ] Program: domain tier of the target, the cross-site rows of its reward
      grid, its stated exclusions (sandboxed/content domains, header-only
      issues, self-XSS), test-account provisions
- [ ] Client surface inventory: where user input is rendered (own view vs
      *other users'* views — only the latter pays), rich-text/markdown/
      filename handling, client-side routing and template rendering, postMessage
      handlers, service workers, cached authenticated pages, CDN behavior
- [ ] Browser-state inventory for XS-Leaks: which target pages change
      observably with A's private state (search result counts, presence of
      an object, login state) — a state-dependent page is an oracle waiting
      for a leak channel
- [ ] Duplicate map: the program's disclosed cross-site reports for the same
      surface; these classes are heavily hunted on flagship domains — prefer
      new features, secondary domains in tier, and leak *chains*

### 2. Harness

Three browser contexts we control: (1) attacker origin serving our PoC page,
(2) victim profile signed in as A, (3) control profile signed in as B and
one anonymous. A client-side finding = the attacker page, loaded in the
victim profile, producing script execution in the target origin *or* a
reliable one-bit (then multi-bit) inference about A's private state, with
the B/anonymous controls showing the difference is A's data, not noise.

### 3. Bug-class playbooks

**XSS taxonomy — hunt by sink, not by payload.** (a) *Stored*: fields other
users render — profile fields, comments, filenames, invite names, imported
content; verify in B's view of A's object. (b) *Reflected*: parameters
echoed into HTML/JS contexts; verify from a clean profile (browser
protections and our own extensions lie). (c) *DOM*: trace source→sink in
the app's own JS (location/hash/postMessage → innerHTML, document.write,
template insertion); the server never sees it, so server logs are not
evidence either way. (d) *Mutation (mXSS)*: content that is inert at rest
but mutates when the app round-trips it through innerHTML/sanitizers —
rich-text editors and HTML email/preview panes are the habitat. Sanitizer
bypasses count as their own class: name the sanitizer and the exact
construct that survives it. *Verify:* execution in the target origin in the
victim profile, payload delivered the way a real attacker would (a stored
object, a link), not typed into our own console.

**DOM clobbering.** Pages that read configuration from `window.name`,
element IDs/names, or form properties an attacker page/object can shadow.
Hunt where stored HTML or markdown rendering lets us plant `id`/`name`
anchors/forms, then show a security-relevant variable (API base URL, CSRF
token source, redirect target) resolving to our value. *Verify:* the
clobbered read changes a real behavior in A's session, not just a console
print.

**XS-Leaks / XS-Search.** Model first (from the wiki): a leak needs an
*inclusion* (a way the attacker page loads the target cross-origin), a
*detectable difference* tied to A's state, and an *oracle* to read it.
Channels to work through: timing (response-size/state-dependent work),
frame/window counting, error/load events on subresource inclusion, redirect
counting (including CSP-report based), cache probing, connection-pool and
download/behavior oracles. XS-Search is the applied form: a search endpoint
whose result count/time differs per candidate string leaks A's private
content character-class by character-class — demonstrate on a canary string
in A's data with B as the no-result control. Check mitigations as part of
the proof: SameSite mode, Fetch Metadata resource isolation, COOP/CORP,
X-Frame-Options/frame-ancestors — a leak that only works with mitigations
the target doesn't claim is still a leak; a leak blocked by a mitigation
the target *does* deploy is a kill.

**CSRF — modern variants.** Beyond missing tokens: token validation that
accepts empty/missing values, token not tied to session, SameSite=Lax
bypass via top-level GET state changes or same-site (subdomain) requests,
login CSRF, OAuth-flow CSRF (missing `state` — cross-ref the identity
skill), JSON CSRF via simple-request content types, and CSRF on the API
where cookie auth is accepted alongside tokens. *Verify:* our attacker page
drives a real state change in A's account (visible in A's own UI after),
controls: no change when logged out or when the token is enforced.

**CORS misconfiguration.** Only the credentialed shapes pay: origin
reflection with `Access-Control-Allow-Credentials: true`, `null` origin
accepted with credentials, trusted-subdomain regex flaws (prefix/suffix
matching), and preflight-free simple requests reading responses they
shouldn't. *Verify:* our origin reads A's authenticated response body —
headers observed without a readable body is informational, say so.

**Web cache deception & poisoning.** Deception: coax the CDN into caching
A's authenticated page under a public-looking URL (path confusion —
static-looking suffixes, delimiters, encoded separators), then fetch it
anonymously; prove with A's canary string in the cached body, fetched in
the anonymous context. Poisoning: unkeyed inputs (headers, host variants,
parameter cloaking) reflected into a cached response served to others;
prove with our marker on our own test URL in a second clean profile.
Both: one entry, minimal blast radius, report immediately — cached
artifacts can outlive the session.

**HTTP request smuggling (concept-level, program-permitting).** Front/back
disagreement on body framing (CL/TE family, obfuscation variants) is
high-severity where in scope and *out of scope or restricted in many
programs* — confirm explicit permission first, test only against the
program's designated targets, use timing-based detection before any
queue-poisoning proof, and never leave a poisoned queue state behind.

**Framing/clickjacking-adjacent.** Only where the grid pays it: sensitive
actions frameable without frame-ancestors/XFO, and framing-enabled XS-Leak
oracles (frame counting needs the page frameable — note the interplay).

### 4. Evidence and report

- The attacker page (hosted by us) + the exact navigation that delivers it
- Victim-side observation: executed context/origin for XSS; the bit(s)
  leaked and the inference procedure for XS-Leaks, with B/anon controls
- For CSRF/CORS: the state change or response body, before/after, in A's
  own session view
- Rating strictly in the target program's grid language (its class row ×
  domain tier), with the chain stated if the class only pays chained
- **Submission is the user's action** — deliver paste-ready text (house rule)

## Kill signals

- Self-XSS with no chain, XSS on a domain the grid prices at zero/sandbox,
  or execution only in our own view of our own object → kill or downgrade
  honestly
- "Leak" whose detectable difference also appears for B/anonymous → noise,
  not A's state; kill
- CORS headers present but no credentialed read of A's data → informational
- CSRF blocked by SameSite/token on replay from a truly cross-site context
  (our first attempt was same-site by accident) → retest correctly, then kill
- Cache effect not reproducible from a second clean profile → kill

## References

- XS-Leaks Wiki — https://github.com/xsleaks/wiki (rendered: xsleaks.dev)
- OWASP Cheat Sheet Series — https://github.com/OWASP/CheatSheetSeries
  (XS-Leaks, CORS, CSRF, and DOM-clobbering-adjacent entries, inverted into
  probes)
- PortSwigger Web Security Academy (web reference) —
  https://portswigger.net/web-security (XSS/DOM, cache, and smuggling tracks)
- Payload corpus (consult, never bulk-fire): swisskyrepo/PayloadsAllTheThings
- Companion skills: `web2-api-bug-hunter`, `identity-sso-bug-hunter`

## Field lessons (Nov 2026)

Hard rules earned on live passes (Google Cloud console client-side family,
Looker Studio matrix, Safe, 1inch); they outrank the playbooks above
wherever they overlap.

- [ ] **Corpus first, probes second.** Before probing any surface, build its
      fixed-bug corpus: published audits, disclosed reports, known-issues
      lists, framework/vendor fix notes. A candidate matching a documented
      behavior is **dead on arrival** — kill and record it, do not polish
      it. Precedent (Safe C1, 13 Nov 2026): a real, PoC-proven bug rejected
      unpaid as a *documented limitation*. Browser-flavored twin: a cached
      snapshot rendering after ACL revocation looked like an access-control
      bug and was the product's **documented data-cache behavior** (Looker
      TC-06/TC-07) — the corpus check is what kept it out of a report.
- [ ] **Quote the AI-report policy verbatim in the prepass.** Blanket ban
      (1inch: *"AI-generated reports will not be considered"*; BNB Chain
      §4.3) vs accuracy-only (Patchstack §6.7 sanctions only *incorrect*
      AI-generated assumptions). Record the clause; never carry one
      program's regime into another.
- [ ] **Verify end-to-end in our own browser harness, raw evidence or it
      didn't happen.** Framework-level behavior lies in both directions:
      console probes must distinguish *stored raw* from *rendered escaped*
      (the Cloud console stored XSS payloads in IAM fields unfiltered yet
      rendered them fully escaped — clean), and a reflection is only real
      after the click/navigation test (Cloud Shell dialog: `javascript:`
      neutralized by the sanitizer; attribute-breakout string became a
      harmless relative href). Below the program's impact bar = an
      *observation* in the notes, never a dressed-up report — accuracy is
      money (Patchstack cuts the monthly bounty 1:1 by rejection rate).
- [ ] **Timestamp every candidate at discovery** (Asia/Jakarta, in the pass
      note, immediately). Strict clocks exist (1inch: report within
      **24 hours of discovery**).
- [ ] **Check the LATEST audits/tags and framework versions.** Outside maps
      missed fresh 2026 audits three passes running (Safe); on the
      client-side the same trap is the framework's current sanitizer/
      escaping behavior — verify against the deployed build, not against
      write-ups of older versions.

## Deep playbook: HTTP request smuggling / desync (added 2026-11-14)

Upgrades the smuggling concepts above to current depth, distilled from
own2pwn-fr/a2pwn `request-smuggling` (verified 2026-11-14; AGPL source,
methodology rewritten here) and PortSwigger's research line (Kettle,
"HTTP Desync Attacks" → 2025 "HTTP/1.1 Must Die"). The front-end and
back-end disagree on where one request ends; the smuggled prefix then
poisons the NEXT visitor's request on the shared connection.

**Variants to test, in order:**
- **CL.TE** — front uses Content-Length, back uses Transfer-Encoding.
- **TE.CL** — the reverse.
- **TE.TE** — both parse TE, one is fooled by obfuscation (duplicate TE
  headers, leading space/tab, `Transfer-Encoding: xchunked` shapes).
- **CL.CL** — duplicate Content-Length disagreement.
- **0.CL / CL.0** — the 2025 endgame: one side treats CL as 0 (or
  absent), the other reads the body as a new request (CVE-2025-4366
  Cloudflare Pingora, CVE-2025-32094 Akamai).
- **Client-side desync** — the victim's own browser is induced to send
  the poisoning request (the browser-powered variant; pairs with the
  XSS/CSRF material above).
- **H2→H1 downgrade** — CL/TE confusion smuggled inside an HTTP/2
  request that an HTTP/1.1 back-end mis-reads.

**Method (recon → probe → confirm → exploit → chain):**
1. Recon: confirm a multi-tier path (CDN/proxy/LB via Server/Via/
   X-Cache headers). No second tier, no desync.
2. Probe with TIMING: a TE.CL/CL.TE probe that stalls the socket if a
   desync exists (the back-end waits for bytes that never arrive).
   Raw-byte control is mandatory — hand-build the malformed request;
   normal HTTP libraries "fix" the framing you are testing.
3. Confirm with the DIFFERENTIAL (the only real proof): send the
   smuggling request, then a benign follow-up on the same connection;
   if your smuggled prefix (e.g. `GPOST` → "Unrecognized method GPOST")
   appears in the FOLLOW-UP's response, the desync is proven. A single
   400 or timeout proves nothing — malformed requests error normally.
   Repeat the poison→victim pair to rule out keep-alive noise.
4. Exploit/chain only to the brief's ceiling: cache poisoning (store a
   malicious response), front-end access-control bypass, credential
   capture into a controlled endpoint. On shared production
   infrastructure the victim in your differential is your OWN
   follow-up request — never another user's live traffic.

## Deep playbook: Prototype pollution (added 2026-11-14)

New class for this skill (index-verified against yaklang/hack-skills
`prototype-pollution` and the PayloadsAllTheThings PP corpus,
2026-11-14). JavaScript objects inherit from `Object.prototype`;
merging attacker JSON that carries `__proto__`, `constructor`, or
`prototype` keys can rewrite defaults for EVERY object in the process
(server) or page (client).

**Detection (black-box):**
- Find merge/assign sinks fed by JSON: deep-merge utilities, query
  parsers (`?__proto__[x]=y` bracket syntax), config updaters,
  `Object.assign` chains on request bodies.
- Probe with a canary key: pollute `__proto__` with a unique property
  (e.g. `polluted_canary_7f3a`) via each candidate vector (JSON body,
  query string, multipart field names), then trigger an unrelated
  request/route and observe whether the canary appears in behaviour
  (a default option suddenly set, a check bypassed, the property
  reflected). No observable canary effect = no finding.
- Client-side: pollute, then watch for DOM gadgets — libraries that
  read options (e.g. a `src`/`href`/`innerHTML` default) off plain
  objects turn pollution into XSS; the chain must reach a sink you can
  name, same standard as the XS-Leaks material above.

**Server-side impact shapes (demonstrate, don't assert):** auth/
permission defaults flipped by a polluted flag, allowlist defaults
gained, and the known RCE gadget families — template engines reading
polluted options (EJS), child_process spawn options inherited from
polluted defaults, Kibana-class gadget chains. The gadget is
app-specific: identify the library that consumes the polluted default
before claiming impact.

**What does not pay:** pollution that only affects the attacker's own
request context, libraries on patched merge implementations
(lodash ≥4.17.12-era fixes and equivalents — verify the deployed
version), and "the key was accepted" with no downstream effect shown.

## Deep playbook: Sanitizer allowlist audit — Markdown/rich-text renderers (added 2026-11-18)

Adopted 2026-11-18 from @Bug_Breakdown's summary (17 Nov 2026) of a
disclosed report, written up by t4nv1 as "The Renderer That Trusted Its
Own Output: Stored XSS Through a Markdown Sanitization Gap"
(https://medium.com/@t4nv1/the-renderer-that-trusted-its-own-output-stored-xss-through-a-markdown-sanitization-gap-80e9a6c8fb05):
a collaborative document editor whose Markdown sanitizer's HTML
allowlist passed an `<iframe>` with its `onload` handler intact, so
merely viewing a document executed script in the viewer's session.
**Label: unverified against a live target at adoption.** The matrix
below generalises the summary's lesson with this skill's standard
sanitizer set; the full write-up text was not fetched in the adoption
pass, so payload-level detail beyond the summary is ours, not his.

**The seam.** Conversion and sanitization are separate steps: the
renderer turns Markdown into HTML, the sanitizer filters HTML, and each
trusts the other. The allowlist is the attack surface — any element the
sanitizer permits is a carrier, and every attribute on it is a candidate
sink. Testing "are `<script>` tags stripped?" tests almost nothing;
the reported bug survived because nobody audited the *permitted* set.

**Enumerate the allowlist empirically.** Submit one probe object per
surface carrying the plausible element set, each with an inert marker,
and read the RENDERED DOM in the viewing context (B viewing A's object)
— never the stored source; what survives rendering is the real
allowlist. Record it per render path: one stored object may render
through web view, preview, email digest, export, and mobile paths with
different sanitizers — test each path separately.

**Work the matrix — every surviving element × its executable vectors:**
- Event-handler attributes: `onload`/`onerror` (iframe, img, svg,
  video/audio/source), `onclick`/`onmouseover`, `onfocus` (+`autofocus`),
  `ontoggle` (details), `onbegin` (SVG animate/set), animation/transition
  handlers where style survives
- URL attributes: `href`/`src`/`action`/`formaction` carrying
  `javascript:`/`data:` schemes; form `action` overridden by a surviving
  button/input `formaction`; `meta refresh` to a script/data URL
- Embedding attributes: iframe `srcdoc`, object `data`, embed `src`,
  svg `use`/`image` hrefs
- Active containers: svg/math subtrees (foreign content changes parser
  rules — the mXSS habitat from §3), `style` element/attribute, template
  content, title/textarea as parser-context breakers

**Contexts that pay:** stored surfaces OTHER users render —
collaborative documents, comments, READMEs, wikis, chat messages,
profile fields, imported files. The attacker plants, the victim merely
views: zero interaction is the severity story, so the PoC must need none.

**Verify (evidence standard):** script execution in the victim profile,
in the target origin, on simply opening the object, with an observable
effect we control (an outbound request to our server carrying a canary,
or a session-context action), B/anonymous controls clean. Name the
sanitizer/library and version where identifiable, and the exact
surviving construct (element + attribute). Stored-but-escaped output,
reflection visible only in our own view, or execution needing any victim
action beyond opening the object → observation or self-XSS, not a
finding (rules 1–2).

**Kill:** the sanitizer strips event attributes and dangerous schemes
across the whole surviving-element matrix on every render path, or
surviving constructs execute only in the attacker's own view.
