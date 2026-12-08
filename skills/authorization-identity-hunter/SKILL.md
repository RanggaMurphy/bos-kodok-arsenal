# Authorization & Identity Hunting — BOLA, BFLA, Tenant Isolation, Claimed vs Trusted Identity

The codified playbook for authorization and identity-boundary hunts:
BOLA/IDOR, function-level authorization (BFLA), broken object
property level authorization, multi-tenant isolation, role /
permission / ownership / delegation mapping, OAuth 2.0 / OIDC / JWT /
session binding flaws, confused deputy, and the gap between the
identity a client claims and the identity a server trusts. This skill
supplies the lane method; `rigorous-hunt-method` governs evidence,
controls, and verdicts throughout. Companion: `identity-sso-bug-hunter`
for the SSO protocol layer.

## 1. Build the matrix before any probing

The actor x object x operation matrix is the hunt plan AND the
coverage record. No probing starts until it exists.

- Actors (enumerate all, use only accounts we own or control):
  account A, account B (same role), account A and B in two different
  organisations/tenants, each distinct role the lab can hold (admin,
  member, read-only, billing-only...), a delegated/invited actor,
  and ANONYMOUS (no session at all).
- Objects: every object class each actor can create or be shown —
  records, files, pools, orders, keys, invites, webhooks, exports.
  Record each object's identifier form (sequential, UUID, slug) and
  who its owner is.
- Operations per object: read, change, delete, execute (run/export/
  download/spend), share (invite, transfer, make-public, add-member).
- One cell per actor x object x operation. Each cell ends in exactly
  one state: ALLOWED-BY-DESIGN, DENIED (with control), ALLOWED-
  IMPROPER (candidate), UNTESTED, or NOT-CREATABLE (no object could
  be produced — the cell is inconclusive, not clean).
- An empty matrix column (an operation never exercised by ANY actor,
  including its owner) means the lane is unfinished, not negative.

## 2. Controls discipline — the verdict lives or dies here

- Every cross-actor test is paired with an owner positive control on
  the SAME object: the owner performs the identical operation and it
  succeeds. No positive control = the cell verdict is INCONCLUSIVE,
  never "blocked" or "clean".
- A denial proves the access control worked on that test only —
  that actor, that object, that operation, that moment. Never
  generalise one denial into "the API enforces authorization".
- Access success is NOT a vulnerability until two things are proven
  separately: (1) the object is private (not public-by-design, not
  shared with the actor through any legitimate path), and (2) the
  access was improper (no role, grant, delegation, or tenancy link
  authorises it). Public-by-design access is a negative result.
- An HTTP 200 proves availability, not correctness of state: after a
  cross-actor change/delete, re-read the object as its owner and
  record the effective state.
- Existence oracles (an endpoint confirms an object exists but
  returns no content) are observations, not findings, when the
  identifier is unguessable. Record them as observations and move on.
- Baselines are recorded before any configuration change; never
  change a role, toggle, or membership mid-lane and keep comparing
  against the old baseline.

## 3. The classes — what to exercise per cell

- BOLA / IDOR: swap the object identifier in read/change/delete/
  execute calls across actors, across roles, and across tenants.
  Try every identifier form the API exposes (path, query, body,
  header) — enforcement often covers one and misses another.
- BFLA: call the function/endpoint as a lower role or a role that
  never sees it in the UI. UI hiding is not authorization; record
  whether the server checks the function-level permission at all.
- Broken object property level authorization: as a non-owner (or a
  limited role), attempt to WRITE properties the actor may only read
  or never see — owner fields, role fields, status/approval fields,
  price/quota fields, tenant fields. Also check responses for
  properties the actor's role should never receive (excess data
  exposure is the read-side twin).
- Multi-tenant isolation: repeat the matrix across the organisation
  boundary, not just the account boundary. Tenant IDs in tokens,
  headers, or subdomains are claims — test whether the server scopes
  every query to the caller's tenant or trusts the supplied one.
- Ownership transfer and sharing: after a share/transfer/invite,
  re-run the previous owner's cells. Stale access after revocation
  or transfer is its own root cause — check it explicitly.

## 4. Identity binding — claimed vs trusted

For every authenticated surface, answer first: where does the server
take the caller's identity FROM, and can the client override it?

- Source of identity: token claims, session cookie, header, body
  field, query parameter. If identity appears in more than one
  place, test which one wins when they disagree (token for A +
  body/header naming B).
- Client-asserted identity fields: userId, orgId, tenantId, email,
  recipient, payout address — any field the client supplies that the
  server acts on without re-deriving it from the session is a
  claimed-identity gap. Prove it by making the server act on a value
  the caller had no right to assert.
- Session binding: is the session bound to anything beyond the
  bearer value (device, IP, tenant, role snapshot)? Does a role or
  membership change take effect on live sessions, or only at next
  login? Record staleness as state, not as a finding, until an
  operation succeeds on the stale grant.
- Token confusion: audience and issuer are checked or not — present
  a token minted for a different audience, a sibling tenant, a test
  environment, or a different client of the same IdP, and record
  whether the resource server validates aud/iss or only signature.
  Algorithm and kid handling belong to `identity-sso-bug-hunter`;
  here the question is which identity the token convinces THIS
  server of.
- Delegation chains: map who may act for whom (API keys acting as
  the account, invited members, support/impersonation features,
  OAuth grants, service accounts). For each link ask where the chain
  is checked: does the delegate's own permission get re-evaluated
  per operation, or does the delegator's authority flow unchecked?
  A key or grant that outlives its intended scope is a chain break.
- Confused deputy: find the component that acts with ITS OWN
  authority on caller-supplied targets (fetchers, importers,
  webhook testers, file processors). The deputy bug is the server
  using its privilege where the caller's would have been denied.
- Recovery flows are identity assertions too: password reset,
  email change, and invite delivery all act on a client-supplied
  recipient, so WHO the artefact (reset link, OTP, invite) is
  delivered to is part of the binding. A recipient value the
  downstream mailer splits or re-parses breaks the binding
  without touching the account model — newline / multi-value
  injection probe set: `api-parser-differential-hunter` probe 10.

## 5. Verdict and reporting discipline

- Verdicts are scoped to the cells actually tested: actor, object,
  operation, tenant — named in the claim, never broadened.
- Tier per the house method: Tier A = cross-actor access or effect
  proven end-to-end with owner control paired and impact shown;
  Tier B = mechanism verified (e.g. server acts on a claimed field)
  but the security decision it changes is not yet demonstrated;
  Tier C = cell closed with evidence (denial + control, or access
  proven public-by-design).
- Save raw requests and responses per cell, not summaries; the
  matrix with its cell states is the coverage proof in the report.
- Identifiers keep their true labels (an organization ID is never
  reported under a "user ID" label); let the program match them.
- Screen the candidate against the program's accepted-types list
  literally (house kill-pattern K1): access-control classes are
  frequently conditioned on the object reached (secrets, PII,
  backups) — a real BOLA to a low-value object can be out of band.

## Worked precedents (house case history)

- NiceHash Lane 1 pools (16 Nov 2026): cross-account GET/DELETE on
  pool objects denied with owner positive controls paired — NEGATIVE
  CLEAN, scoped to pools; orders/exchange stayed inconclusive
  because no object could be created to control against.
- Ticko R-1 (filed 16 Nov 2026): account data of other users
  reachable with NO session at all — the anonymous row of the matrix
  is what found it; never skip the unauthenticated actor.
- Kiteworks KW-FWD-1 (filed 16 Nov 2026, CWE-284): improper access
  control on a forwarding flow — the delegation/share operation was
  the unguarded cell, not the plain read.
- Relay RELAY-3 (filed 16 Nov 2026): the appFees recipient in a
  quote request is client-asserted and never re-validated server-
  side — a claimed-identity gap on a payout field; the server acted
  on an identity it never checked.
