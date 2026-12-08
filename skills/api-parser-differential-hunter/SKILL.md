---
name: api-parser-differential-hunter
description: Use when testing an API for parser differentials — two components reading the same input differently (validator vs binder, gateway vs app, query vs body, schema vs execution). Covers duplicate JSON keys, HTTP parameter pollution, content-type confusion, schema type coercion (AJV coerceTypes: string/array/number juggling), float64 precision loss on JSON numbers above 2^53, canonicalisation gaps, mass assignment, and oversize/unicode handling — with the verdict discipline that separates a fileable divergence from a hardening note. Trigger on "parser differential", "duplicate keys", "parameter pollution", "HPP", "type coercion", "mass assignment", "content-type confusion", "AJV", "parser confusion".
---

# API Parser Differential Hunting

House skill, codified 2026-11-16 from our own field work on the
Relay Protocol hunt (`~/workspace/relay-hunt/R2-RESULTS.md`,
`V1-RESULTS.md` §V1-2; one of the four Relay reports filed that day,
RELAY-2, is this class). The Relay parser came back mostly clean —
which is exactly why the lane is worth codifying: the value is in
the *verdict discipline*, knowing which parser weirdness is a
finding and which is a footnote, before spending a report on it.

The class in one question: **is there a second parser?** A
differential exists only when two components read the same input
and act on different values — the validator approves value A, the
binder commits value B; the gateway routes on the query, the app
executes the body. If one parse feeds everything, there is no
differential no matter how exotic the input.

## Method — prove both reads

For every probe, the evidence must show **two values**: what
validation/schema saw, and what actually got bound or executed
(read it back from the created object, the committed artefact, or
the step/calldata — never infer the bound value from the 200).
Run each probe in both orders and with a valid/invalid pair: the
smuggling shape only appears when you know which of the two values
each side consumed.

**Harness discipline (learned the hard way):** raw-body probes
must carry an explicit correct `Content-Type`. R2's first run sent
duplicate-key bodies with no content type and every test died at a
415 gate — those "rejections" said nothing about the parser. A
result about parsing requires proof the request *reached* the
parser (a schema error, a bound object), not a transport gate.

## Probe set

**1. Duplicate JSON keys.** Same field twice in a raw body:
valid→valid (which binds?), invalid→valid, valid→invalid, across
the security-relevant fields (amount, recipient, chain ids, trade
type, slippage, refund target). Outcomes: last-wins collapse
(Relay: consistent — validation and binding both see the last
value, including `"abc"→valid` returning 200 and `valid→"abc"`
returning 400, proving a single parse) = **no differential, close
it**. First-wins or split reads = finding. Watch for the wart
shape: one field (Relay: duplicate `user`) falling into a generic
500/400 path with a correlation id that is never persisted — a
robustness note, not a differential.

**2. HTTP parameter pollution.** Repeated query params on read
endpoints (both orders, your own ids). Relay: repeats parse to an
array and fail schema (`must be string`) — dead. Live HPP needs a
stack that takes first/last silently *and* a second consumer.

**3. Query-vs-body precedence.** POST with a query param
contradicting the body field. Relay: body wins, query ignored.
A finding needs the reverse somewhere security-relevant (a filter
or auth check reading the query while execution reads the body).

**4. Content-type matrix.** Form-encoded, vendor JSON
(`application/vnd.api+json`), `text/plain` + JSON body, missing
content type, `application/json` + form body. Relay: strict — only
`application/json` parses; everything else 415 or "body must be
object". Confusion pays when a WAF/gateway and the app disagree
on whether a body was JSON at all.

**5. Type coercion (schema validators that coerce).** Fastify/AJV
`coerceTypes` and equivalents *convert* instead of rejecting.
Probe each typed field with: string-for-number (`"1"`), float-for-
int (`1.0`), single-element arrays (`["1000…"]`, `[address]`),
string/number-for-boolean (`"true"`, `1` on feature flags — Relay
honoured both for `useDepositAddress`, minting real deposit
addresses). Then the verdict question: does the binder commit the
coerced value *consistently*? Relay: yes everywhere → hardening
note. Coercion becomes a finding when the coerced value crosses a
boundary the strict type was guarding (a flag that enables a
privileged mode, an id that changes type between check and use).

**6. Number precision — the value-bearing case.** Schema says
string `^[0-9]+$`; a JSON **number** bypasses the string type and
routes through float64: `10000000000000001` binds as
`10000000000000000` (2^53+1 → 2^53; scientific `1e20` accepted in
a form the string pattern forbids). Mechanism check: a fractional
number (`0.5`) rejected by the pattern proves the pipeline is
number → float64 → decimal string → pattern. This was RELAY-2:
fileable as Low because the mutated value is what the server
commits into the order — but note the severity cap honestly: the
response *echoes* the coerced amount, so a client that re-reads
its quote can catch it; the victim is the client that doesn't.
Related canonicalisation gaps: leading zeros accepted and echoed
*verbatim* into the execution step's value; absurd magnitudes
(5,000-digit amounts) passing schema and failing only downstream.

**7. Mass assignment.** Unknown fields, in three flavours:
privileged-looking names (`feeBps`, `solver`, `deadline`,
`orderId`, `requestId`, `minimumAmount`, `isTest`, `debug`),
capitalisation variants (`Amount`), and nested injections into
response-shaped objects (`details.currencyOut.minimumAmount`,
`fees.relayerService.amount`). Check **effect** (did any computed
value move vs the control?) and **reflection** (does the field or
value appear anywhere in the response?). Relay: zero of both,
including a 200 KB unknown field and a 150-deep nested object —
inert is a verdict; record it and move on.

**8. Oversize / unicode / control characters.** 10k-char strings,
200 KB bodies, 150-level nesting, NUL (U+0000) and zero-width
(U+200B) inside addresses, 5,000-char ids on read endpoints.
Relay: no 5xx in ~70 requests; control chars in addresses rejected
with the char echoed in the error (cosmetic only).

**9. Error-surface scan (always, it's nearly free).** Pattern-scan
every error body the lane produced for stack traces,
`node_modules`, internal hostnames, RFC-1918 IPs, SQL/driver
strings, filesystem paths, metadata hosts. Relay: 0 hits in ~70
errors; the only fingerprinting was CloudFront `Via` headers and
stock framework phrasing. A clean scan is a reportable negative
that closes the leak sub-class; a single hit usually outranks
everything else in the lane.

**10. Newline / multi-value injection in single-value fields.**
The validator reads one string; a downstream consumer (mail
service, SMS gateway, logger) splits it on line breaks and acts
on several values. Canonical case: password reset —
`{"email": "victim@mail\nattacker@mail"}` passes a single-value
check, then the mailer delivers the victim's reset link to BOTH
addresses: account takeover from one request. Probe `\n`, `\r\n`,
`%0a` (plus double-encoded forms) in `email`, `username`, `name`,
`phone`, `address` — every field forwarded to an email/SMS/log
consumer — across JSON, form-encoded, and multipart bodies
(parsers differ per content type). Controls: baseline single-
address request on your own account first; BOTH probe addresses
are inboxes you control, and the "victim" slot is always your own
account's address, never a third party's. Confirmation is
delivery-side, not response-side: two artefacts arrive, or the
response names both recipients; a response merely echoing the raw
string proves nothing (single parse — close it). Modern stacks
usually reject or encode the newline at the mail boundary, so the
hit rate is low: budget one request per variant, manual only.
Dual delivery of a security artefact (reset link, OTP, invite) to
an attacker-controlled second address = finding (auth-bypass /
ATO class); a split that only reaches logs = log-injection note,
don't inflate. (Technique tip: @zohebxsec, X, 17 Nov 2026 —
unverified against a live target; adopted as a standing probe on
Rangga's order, 17 Nov 2026.)

## Verdict discipline (the point of this skill)

| Observation | Verdict |
|---|---|
| Single parse feeds validation + binding (dup keys collapse consistently) | No differential — close |
| Coercion binds the coerced value consistently, caller's own params only | Informational hardening note (disable coercion / canonicalise) |
| Coerced/mutated value is committed server-side and differs from what the client sent (float64 amount) | Fileable, severity set by visibility (echoed = lower) and who can be harmed |
| Validator sees A, binder commits B (any probe) | Finding — the classic smuggle; prove both reads |
| Single value splits downstream into multiple acted-on values (probe 10) | Finding when a security artefact reaches an attacker-controlled value; log-only split = note |
| One field errors inconsistently, no state bound | Robustness wart — note, don't file alone |
| Unknown fields ignored, no effect, no reflection | Mass assignment inert — close |

Never file "the parser accepted a weird input" — file "the
parser's weird acceptance changed the committed value / crossed
the boundary", with the two reads as evidence.

## Reporting

Follow `bounty-report-triage`. Evidence format that works: a small
table of *sent* vs *bound* per probe (the differential is visible
at a glance), the mechanism evidence (the fractional-rejection
that pins float64), and the honest severity cap (echo visibility,
own-params-only) stated before triage raises it.
