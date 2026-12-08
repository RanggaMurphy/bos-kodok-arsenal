---
name: bounty-recon
description: Use when starting on a bug-bounty program whose assets are not yet mapped — recon and attack-surface mapping inside a program's published scope: seed expansion (acquisitions, ASN, reverse WHOIS, analytics relationships), passive recon (CT logs, passive DNS, search/GitHub dorking, Wayback/GAU, cloud assets), in-scope active recon (subdomain enumeration, live-host probing, content/parameter discovery, JS endpoint and secret extraction), attack-surface mapping, subdomain monitoring, API-version discovery. Pairs with bounty_program_prepass (eligibility first) and bounty-targets-data as an offline scope feed. Trigger on "recon", "map the scope", "attack surface", "subdomain", "asset discovery", "program baru", "petakan target".
---

# Bounty Recon & Attack-Surface Mapping

Methodology cherry-picked and rewritten in our own words from
Ormus-Solutions/LibreSecOps-Claude-Code `recon-methodology` and Jason
Haddix's TBHM v4 (Recon edition), both verified 2026-11-14 (see
`~/workspace/custom-skills/ADOPTIONS.md`), plus the arkadiyt
bounty-targets-data feed and house rules. Deepened 2026-11-14
(Round 4) against primary sources read first-hand: ProjectDiscovery's
subfinder documentation (source/key model), the Wayback CDX Server
API reference (query parameters), and the Certificate Transparency
framework (RFC 6962 / RFC 9162).

## Gate zero — scope before packets

- Run `bounty_program_prepass` FIRST: eligibility verified, scope copied
  verbatim into the pass note. Recon never widens scope; it only maps
  what the brief already allows. Wildcard scope (`*.example.com`) does
  NOT automatically mean every discovered subdomain is in scope —
  bounty-targets-data carries this caveat in its own data; re-check the
  brief per asset class.
- Cross-check scope offline against **arkadiyt/bounty-targets-data**
  (machine-readable scope dumps for HackerOne, Bugcrowd, Intigriti,
  YesWeHack, Federacy, HackenProof; refreshed every ~30 minutes). It is
  a cross-check feed, never a substitute for the live brief.
- Respect brief-level method bans even when recon is passive: some
  programs forbid scanners outright (Atlassian Bugcrowd: manual only).
  "Passive" sources that hit the target's own infra (brute-force enum,
  port scans) are ACTIVE — only inside scope and only if the brief
  allows them.

## Philosophy

Most hunters run the same tools against the same crown-jewel hosts. The
findings live at the edges: forgotten subdomains, old API versions,
acquired-company domains nobody folded into the main inventory, staging
environments, internal tools accidentally exposed. Recon quality — how
you process, correlate, and act on the data — decides whether you find
them. Tool-only recon finds only what every other hunter's tools find.

## Pipeline order and honest yields

The phases run in order because each stage's output is the next
stage's input — and because yield collapses at every stage, which is
normal, not a failed run (field expectations, not measurements):

| Stage | Collapses | What survives |
| --- | --- | --- |
| Seeds (Ph. 1) | company → root domains | a handful of extra in-scope roots; acquisitions are the high-value tail |
| Passive collection (Ph. 2) | roots → raw names/URLs | raw name lists run many times the live surface; most are dead, parked, or CDN edges |
| Resolution + probing (Ph. 3) | raw → live | the small live residue — this count, not the raw count, is the recon yield |
| Mining (Ph. 2–3) | archives/bundles → paths & params | thousands of archived URLs collapse to a unique-path set; value concentrates in few param names and removed endpoints |
| Mapping (Ph. 4) | live surface → ranked queue | single-digit hunting targets worth a specialist pass |

If a stage produces *more* than the stage before it, something is
double-counted — dedupe before proceeding.

## Phase 1 — Seed expansion (TBHM's distinctive layer; do this BEFORE enum)

Standard playbooks skip this and start at subdomain brute-force. Don't.

- **Acquisitions:** list the company's acquired startups/brands
  (Crunchbase, press releases). Acquired domains often carry separate,
  older, less-reviewed stacks — and are frequently in wildcard scope.
- **ASN enumeration:** find the org's ASNs and IP ranges (amass intel,
  metabigor, bgp.he.net). Netblocks reveal sibling domains and
  self-hosted services invisible to subdomain wordlists.
- **Reverse WHOIS / registrant pivots:** other domains registered by the
  same org/email expose dev brands, regional properties, legacy apps.
- **Analytics & ad-pixel relationships:** shared Google Analytics /
  Tag Manager / ad IDs (BuiltWith, publicwww) link "unrelated" domains
  operated by the same company.
- Output of this phase: a SEED LIST (roots + related domains), each seed
  marked in-scope / out-of-scope / needs-brief-check. Only in-scope
  seeds proceed.

## Phase 2 — Passive recon (no target interaction)

- **Certificate Transparency:** CT is a public, append-only log of
  effectively every publicly-trusted certificate issued (RFC 6962 /
  RFC 9162; browsers require it) — the closest thing to a census of a
  target's public TLS names, including hosts never listed in public
  DNS and hosts retired years ago (entries are never removed). Query
  per seed via crt.sh's JSON output or CertSpotter, or let subfinder's
  crtsh source pull it alongside the other passive sources. Read the
  yield properly: one cert's SAN list hands you the sibling hosts
  sharing it; a wildcard entry (`*.seed`) proves a namespace exists
  but hides the leaf names — pair wildcards with DNS brute/permutation
  in Phase 3. Limits: names behind internal CAs never appear, and a
  logged name is a *lead*, not a live asset — it still needs
  resolution and a scope check before anything active.
- **Passive DNS & subdomain aggregators:** sources overlap heavily —
  the union beats any single one, and raw counts flatter (dead names
  dominate; yield is what survives resolution in Phase 3). Keyed
  aggregators (SecurityTrails, VirusTotal) carry the deepest history
  but meter it; free no-key sources (RapidDNS, DNSDumpster, AlienVault
  OTX) are shallower but fine for a first pass; ProjectDiscovery's
  Chaos is a bulk dataset of the same class. In practice run
  `subfinder -all` and let it aggregate (40+ sources), configured with
  API keys in `~/.config/subfinder/provider-config.yaml` — per
  ProjectDiscovery's docs, a long list of sources (Censys, Shodan,
  SecurityTrails, VirusTotal, GitHub, Chaos…) silently returns
  nothing without keys, so a keyless `-all` run is quietly a fraction
  of the real surface. Use `-cs` with JSON output to keep per-source
  attribution in the raw file — when a name matters later, which
  source produced it is how you judge it.
- **Search-engine dorking:** `site:seed -www`; exposed files
  (filetype:env/yml/config/pdf/doc); `inurl:admin|panel|dashboard`;
  `inurl:login|signin|auth`; `inurl:api|swagger|graphql`; error/debug
  strings for stack disclosure.
- **GitHub/GitLab dorking:** `"seed" password|api_key|secret`,
  `org:<company> AWS_SECRET_ACCESS_KEY`. Found credentials are
  REPORT-ONLY evidence — never authenticate with a leaked credential
  unless the brief explicitly allows it; most briefs treat that as out
  of bounds. Note it, route it to the report skill as an exposure
  finding with the dork that proves it.
- **Historical URLs:** two ways in — convenience wrappers
  (waybackurls / GAU) for a quick pull, or the Wayback CDX API
  directly (`web.archive.org/cdx/search/cdx`) when the pull matters.
  The CDX parameters that do the work: `matchType=domain` (host plus
  all subdomains), `filter=statuscode:200` (drops the crawler noise),
  `collapse=urlkey` (one row per unique URL — the mining view),
  `fl=original` (URLs only). Triage the output in order: dedupe to
  unique path shapes; extract the **parameter-name inventory** (names
  alone leak features — reset/impersonation/debug/tenant parameters
  the current UI never sends); then filter for interesting files
  (`\.(json|xml|yml|config|env|bak|sql|log)`), path segments
  (api|admin|internal|staging|dev|test) and parameter names
  (token|key|secret|auth). Highest-value step: diff archived paths
  against the live app — removed from the UI is routinely not removed
  from the server, and dead endpoints in archives often still live on
  forgotten hosts. Discipline: CDX throttles (expect 429s) — pace
  queries and cache the raw response; and archive absence proves
  nothing (coverage is crawler-driven, robots exclusions bite).
- **Field case: pure-recon PII exposures on a wildcard scope
  (added 2026-11-18).** HackerOne public programme, wildcard domain;
  two Critical PII findings, zero exploitation — all recon (researcher
  Fares Fawzey / @0xbatot). Two increments over the pipeline above:
  (1) *Iterative exclusion dorking.* Don't run `site:*.seed -www` once:
  append `-<host>` for **every** newly discovered host and re-run,
  iterating until results dry up, paginating 5–10 pages deep per round.
  Each exclusion forces the engine to surface deeper, less-linked hosts
  that the popular results bury. (2) *Wayback recovery check on
  "protected" URLs.* A sensitive file whose live URL answers 302/403/
  404 is not closed: check the archive for a snapshot of that exact
  URL — in the case, an HR export redirected to the homepage live but
  downloaded in full from an archived snapshot, no auth (1,200+
  employee records: salary bands, DOBs, emergency contacts, review
  notes). Redirect is not access control, and yesterday's exposure
  survives in archives after today's fix. Pair with the sensitive-file
  filter as the triage over the merged URL corpus (extensions:
  xlsx|xls|csv|pdf|docx|sql|sqlite|db|bak|zip|env|log|json|xml|yml|
  config|key|pem|ppk|ovpn|rdp|p12; path keywords: backup|dump|export|
  database|confidential|internal|private|secret|admin|users|employee|
  payroll|hr|finance|credential|password|token|api_key). **House
  deviation from the write-up's conduct, binding:** proof is the
  unauthenticated response itself (status, headers, content type, a
  first-bytes/structure sample at most) — we never download and read a
  full real-user dataset to "confirm contents"; enumeration stops at
  minimal proof per the standing data-leak discipline. Provenance:
  write-up at medium.com/@0xbatot; full text supplied by Rangga by
  paste on 2026-11-18 after Medium's Cloudflare check blocked every
  agent-side read route. **Unverified against a live target at
  adoption** — the dorking loop and archive check are the banked items.
- **Cloud asset patterns:** S3 (`<co>`, `<co>-backup`, `<co>-staging`,
  `<co>-dev`, regional forms), Azure Blob (`<co>.blob.core.windows.net`),
  GCS (`storage.googleapis.com/<co>`); cloud_enum with company keywords.
  Public-read CONFIRMATION is one HEAD/GET — never bulk-download a
  bucket's contents (data minimisation; the listing itself is the proof).

## Phase 3 — Active recon (in-scope only)

- **Enumeration:** amass (passive + brute), subfinder -all; merge with
  CT/passive lists, dedupe into one master host list.
- **Live probing:** httpx with status/title/tech-detect/content-length;
  drop parked and wildcard-catchall noise; keep the odd ones (unusual
  titles, old server banners, non-standard ports' web UIs).
- **Port scan** (only if the brief allows): naabu top-1000, nmap -sV on
  found ports. A port scan against a program that bans scanning is a
  ban, not a shortcut.
- **Content discovery:** ffuf with raft-medium wordlists on interesting
  hosts; API endpoint wordlists on API hosts; parameter discovery
  (ffuf param mode / Arjun) on endpoints that take input.
- **JS analysis:** the fastest route to the API surface the UI never
  links. Collect bundles from live hosts (script tags, webpack chunk
  manifests) *and* from archives (CDX `matchType=prefix` over the
  asset paths catches bundles for features already removed). Extract:
  endpoint paths (quoted route strings, fetch/axios call sites, route
  tables), internal/staging hostnames, and API base URLs baked into
  config objects. Check for source maps (`.map`) — they hand back
  original source, comments, and the full route table. Then triage
  every key-shaped string before calling it a finding:
  - **Publishable by design (not findings):** Firebase web config
    (apiKey + projectId), Google Maps *browser* keys, Stripe `pk_live_`
    publishable keys, public OAuth client IDs, analytics IDs. These
    ship in client JS on purpose. One becomes a finding only with
    demonstrated abuse (unrestricted billable key use, open Firebase
    rules) — that proof belongs to the specialist skill, not to the
    string's presence.
  - **Actually sensitive:** anything labelled secret/private, signing
    keys, credentials embedded in URLs, tokens minted for internal
    services. Report as exposure evidence under the GitHub-dorking
    rule above — never authenticate with them unless the brief
    explicitly allows it.

## Phase 4 — Attack-surface map (the deliverable)

Consolidate into a table before any hunting starts; every row is a
ranked hunting target for the specialist skills:

| Category | Map | Why it matters |
| --- | --- | --- |
| Subdomains | all discovered hosts, live/dead | forgotten hosts run old software |
| Technologies | servers, frameworks, CMS per host | known CVEs, framework-specific classes |
| Entry points | login, register, upload, API endpoints | each is a test target |
| APIs | REST/GraphQL/WebSocket + versions | weaker controls than the UI |
| Auth | OAuth, SAML, JWT, session shape | highest-impact flaw class |
| Third-party | CDNs, SaaS widgets, integrations | takeover + leakage surface |
| Cloud assets | buckets, blobs, serverless | misconfiguration, public access |
| Admin panels | CMS/DB/monitoring consoles | exposure + default-cred checks per brief |

Rank by: forgotten-ness × entry-point richness × auth surface. The
main marketing site is almost never rank 1.

## The recon record — so the pass can be resumed

Keep one directory per program pass; raw outputs are evidence (a
source re-run next month returns different data — the dated raw file
is what *this* pass actually saw):

```
<program>-pass/
  scope.txt          scope verbatim from the prepass
  seeds.txt          Phase-1 roots, scope flag noted per seed
  subs-raw.txt       union of passive sources, source attribution kept
  subs-live.txt      resolved + probed master list (httpx output)
  urls-archive.txt   raw CDX / wayback output, cached
  js/                bundles pulled + endpoint-extraction output
  RECON.md           the Phase-4 map, the ranked queue, and the
                     dead-ends list (what was checked and cleared)
```

Rules: every list dated in RECON.md; the attack-surface table is
copied into RECON.md, not left in terminal scrollback; dead ends are
recorded with the same care as hits — a resumed pass that re-walks
cleared ground burns the budget the edges needed. The diff between
two runs' `subs-live.txt` *is* the subdomain-monitoring deliverable
below.

## Standing patterns

- **Subdomain monitoring:** for long-running programs, re-run enum
  periodically and diff — new subdomains are new features deployed
  without full security review.
- **API-version discovery:** when v2 is current, probe v1/v3 existence
  (ffuf over version segment). Older versions routinely lack controls
  added later. Existence-probing only; testing still follows the brief.
- **Technology-shaped testing:** fingerprint first, then route: Spring
  → Spring classes, WordPress → WP classes, GraphQL → web2-api GraphQL
  section. Recon output decides which hunter skill loads next.
- **Dangling-DNS / subdomain-takeover check (added 2026-11-18):** for
  every enumerated subdomain, resolve the CNAME chain; flag NXDOMAIN /
  SERVFAIL on the target while the record persists, NS delegation to an
  unregistered zone, or an A record to an unallocated cloud IP.
  High-value abandoned prefixes: `new. preview. course. delivery.
  beta. feedback. assets. legacy. addons-preview.`
  Provider fingerprints (HTTP body strings): GitHub Pages "There isn't
  a GitHub Pages site here" · S3 `NoSuchBucket` · Heroku "No such app" ·
  Shopify "Sorry, this shop is currently unavailable" · UserVoice "This
  UserVoice subdomain is available" · Fastly "Fastly error: unknown
  domain" · Azure App Service "404 Web Site not found" · Vercel
  `DEPLOYMENT_NOT_FOUND`. Test HTTP and HTTPS — some providers answer
  differently per scheme. Tools (leads only): `subjack`, `subzy`,
  `nuclei -t http/takeovers/`.
  Manual verify per candidate, all three: `dig CNAME sub` exists +
  `dig A <target>` NXDOMAIN + provider error string on the live host.
  Claim minimally: an index page carrying your researcher username +
  timestamp, screenshot, report written BEFORE releasing the claim —
  and never serve malicious content from a claimed host.
  **Escalation checklist — run before filing; a bare takeover is
  Low/Medium, these make it pay:** (1) host in an OAuth `redirect_uri`
  allowlist (incl. wildcard) → host a callback receiver → 1-click ATO
  (Critical); (2) main app sets parent-scoped cookies
  (`Domain=.target.com`, non-`__Host-`) → session fixation from the
  claimed sibling (High); (3) host in CSP `script-src` → persistent
  stored-XSS equivalent (Critical); (4) host matches the API CORS
  allowlist/regex → credentialed cross-tenant read (High); (5) host in
  email DNS (DKIM selector / SPF include / MX) → spoofed mail passing
  SPF+DKIM (High). One chain = High; two composing = Critical.
  Triage gate: publish a unique HTML marker on the claimed host AND
  demonstrate one downstream impact before submitting.
  Disclosed calibration: Vercel deleted-project takeovers were treated
  Critical where the host was RPC/wallet-trusted; Zendesk host-mapping
  takeovers chained to support-mail interception → reset theft;
  Fastly historically attaches dangling hostnames without CNAME
  ownership proof.
- **Fingerprint → version discipline:** a tech *name* is not a
  version. httpx `-tech-detect` yields names; version claims need
  evidence, ranked: (1) explicit version strings in assets, meta
  tags, error pages; (2) behaviour differentials — a feature or error
  that exists on only one side of a known version boundary;
  (3) server banners — weakest, and actively misleading where distro
  backports patch without bumping the version string. Only when two
  evidence classes agree does a version enter the recon record, and
  only then does it feed the N-day mode (amendment below): a
  banner-matched "vulnerable version" on a backported build is a
  false lead that wastes the filing race.
- **Mobile-app pivot:** when scope includes a mobile app, the app is
  a seed source, not just a target: backend base URLs, tenant hosts
  and pinned API versions extracted from the binary (method lives in
  `mobile-app-bug-hunter`) feed Phase 1 as seeds. Every host found
  that way re-enters through Gate zero — an app talking to a host
  does not put the host in scope.

## Anti-patterns (house-reinforced)

- Scanning without recon (nuclei/Burp active scan on the main domain) —
  finds only commodity bugs, usually duplicates.
- Ignoring scope edges — "adjacent" assets are the fastest route to a
  platform ban and legal exposure.
- Tool-only approach — tools multiply knowledge; they don't replace it.
- No organisation — structured per-target directories, one master host
  list, a tracking note; recon you can't re-read in a week is wasted.
- Skipping passive recon — archives and CT logs hand you, free, the
  surface that active scanning then verifies.

## Amendment (Round 3d, 14 Nov 2026) — N-day / CVE-signal hunting mode

A recon mode, not a new skill: when a fresh CVE or vendor advisory
lands for a stack that bounty targets commonly run (document parsers,
SSO libraries, API gateways, self-hosted panels — e.g. the 2025 Apache
Tika and SysAid XXE CVEs logged in `xxe-bug-hunter` §8), the window
between disclosure and fleet-wide patching is a legitimate hunting
season. Method: (1) fingerprint the target's version from behaviour,
error strings and asset metadata — a banner claim is a lead, not a
version; (2) confirm the program's scope actually covers the affected
component (the Patchstack lesson applies literally: the vulnerable
component class must be in scope); (3) reproduce the CVE's *minimum*
proof in our own lab context first, then the gentlest in-scope probe;
(4) expect duplicates — N-day findings race the whole internet, so
file fast with complete evidence or consciously pass. Never spray a
public exploit at a target to "check the version". Step (1)'s
fingerprint follows the two-evidence-class discipline under Standing
patterns ("Fingerprint → version discipline") — this mode consumes
version claims; it does not mint them from banners.
