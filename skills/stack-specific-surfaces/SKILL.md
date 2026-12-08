---
name: stack-specific-surfaces
description: "Per-stack signature surfaces, mined when recon fingerprints the framework: Next.js (middleware bypass CVE-2025-29927, Server Actions, _next/data IDOR, image-optimizer SSRF), Node/Express (prototype pollution and its RCE sinks, trust-proxy spoofing, /proc/self reads), Laravel (Ignition RCE CVE-2021-3129, Telescope/Horizon exposure, .env/APP_KEY chain, env override CVE-2024-52301), ASP.NET/SharePoint-adjacent (ViewState parser differential, trace.axd/elmah.axd, Telerik chains, ToolShell preconditions). Use after bounty-recon fingerprints a stack; pair with the class hunter that owns the mechanism. Spring Boot is intentionally absent — see the note at the end."
---

# Stack-Specific Surfaces — mine on fingerprint, not by default

Generic class hunters miss the surfaces a framework grows by itself:
debug consoles, data routes, signed-URL schemes, framework parsers.
When recon names the stack, run that stack's section, then route any
primitive into the owning class skill for depth.

## Next.js

Fingerprint: `x-nextjs-*` / `x-powered-by` headers; `"buildId":"..."` in
HTML (needed to build `/_next/data/` paths); version in
`/_next/static/chunks/framework*.js`; `__NEXT_DATA__` SSR props block.

Surfaces:
- **Middleware bypass CVE-2025-29927:** header `x-middleware-subrequest:
  middleware:middleware:middleware:middleware:middleware` (also
  `src/middleware`, `pages/_middleware`) makes Next skip middleware
  entirely. Affected before 12.3.5 / 13.5.9 / 14.2.25 / 15.2.3. Check:
  200 on a middleware-gated route (`/admin/...`) with the header and no
  session = bypassed.
- **Server Actions:** invoked via `Next-Action` header / action IDs in
  HTML/JS; auth is often enforced client-side only — POST the action ID
  with an empty/invalid session and see if it executes.
- **`/_next/data/<BUILD_ID>/*.json`:** prerendered page data — enumerate
  ids (`users/1,2,3,100,1000.json`) for cross-user props (IDOR).
- **`/_next/image?url=&w=&q=`:** SSRF candidate, but confirmation is
  strict: non-allowlisted URLs return 400 by default (normal rejection,
  NOT a bypass) and a 200 returns an optimized image, not the upstream
  body — status codes never confirm. Only an OOB callback or a
  known-internal vs known-external body diff proves it.
- Middleware matcher gaps: `/_next/static/../admin/...`,
  `/%5Fnext/data/<BUILD_ID>/...`, encoded `..%2F` inside data paths.
- `NEXT_PUBLIC_*` and `__NEXT_DATA__` props: scan for non-public secrets
  baked into client bundles; `.js.map` source maps reconstruct TS source.
- `/api/revalidate?secret=&path=` if exposed; ISR cache poisoning needs
  a unique marker + `x-nextjs-cache`/`age` proof of persistence —
  reflection alone is not poisoning.
- Dev-overlay paths (`/__nextjs_original-stack-frame`) in production =
  `next dev` running — 404 is the healthy answer.

## Node / Express

Fingerprint: `X-Powered-By: Express`, Node stack traces, exposed
`/package.json` / `/package-lock.json` (dependency + version list).

- **Prototype pollution:** `__proto__` / `constructor.prototype` keys in
  JSON bodies and `qs`-style query params (`?__proto__[polluted]=yes`,
  `?constructor[prototype][admin]=1`) on merge/settings/search
  endpoints; dangerous merges via `lodash.merge` / `Object.assign`.
  Confirm: the polluted key appears in a LATER unrelated response
  (`/api/me`) that never carried it. RCE sinks once polluted:
  `child_process` options (`shell`, `env.NODE_OPTIONS=--inspect=<oob>`),
  EJS options (`__proto__.outputFunctionName`), lodash template
  `__proto__.sourceURL` (CVE-2021-23337). RCE proof = OOB callback or
  returned `id` output.
- **trust proxy:** `X-Forwarded-For` / `X-Real-IP` spoofing against IP
  allowlists; rotating fake IPs defeat IP-based rate limits.
- SSTI probes in EJS/Pug/Handlebars contexts (`<%= 7*7 %>` → 49).
- `child_process` interpolation on utility endpoints (`/api/ping`,
  `/api/convert`, `/api/dns`, `/api/scan`).
- Node-specific LFI targets: `/proc/self/environ` (env incl. cloud
  keys), `/proc/self/cmdline`, `/proc/self/cwd`; attacker-controlled
  `require()` paths. (Depth: `file-path-trust-boundary`.)

## Laravel

Fingerprint: `laravel_session` cookie, `X-Powered-By: PHP`, Whoops /
Ignition error pages, `/storage/` paths.

- **Ignition RCE CVE-2021-3129:** `APP_DEBUG=true` + Laravel < 8.4.2 →
  unauthenticated RCE via `/_ignition/execute-solution` (log-file
  manipulation chain; public tooling: ambionics/laravel-ignition-rce).
  Debug check: `/_ignition/health-check` + Whoops page on a 404.
  Confirm: `id` output in the response.
- **Env override CVE-2024-52301:** with `register_argc_argv=On`,
  `?--env=local` / `?--env=testing` flips the app's environment over
  HTTP (debug on, seeded creds, weaker guards). Fixed 11.31.0 /
  10.48.23 / 9.52.17. Confirm via debug page or env banner change.
- **Telescope / Horizon:** `/telescope` (+ `/telescope/api/requests`,
  `/api/commands`, `/api/redis`, `/api/environment`) exposes request/
  response logs, DB queries, env vars; `/horizon` (+ `/api/stats`,
  `/api/jobs/failed`) exposes queue payloads that often carry tokens/
  PII. Anonymous 200 with real data = High; a login redirect = healthy.
- **.env / APP_KEY chain:** `/.env`, `.env.production`, `.env.backup`,
  `.env.local`, plus `/storage/logs/laravel.log`. APP_KEY disclosure →
  decrypt encrypted cookies → forge session → ATO (Critical). House
  discipline: prove with ONE forged session against your own second
  account; never harvest the key beyond the proof.
- **Signed URLs:** find `signature=` params; test whether ALL params are
  covered — modify a non-signature param, drop the signature, append
  extra params. Partial coverage = unauthorized action (Medium–High).
- Mass assignment via Eloquent (`$guarded=[]`): add `is_admin` / `role`
  / `verified` to profile-update and registration bodies (depth:
  `business-logic-bug-hunter` / `web2-api-bug-hunter`).

## ASP.NET / WebForms (and the SharePoint bridge)

Fingerprint: `X-AspNet-Version` (Framework 4.x only — its presence alone
is a disclosure), `X-AspNetMvc-Version`, `Server: Microsoft-IIS/*`;
cookies `ASP.NET_SessionId`, `.ASPXAUTH`, `FedAuth`; body fields
`__VIEWSTATE`, `__VIEWSTATEGENERATOR`, `__EVENTVALIDATION` = WebForms.
**`__VIEWSTATEENCRYPTED` empty = signed-only ViewState** (validationKey
alone suffices to forge); non-empty = signed + encrypted (both keys
needed). Exact patch level leaks via a stale-ViewState POST → 500 body
carrying the framework version string.

Surfaces:
- `/trace.axd` anonymous 200 = Critical (last ~50 requests incl.
  Authorization headers); a localhost-only 403 can fall to
  `X-Forwarded-For: 127.0.0.1` where the app trusts that header.
- `/elmah.axd` anonymous 200 = High (stack traces, paths, sometimes
  connection strings).
- WCF `*.svc?wsdl` / `*.svc/mex` and legacy `*.asmx?WSDL` — contracts
  often anonymously enumerable even when operations 401; contracts may
  expose admin operations.
- Handlers: `/Telerik.Web.UI.WebResource.axd?type=rau`,
  `/ChartImg.axd`, `/ScriptResource.axd`, `/WebResource.axd`.
- `customErrors mode="Off"` → full stack traces; alternate error paths
  (malformed ViewState, bad Content-Length) can drop below the handler.

**ViewState parser differential (the core check):** send 7 shapes
against a real form — garbage `AAAA`, real prefix, flipped-bit real
ViewState, oversize, XML-shaped, LosFormatter-style prefix. Two distinct
error strings split the parsers: `"Validation of viewstate MAC failed"`
(MAC-checked path) vs `"The state information is invalid for this page
and might be corrupted"` (legacy ObjectStateFormatter path dispatching
BEFORE the MAC check on some shapes). The split response is the proof
of the dual-parser anti-pattern. Web-farm variant: the MAC-failure 500
naming `<machineKey>` sync confirms unsynchronized AutoGenerate keys.
machineKey sources: `web.config` in public repos is the recurring leak.
Gate: signed-only ViewState alone = Low–Medium primitive; + recovered
machineKey = Critical chain (ysoserial.net gadget, executes as the
`w3wp.exe` identity). A finding files only when the full chain reaches
attacker-attainable impact, reproducible in <10 minutes.

Named chains:
- **ToolShell CVE-2025-53770 (SharePoint):** anonymous 200 on
  `/_layouts/15/ToolPane.aspx?DisplayMode=Edit` + signed-only ViewState
  + anonymous FormDigest via `_api/contextinfo`; permanently unpatched
  on EoL SP2013. (Infra context: `enterprise-infra-hunter` §4.)
- Telerik UI for ASP.NET AJAX: CVE-2017-11317 (RadAsyncUpload RCE,
  builds ≤ 2017.1.118; keys baked into the affected public DLL),
  CVE-2017-11357, CVE-2019-18935 (2017Q3–2019Q3; needs Telerik key +
  machineKey).
- Sitecore CVE-2021-42237 ViewState deserialization chain.
- SharePoint Picker SafeControl enumeration (CVE-2019-0604 family):
  differing errors for "type exists but not whitelisted" vs "type does
  not exist" let a `Microsoft.SharePoint.*.WebControls.*` wordlist
  reconstruct the SafeControl list.
- Request-validator scope: blocks `<` in the QUERY STRING only — Cookie/
  Referer headers, JSON/XML bodies, and multipart fields are NOT
  covered in classic ASP.NET; moving the payload into those contexts is
  the bypass class.

## Intentionally absent: Spring Boot

The source file for Spring Boot tripped a safety check during the
2026-11-18 review and its content was not used. Spring surfaces
(Actuator family etc.) stay with general knowledge + the owning class
skills until a clean source is reviewed and banked properly. Do not
treat this section's absence as "Spring is covered."

---
*Provenance: patterns distilled 2026-11-18 from the public
Claude-BugHunter bundle (elementalsouls, MIT), rewritten in house
method; Spring Boot excluded as noted. Unverified against a live target
at adoption; validate on first use.*
