---
name: webhook-security-hunter
description: Use when testing webhook surfaces in authorized bug-bounty scope, in both directions — receiver-side (the target receives provider webhooks: signature verification bypass, downgrade to legacy algorithms, raw-body vs parsed-body verification flaws, timestamp-not-signed replay, event-id dedup races, secret-as-API-key design flaws) and sender-side (the target lets users register webhook/callback URLs: registration-time SSRF validation, scheme/IP-literal/metadata handling, redirect-following delivery, DNS rebinding). Also covers the discovery case: products whose webhooks have no API surface and are dashboard-configured only. Cross-ref ssrf-bug-hunter for the delivery-egress matrix once registration accepts a URL. Trigger on "webhook", "callback URL", "signature verification", "Stripe-Signature", "X-Hub-Signature", "webhook replay", "register webhook", "event delivery".
---

# Webhook Security Hunting

House skill, written 2026-11-16. Adapted in part from
inerthel-agi/security-hardening `references/appsec/webhooks-security.md`
(Apache License 2.0 — control list and test-suite shape), fused
with offensive technique notes from Lorikeet Security's webhook
assessment write-up (read first-hand) and our own field result on
the Relay hunt (`~/workspace/relay-hunt/R2-RESULTS.md` §7), where
the entire webhook surface turned out to be dashboard-only. See
`~/workspace/custom-skills/ADOPTIONS.md`, Round 8.

Webhooks invert the API trust model: a public endpoint that
*accepts state-changing input from the network* and authenticates
it with a shared secret instead of a session. Every control below
exists because some receiver skipped it. Hunt both directions —
they are different bug classes sharing a name:

- **Receiver-side**: the target consumes webhooks (from Stripe,
  GitHub, a bridge, an oracle…). Forgery surface.
- **Sender-side**: the target *sends* webhooks to user-registered
  URLs. SSRF / egress surface.

## Step 0 — map the surface before probing

1. **Does an API surface exist at all?** Check the live OpenAPI /
  docs for webhook endpoints. Relay: **zero** — configuration was
  dashboard-only (Apps → Advanced → Webhooks, one endpoint per
  App, events fire for requests made with any key in the App).
  If registration is UI-only, the registration probes become a
  **browser step**; say so in the lane plan instead of guessing
  dashboard backend URLs.
2. **Inventory the scheme** from docs + one legitimate delivery to
  your own listener: signature header name(s), algorithm,
  what's signed (raw body alone, or `timestamp.body`), timestamp
  header, event/delivery id header, the secret's nature (below).
3. **Whose secret is it?** Relay signs deliveries with HMAC-SHA256
  over `${timestamp}.${raw body}` keyed with **the API key that
  made the request** — the scheme is sound, but the signing secret
  *is* the API-calling credential: no privilege separation between
  "can call the API" and "can forge webhook events". That is a
  design note when documented (Relay: documented — noted, not
  filed); it becomes a finding when a *lower*-privilege credential
  (a read-only key, a leaked publishable key) can sign for
  state-changing events.

## Receiver-side probe set

Run against a receiver you control the counterpart for (your own
integration on the target, or the target's receiver with your own
provider account feeding it — never forge events into another
user's integration).

1. **Baseline negatives**: no signature header, empty header,
   garbage signature, signature from a *different* secret.
   Any of these processing = no verification = the finding
   (CWE-345). Check every event type, not just the common one —
   verification is often wired into one handler and forgotten on
   a sibling route (legacy path, second provider, health/echo
   route that shares the controller).
2. **Algorithm downgrade**: where a provider historically sent
   both SHA-1 and SHA-256 headers (GitHub's `X-Hub-Signature` vs
   `X-Hub-Signature-256`), test whether the receiver accepts the
   SHA-1 header alone, an empty SHA-256 with a valid SHA-1, or an
   `alg`-style confusion if the scheme is JWT-shaped.
3. **Raw-body vs parsed-body**: verification must run over the
   exact raw bytes. Send a *validly signed* body, then resend the
   same JSON re-serialized (key order changed, whitespace added,
   unicode escaped differently). If the mutated-bytes version is
   accepted, verification runs over a parsed/re-serialized body —
   canonicalisation differs between signer and verifier, and
   byte-level smuggling opens. The reverse (valid signature
   rejected after a proxy re-serializes) is an availability note,
   not a finding.
4. **Timestamp binding**: is the timestamp *inside* the signed
   payload? Modify the timestamp header while keeping the
   original signature — acceptance means the timestamp is
   unsigned metadata and the freshness window is decorative
   (Lorikeet's standard test). Then the true replay: capture a
   legitimate delivery, wait past the documented tolerance
   (Stripe-style ±5 min), replay it byte-identical. Processing
   with side effect = replay protection broken (CWE-294).
5. **Event-id dedup**: replay the same delivery *inside* the
   tolerance window — a correct receiver acks (200) with **no
   second side effect**. Then race it: fire the same delivery
   ~20–100× in parallel; check-then-write dedup without a unique
   constraint double-processes under concurrency (this is where
   `race-state-machine-hunter`'s burst discipline applies).
   Providers retry on any non-2xx, so "the provider sent it
   twice" is normal traffic — the side effect must be idempotent
   by design, and your evidence is the doubled effect, not the
   doubled request.
6. **Secret lifecycle**: rotation with two active secrets (both
   old and new sign during the window — Relay documents this);
   a *deactivated* key/secret must stop its events — test that a
   revoked credential's signatures die with it. Secrets appearing
   in URLs, logs, or client-side code are a separate leak class;
   check the dashboard/API responses for the signing secret being
   readable by lower roles than can change it.
7. **Payload trust**: does the receiver act on body fields it
   could refetch authoritatively (amounts, statuses, identities)?
   A receiver that credits `amount` from the body — even a
   *validly signed* one from a cheaper event type or a test-mode
   event — confuses provenance. Test-mode vs live-mode confusion
   (test secrets signing live effects) belongs here.

## Sender-side probe set (registration + delivery)

Registration acceptance is **not** the verdict — delivery
behaviour is. For each candidate URL, record both: does the form/
API save it, and does a triggered delivery actually reach it?

- Schemes: `http://` where docs promise HTTPS-only; `file://`,
  `gopher://` and friends (usually rejected at parse — confirm).
- IP literals: `https://127.0.0.1/…`, `https://[::1]/…`,
  `https://169.254.169.254/…` (cloud metadata — the prize),
  `https://localhost/…`, decimal/octal/hex IP forms, `0.0.0.0`.
- Parser confusion: credentials in URL (`https://expected@evil/`),
  fragments, `@` in path, URL-encoded host separators — the
  registration validator and the delivery HTTP client are two
  parsers (cross-ref `api-parser-differential-hunter`).
- Redirects: register a URL on *your* listener that 302s to a
  metadata/loopback address — does the delivery client follow,
  and does it re-validate the target? (Open-redirect → internal
  is the classic chain; full egress matrix in `ssrf-bug-hunter`.)
- DNS: a hostname that resolves public at registration and
  internal at delivery (rebinding) needs a time-separated test;
  note whether delivery pins the resolved IP.
- Delivery controls worth recording even when they hold:
  timeout, response-size cap, dedicated egress range — their
  presence is the negative evidence that closes the sub-class.

## Verdict discipline

| Observation | Verdict |
|---|---|
| State-changing receiver processes unsigned/forged events | Finding (prove with your own integration's side effect) |
| Timestamp unsigned; stale replay processes with side effect | Finding (CWE-294) |
| Same delivery id double-processes, incl. under parallel replay | Finding — evidence is the doubled effect |
| Verification over parsed body (byte mutations accepted) | Finding — canonicalisation bypass |
| Registration saves a metadata/loopback URL **and** a test delivery reaches it | SSRF finding (hand to `ssrf-bug-hunter` evidence standards) |
| Registration saves it, delivery is egress-filtered | Inconclusive → negative once delivery is proven blocked; record both halves |
| Signing secret == API key, documented | Design note — not a finding alone |
| No API surface; dashboard-only configuration | Surface fact — registration probes become a browser step, not a dead end |

## Reporting

Follow `bounty-report-triage`. Receiver-side reports live on the
captured legitimate delivery + the mutated replay pair, with the
side effect shown twice (or once, forged). Sender-side reports
follow the SSRF confirmation ladder: canary first, internal reach
second, credentials last — never skip rungs to make the title
bigger. State the scheme inventory (headers, what's signed,
tolerance) in the report; triage cannot judge a replay claim
without knowing what the signature was supposed to bind.
