---
name: http-transport-hunter
description: "Hunt HTTP transport-layer disagreements: request smuggling (CL.TE/TE.CL/H2 downgrade desync), web cache poisoning and cache deception via unkeyed inputs, and Host-header injection (password-reset poisoning, routing SSRF, path-override ACL bypass). Use when a target sits behind a CDN, reverse proxy, load balancer, or cache — or has a forgot-password/email-link flow. The unifying question: do two components parse the same request differently, and can a third party be made to receive the result?"
---

# HTTP Transport Hunting — Smuggling, Cache, Host

Three classes, one root: two parsers disagree about one request, or one
component trusts a routing header another component doesn't key on.
Fingerprint the chain (client → CDN/proxy → origin) before choosing
payloads; most modern single-parser stacks kill these classes outright.

## Part 1 — Request smuggling

Variants: CL.TE (front uses Content-Length, back uses Transfer-Encoding),
TE.CL (reverse), H2.CL / H2.TE (HTTP/2 front downgrades to HTTP/1.1
origin; H2 length headers don't survive conversion), TE obfuscation
family, cross-protocol desync (e.g. mod_proxy_ajp CVE-2022-26377).

Canonical CL.TE probe: `POST /` with `Content-Length: 13` +
`Transfer-Encoding: chunked`, body = `0` terminator + `SMUGGLED` — the
front forwards per CL, the back stops at the chunk end, and `SMUGGLED`
becomes the start of the next request on the shared connection.

Front-end suitability (fingerprint FIRST, don't burn time):
- Killed by design: Nginx ≥ 1.21 (RFC 9112 strict, 400 on CL+TE), Caddy
  2.x, Envoy ≥ 1.20 for CL/TE (partial H2.CL/H2.TE).
- Historically viable: HAProxy ≤ 2.4 (CVE-2021-40346), AWS ALB + specific
  upstreams (partial CL/TE, H2 viable), Cloudflare→S3/Lambda H2
  downgrade, F5 BIG-IP TMM < 16 (CL.TE), older Citrix ADC, Squid 3.x,
  older Apache Traffic Server, custom Python/Go proxies (frequently miss
  RFC enforcement).
- No `Server` header → one quick space-before-colon probe; a non-400
  answer earns deeper testing.
- Tooling discipline: H2-fronted targets need H2-capable tools (Burp
  Request Smuggler, h2csmuggler, smuggler.py). curl/raw sockets test
  HTTP/1.1 — the wrong protocol entirely.

Confirmation standard (hard rule): **the smuggled effect must land on a
request from a different client/session.** A timing delta in your own
follow-up request proves parser disagreement, not exploitable smuggling.
Impact chains once confirmed: queue poisoning (victim's request processed
under yours → session attachment, victim PII returned to you), cache
poisoning via the smuggled response, front-end ACL bypass (`/admin`
smuggled past the edge), and the **collector gadget** — smuggle a request
to a handler that echoes the full request; the next victim's headers
(Cookie, Authorization) are attributed to your smuggled request and
returned to you. Repeatable on busy keep-alive sockets.

House ROE: confirm on your own second session/account first; never leave
a live smuggled request queued against real traffic beyond the single
confirmation.

## Part 2 — Cache poisoning & deception

Cache-presence signals: `X-Cache`/`CF-Cache-Status: HIT`, nonzero `Age`,
`Via: varnish/cloudfront/fastly`, `Surrogate-Control`, `X-Served-By:
cache-*`. High-value shapes: `cdn./assets./static.` subdomains, dynamic
routes with static-looking suffixes, link shorteners (`/link/ /go/ /ref/`).

Method, in order:
1. Map the cache layer from headers. Establish caching: two identical
   requests, `Age` increments = cached.
2. Vary ONE header at a time to find what is NOT in the cache key.
   Unkeyed test set: `X-Forwarded-Host, X-Host, X-Forwarded-Scheme,
   X-Original-URL, X-Rewrite-URL, Forwarded, X-HTTP-Method-Override,
   X-Forwarded-Server, X-HTTP-Host-Override, X-Forwarded-Proto,
   True-Client-IP, X-Forwarded-Port`, and `Origin` (a reflected ACAO that
   gets cached is a cached CORS break). Burp Param Miner is the canonical
   automated discovery for unkeyed headers/params.
3. **Probe only under a unique cache-buster key** (`?cb=<random>`) so the
   test poison lands on a throwaway MISS — never store a live poison
   under the real victim-shared key while testing. Client-sent
   `Cache-Control: no-cache` does NOT skip storage (RFC revalidation
   only; major CDNs ignore it on cacheable assets).
4. Web Cache Deception: append fake static extensions to authenticated
   dynamic endpoints — `/account/profile.css`, `/dashboard/settings.jpg`;
   extension list `.css .js .jpg .ico ;.css %2e%2ecss .avif` (the `.avif`
   omission defeated Cloudflare's Cache Deception Armor). Check the
   dynamic content is both returned AND stored.
5. Error-response caching: malformed Host / invalid X-Forwarded-Host /
   oversized headers → is the 4xx/5xx cached and served to clean
   requests (poisoned-redirect/error DoS)?
6. Unkeyed parameter poisoning and HPP (app parses first occurrence,
   cache keys the full string); fat GET (body params processed by the
   back-end, ignored by the cache key).
7. Validate storage: re-request the same URL with NO malicious input
   from a different IP / incognito session — the poisoned response must
   arrive there.
8. Record TTL (`max-age` + `Age`) and blast radius (global edge vs
   regional vs single-server) — both drive severity.

Gate 0 (all three required): (1) a separate unauthenticated request from
a different client receives the poisoned response; (2) victim loss is
session/account compromise, attacker JS execution, service denial via
cached errors, or disclosure of a cached private response — "weird
headers" is not impact; (3) full reproduction in ~10 minutes from
scratch. Disclosed calibration points: Shopify X-Forwarded-Host persisted
across cached responses; HackerOne's own `X-Forwarded-Port: 1` cached-301
DoS; GitLab `X-HTTP-Method-Override: HEAD` empty-body cached over real
assets; PayPal WCD (`/myaccount/home/foo.css` cached the authenticated
page ~5h); Akamai hop-by-hop `Connection: Content-Length` edge poisoning.

## Part 3 — Host-header injection

Dangerous inputs: `Host, X-Forwarded-Host, X-Host, X-Forwarded-Server,
X-HTTP-Host-Override, Forwarded` (host class) and `X-Original-URL,
X-Rewrite-URL, X-Override-URL` (path-override class).

- **Password-reset poisoning → ATO (the crown jewel).** The server builds
  the reset link from the request Host. Test, always against YOUR OWN
  test account: direct `Host: evil`, `X-Forwarded-Host`, `X-Host`,
  dual-Host (some stacks read the second), absolute-URL forms
  (`Host: target.evil.com`), port/userinfo confusion
  (`Host: target:1@evil.com`). Confirm by reading the link host in your
  own inbox; use an OOB collaborator domain as the injected host so a
  click/preview-fetch captures the token as proof. Never request another
  user's reset.
- **Cache via Host:** reflection into body (absolute URLs, script src,
  canonical/og:url, redirect Location) + cached on an uncontrolled key =
  Part 2 with a Host vector.
- **Routing-based SSRF:** the front-end picks the upstream FROM the Host
  header — `Host: 169.254.169.254` or an internal hostname forwards your
  request there. Prove with an OOB hit or a metadata response, not a
  status change.
- **Path-override bypass:** stacks honouring `X-Original-URL` /
  `X-Rewrite-URL` route to the override path after the edge ACL checked
  the original — reach `/admin` the edge thought it blocked.
- **OAuth/OIDC poisoning:** Host drives `redirect_uri` or the `issuer` /
  discovery document → code/token theft. (Links into identity-sso-hunter.)

Severity anchors: reset poisoning = Critical (any-user ATO); mass cache
poisoning with JS execution = High–Critical; routing SSRF to metadata =
High; reflection without cache/reset effect = observation, not a finding.

---
*Provenance: patterns distilled 2026-11-18 from the public
Claude-BugHunter bundle (elementalsouls, MIT — built from PortSwigger
research and disclosed reports), rewritten in house method. Unverified
against a live target at adoption; validate on first use.*
