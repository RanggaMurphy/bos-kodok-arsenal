---
name: ssrf-bug-hunter
description: Use when hunting or verifying server-side request forgery (SSRF) in authorized bug-bounty scope: any feature where the server fetches a user-influenced URL (webhooks, import-from-URL, link preview/unfurl, avatar/image fetch, PDF generators and headless renderers, SSO/OIDC metadata URLs, feed readers), plus hidden fetch surfaces (Referer analytics, forwarded-host headers, async/background workers). Covers the confirmation ladder (canary first, internal reach second, credentials last), classic vs blind handling, cloud metadata endpoints and their header gates (IMDSv2, GCP, Azure), and the filter-bypass matrix (IP obfuscation, URL parser confusion, redirect chaining, DNS rebinding). Trigger on "SSRF", "server-side request forgery", "metadata endpoint", "169.254.169.254", "webhook URL", "import from URL", "DNS rebinding", "parser confusion".
---

# SSRF Bug Hunting

Methodology rewritten in our own words from sources read first-hand on
2026-11-14 (see `~/workspace/custom-skills/ADOPTIONS.md`, Round 3d):
PortSwigger Web Security Academy (SSRF + blind SSRF) and the YesWeHack
bug-bounty SSRF guide, which synthesises Orange Tsai's *A New Era of
SSRF* (Black Hat 2017 — parser-confusion class; the original slides
were not re-read this pass, the techniques are adopted as presented by
YesWeHack and PortSwigger). SSRF previously lived as scattered mentions
in `web2-api-bug-hunter`, `cloud-vrp-bug-hunter` and as one rung of
`xxe-bug-hunter`; this skill is now the owner. CWE-918; OWASP Top 10
2021 A10.

The one-sentence model: **the bug is not "the server fetched my URL" —
it is "the server fetched a URL from a network position I could never
reach myself, and something there trusted it."** Every rung below
exists to prove progressively more of that sentence.

## House discipline — confirmation ladder

1. **Map fetch surfaces** (§1), including the hidden and async ones.
   A fetch feature working as documented against public URLs is not a
   finding; note it and hunt the trust boundary.
2. **Canary confirmation.** Point the feature at OUR listener.
   DNS-only hit = something resolved our name (weak signal — resolvers
   and prefetchers do this); an HTTP hit from the target's egress,
   ideally carrying the expected path/token, is the real primitive.
   For async surfaces, keep the listener alive for hours, not minutes
   — callbacks can arrive from a different IP long after the request.
3. **Classify classic vs blind.** Classic (response reflected) is
   direct-read. Blind means impact must be built from secondary
   oracles (§4). Do not report blind as if it were classic.
4. **Prove internal reach, minimally.** Loopback or one RFC-1918
   target, one benign path. Port/state inference via timing and error
   differentials is an oracle — label its confidence honestly.
5. **Credentials are the last rung, and read-only.** If the metadata
   path is open, enumerate the role NAME first; fetching the
   credentials document itself is the standard proof on most programs
   — but never *use* retrieved cloud credentials to call cloud APIs
   unless the program's brief explicitly allows it. Possession in the
   report is the finding.
6. Out of scope = not fetched. SSRF probes make the *server* touch
   third-party and internal systems; prepass scope rules gate every
   step, and internal sweeping beyond the minimum proof is how
   hunters get banned, not paid.

## 1. Surface map — where servers fetch

| Surface | Notes |
|---|---|
| Obvious URL inputs | Params named `url`, `uri`, `callback`, `image_url`, `avatar`, `feed`, `source`, `target`, `dest`, `redirect_uri`…; webhook configurators; "import from URL"; link unfurl/preview; RSS readers. Also values that *decode* to URLs (base64/URL-encoded blobs in otherwise opaque params). |
| Integration config | SAML metadata URL, OIDC discovery URL, custom IdP endpoints — admin-set but often tenant-set too; cross-ref `identity-sso-bug-hunter`. |
| File-embedded URLs | Anything parsed server-side that dereferences URLs: XXE (owned by `xxe-bug-hunter`), SVG `<image href>`, DOCX external relationships, markdown/HTML rendered to PDF. |
| PDF generators / headless renderers | A class of their own (§3): full browser = JS execution, custom methods/headers, `file://`, multi-request pages. Fingerprint the stack (HeadlessChrome UA in callbacks, which resource types load, JS on/off) before choosing payloads. |
| Headers | Analytics that visit the `Referer`; proxy/middleware that dereference `X-Forwarded-Host`, `X-Original-URL`, `X-Rewrite-URL`, `Forwarded`. Collaborator-Everywhere-style passive injection finds these while doing other work. |
| Async / background workers | Report generators, email renderers that inline images, moderation scanners that fetch submitted URLs, indexers, scheduled digests. Different team, weaker assumptions, delayed callbacks — the long-lived listener from ladder step 2 exists for these. |
| JS-mined endpoints | Fetch/proxy/preview routes present in JS bundles but never linked in the UI (`/api/fetch`, `/api/unfurl`, `importFromUrl`…). Undocumented URL params are unhardened URL params; recon feeds this skill. |

## 2. Cloud metadata — the highest rung

All providers expose a link-local metadata service trusted *because*
only the instance can reach it. SSRF breaks exactly that assumption.

| Provider | Endpoint | Gate |
|---|---|---|
| AWS IMDSv1 | `http://169.254.169.254/latest/meta-data/iam/security-credentials/` | None — plain GET returns role creds. Enumerate role name, then the role's document. |
| AWS IMDSv2 | same, via `/latest/api/token` | Requires a PUT with `X-aws-ec2-metadata-token-ttl-seconds` header, then the token header. A GET-only SSRF cannot climb this; a headless-browser or header-controlling SSRF can. State which primitive you hold before claiming the rung. |
| GCP | `http://metadata.google.internal/computeMetadata/v1/` | Requires `Metadata-Flavor: Google` header (legacy v1beta1 paths historically exempt). |
| Azure | `http://169.254.169.254/metadata/instance?api-version=2021-02-01` | Requires `Metadata: true` header. |
| DigitalOcean | `http://169.254.169.254/metadata/v1/` | None on the base paths. |

Beyond metadata: loopback admin panels that trust localhost (the
access-control check often lives in a front component the back-end
request never traverses), RFC-1918 siblings with weak posture, and
orchestrator APIs. One benign internal read outranks a hundred
inferred ports in triage.

## 3. Headless-renderer SSRF (PDF/screenshot/preview)

Why it is a separate class: the fetcher is a real browser. JS in the
rendered page can `fetch()` internal targets and write results into
the DOM → the PDF/image you download *is* the exfiltration channel,
which also solves the blind problem. Custom methods and headers are
available (IMDSv2's PUT-token flow becomes reachable), `file://`
reads work in many wkhtmltopdf/WebKit configurations, and every
subresource (`img`, `iframe`, CSS `@import`, `link`) is another fetch.
With JS disabled, passive elements still confirm and partially read
(iframe rendering of internal pages, CSS-based probes). Watch the
renderer's fixed wait time — slow fetch chains must land before the
snapshot; make the page block until the data is in the DOM.

## 4. Blind SSRF — building impact without a read channel

- **OAST is the detection floor** (ladder step 2), not the impact.
  PortSwigger's honest framing: a bare callback proves the primitive;
  exploitability must be constructed.
- **Internal port/host inference** from timing, status and error
  differentials. Present as a probabilistic map, not a scan result.
- **Second-order exploitation:** sweep payloads at internal services
  that themselves call back (the internal target becomes your OAST
  amplifier), or make the server connect to *your* service and attack
  its HTTP client with a malicious response (client-library bugs are
  the rare bridge from blind SSRF to code execution).
- **State-changing GETs:** internal endpoints that act on a bare
  request act whether or not you can read the reply. One demonstrated
  side effect on a benign internal action of ours > ten inferred
  admin panels.

## 5. Filter bypass matrix — reach for the rung that matches the defence

Order matters: identify the defence shape first (blocklist, allowlist,
resolve-then-check), then pick the matching family. Spraying the whole
matrix is scanner behaviour.

- **IP obfuscation** (vs string blocklists): decimal `2130706433`,
  octal `0177.0.0.1`, hex `0x7f.0.0.1`, shorthand `127.1`, IPv6
  `[::1]`, v4-mapped `[::ffff:127.0.0.1]`; a hostname *we* control that
  resolves to loopback beats literal-IP filters entirely.
- **URL parser confusion** (vs allowlists — Tsai 2017): the validator
  and the HTTP client disagree about which component is the host.
  Userinfo (`http://expected.com@127.0.0.1/`), fragment tricks
  (`http://expected.com#@127.0.0.1/`), encoded separators, DNS-hierarchy
  embedding (`https://expected-host.our-domain/`). Language-dependent:
  PHP, Python urllib, Java URL, Go net/url have all disagreed with
  their sibling HTTP clients historically. Fingerprint the stack,
  then pick the discrepancy — do not spray all of them.
- **Redirect chaining** (vs validate-then-fetch): an open redirect on
  an allowed domain, or our own redirector. 301/302 downgrade POST to
  GET on most clients; **307 preserves the method** — decisive when
  the internal target needs POST. A low-severity open redirect kept in
  reserve is an SSRF key; log it during other passes for this moment.
- **DNS rebinding** (vs resolve-and-verify): TTL-0 domain answers the
  validation lookup with a public IP and the fetch lookup with
  `127.0.0.1`. Defeats allowlists and blocklists alike because the
  validated value was genuinely external. Last resort — it is slow,
  flaky, and some resolvers pin; two failed rebinds = record and move
  on.

## 6. What does NOT pay

- The feature fetching **public internet URLs as designed** (every
  unfurler on earth) with no internal/metadata reach demonstrated.
- A DNS-only canary hit with no HTTP interaction and no internal
  differential — reportable at most as a weak blind signal; most
  programs will call it informational, and they are usually right.
- "SSRF" that can only reach the attacker's own tenant data.
- Internal port maps built on timing alone, claimed as confirmed
  services. Inference is not interaction.

## 7. Reporting

Follow `bounty-report-triage`. Title = primitive + proven reach:
"Blind SSRF in webhook delivery — loopback admin panel interaction
confirmed via callback timing" loses to "SSRF in webhook delivery —
AWS IAM credentials retrieved from instance metadata" only when the
second is literally true. Evidence pack: canary logs with timestamps
and egress IPs, the differential pairs (public URL vs internal
target), the metadata role-name listing before any credential
document, and for blind cases the oracle methodology with sample
sizes. Severity honesty: public-fetch-only < blind internal reach <
classic internal read < metadata credentials. Triage teams for this
class check the ladder rung first and the prose second.
