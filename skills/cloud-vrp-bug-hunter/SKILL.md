---
name: cloud-vrp-bug-hunter
description: Use when hunting cloud bug bounties (Google Cloud VRP, AWS/Microsoft cloud scope) or assessing our own cloud project for bounty-grade flaws: IAM privilege-escalation paths, public/misconfigured resources, metadata-service SSRF chains, exposed storage, over-trusted workload identity. GCP first, AWS second, framed strictly for cloud VRP rules of engagement (own projects/accounts only, prove in our own tenant). Trigger on "cloud bounty", "Cloud VRP", "IAM privilege escalation", "GCP", "AWS security", "metadata SSRF", "public bucket", "service account".
---

# Cloud VRP Bug Hunting (GCP + AWS, own-tenant proof only)

Methodology cherry-picked and rewritten in our own words from the sources
statically audited on 2026-11-12 (see `~/workspace/custom-skills/ADOPTIONS.md`,
Round 2): Rhino Security Labs' AWS and GCP IAM privilege-escalation method
lists (BSD-3-Clause), Datadog's pathfinding.cloud path library (Apache-2.0),
and the Hacking the Cloud encyclopedia used as a web reference. **Text only —
no exploit scripts, scanners, frameworks, or lab deployers from any source
were installed or run.** (Rhino's GCP repo ships exploit scripts and a
scanner; only its permission taxonomy was read. Pacu/CloudGoat/Stratus are
named below as rejected tooling, not as kit.)

Deepened 2026-11-14 (Round 4) from the vendors' own documentation, read
first-hand: Google Cloud's service-account impersonation and short-lived
credentials docs, the Compute Engine metadata docs, AWS's EC2
instance-metadata (IMDS) docs, and Google's Cloud VRP rules/announcements.
Vendor-documented behavior is labeled as such below; researcher-catalogued
escalation paths (Rhino, pathfinding.cloud) remain *method*, never
platform fact.

This skill is about flaws in **our own cloud projects** and in **cloud
platform behavior itself** (the Cloud VRP model: vulnerabilities in Google's
or Amazon's products, demonstrated inside an attacker-tenant we own). A
customer's misconfigured tenant is *their* finding to fix, not a platform
bounty — the payable chain is always: something the *platform* lets our
low-privilege principal in our own project do that its own permission model
says it should not.

## Rules of engagement (non-negotiable)

1. **Own projects/accounts only — absolute.** Every principal, bucket, VM,
   and service account in a test is created by us, in a project/account we
   own, labeled as test resources. Never enumerate, probe, or touch another
   tenant's resources; public-resource *discovery* against strangers is out
   of scope for this skill entirely.
2. **Cloud VRP rules first.** Google Cloud VRP / AWS security reporting have
   their own scope and safe-harbor terms (e.g. testing against your own
   projects, no disruption, no accessing other customers' data, stop and
   report on accidental exposure). Read them per engagement; they outrank
   every technique below.
3. **Prove the path, don't walk the whole road.** An escalation is proven
   when our low-priv principal performs the *one* permission call the model
   forbids it (setIamPolicy on our own project, minting a token for our own
   high-priv SA). Stop there — do not then use the elevated access to roam.
   Clean up test principals and bindings after every proof.
4. **Cost and blast-radius discipline.** Prefer IAM/API-level proofs that
   create nothing billable; any compute created for a proof is in our own
   project, minimal, and destroyed in the same session.

## Workflow

### 1. Recon: the tenant we own

- [ ] Program: which cloud VRP, its in-scope products, its safe-harbor text,
      whether misconfiguration-of-own-tenant findings qualify (usually they
      do **not** — only platform flaws do; keep this distinction in front of
      every candidate)
- [ ] Build the test tenant: project/account A (attacker home) with a
      deliberately low-privilege principal `lowpriv`, a high-privilege
      service account `crown` holding a canary secret, and canary resources
      (a private bucket with a canary object, a private VM) — all ours
- [ ] Permission inventory of `lowpriv`: effective permissions after group
      membership, folder/org inheritance, and role bindings — the *gap*
      between intended and effective is the hunting ground
- [ ] Duplicate map: the cloud vendor's published fixes / security bulletins
      for the same IAM/metadata behavior

### 2. Harness (two-principal, one tenant)

| Actor | Expected |
|---|---|
| `lowpriv` on its own resources | success |
| `lowpriv` attempting the escalation call (grant/impersonate/deploy-as `crown`) | denied |
| `crown` on the canary | success (control) |
| Anonymous on the canary resource | denied |

The finding is the middle row succeeding — inside our tenant, with our
canaries. This mirrors the web2 two-account matrix, one layer down.

### 3. Bug-class playbooks

**The escalation method — enumerate → graph → prove one hop.** The
playbooks below are path *libraries*; this is the order to work them in.
(1) *Enumerate effective permissions, not granted ones:* what `lowpriv`
can actually do after group membership, folder/org inheritance, GCP deny
policies, AWS SCPs and permission boundaries, and IAM conditions are all
applied. The vendors' own analyzers (GCP Policy Analyzer / Policy
Troubleshooter, AWS IAM Access Analyzer / policy simulation) run fine
inside our tenant as enumeration aids — their output is a map, never a
finding. (2) *Graph it:* nodes are principals and resources; edges are
single permissions that change identity or write policy — token minting,
actAs + deploy, policy write, code/config update on something already
running privileged. A path is live only if *every* edge's conditions hold
simultaneously; record, per the pathfinding.cloud discipline, the exact
permission set plus the one condition that closes the path. (3) *Prove
exactly one hop:* prefer paths whose proof is the harness's single
forbidden call. Sort every candidate into three kinds before touching it:
documented escalation (the grant includes this power by design — kill
signal), intended-but-undocumented composition (grey; pays only with
vendor language on our side), and enforcement gap (the platform checks
the wrong principal, resource, or condition — the payable kind). Only
the third kind is hunted aggressively; the second is written up only
when the docs' own invariant language supports it.

**IAM privilege escalation — GCP.** Work the permission families, checking
each against `lowpriv`'s effective set (the Rhino taxonomy, reframed as
audit questions): (a) *Binding editors* — any `*.setIamPolicy` (project,
folder, resource-level) reachable by `lowpriv`; (b) *Impersonation* —
`iam.serviceAccountTokenCreator`, `iam.serviceAccounts.signBlob/signJwt`,
`implicitDelegation`, `iam.serviceAccountKeys.create` on `crown`; (c) *actAs
+ deploy* — create/deploy permissions (compute instances, Cloud Functions,
Cloud Run, Cloud Build, Scheduler) combined with the right to run as a
higher SA; (d) *Role/policy editors* — `iam.roles.update`,
`orgpolicy.policy.set`; (e) *Credential side-doors* — `storage.hmacKeys.create`,
`serviceusage.apiKeys.create/list`. *Verify:* one call from the harness's
middle row, then immediately revert the binding/key.

**Token-minting surfaces — GCP, up close** (vendor-documented mechanics,
from Google's impersonation docs). Impersonation runs through the Service
Account Credentials API, and each verb is its own check on the SA
resource: `generateAccessToken` (needs `iam.serviceAccounts.getAccessToken`),
`generateIdToken`, `signBlob` / `signJwt` (signing as the SA — a token
need never exist for this to be crown-equivalent). Three documented
behaviors define the test surface. (a) *Delegation chains:*
`generateAccessToken` accepts a `delegates[]` chain in which each link
must hold Token Creator on the next — a chain that skips one link's
check is an enforcement gap by the docs' own construction. (b)
*Self-impersonation is prohibited by the platform* (using an SA's
short-lived credential to mint a fresh token for the same SA fails with
`FAILED_PRECONDITION`; Google documents this as deliberate, to stop
indefinite refresh of stolen tokens) — it belongs in the duplicate
corpus as *already-closed*, and any route around it in our lab is a
documented-invariant violation, the strongest report shape this skill
produces. (c) *Audit asymmetry is by design:* impersonation logs both
identities, but key-based auth and attached-SA workloads log only the
SA (Google's own docs flag the resulting non-repudiation risk) — so the
log shape is never the finding; a `lowpriv` route to *create* keys or
to run code as `crown` is. Downscoping (Credential Access Boundaries on
minted tokens) is the documented limiter: a minted token that ignores
its boundary is a gap; one that honors it is the control row.

**IAM privilege escalation — AWS.** The five pathfinding.cloud categories
as the search order: Self-Escalation (policy version create/set-default,
inline policy put, attach-policy family, group add, login-profile/access-key
creation on others), Principal Access, New PassRole (PassRole + any
create-service surface: Lambda, EC2, Glue, CloudFormation, ECS…), Existing
PassRole (update the code/config of something already running as `crown`),
Credential Access (read secrets/env/snapshots that carry credentials).
Prerequisites matter — pathfinding.cloud's per-path prerequisite notes are
the model: record exactly which permission set + condition made the path
live, and which single condition closes it.

**Role assumption and token minting — AWS.** Google's own docs name
`sts:AssumeRole` as the AWS analogue of impersonation, and the trust
policy is the check that matters. Work it as composition questions, all
inside our account: a trust naming the *account* (rather than a specific
principal) composes with any in-account principal holding `sts:AssumeRole`
— by design, but the pair is where real tenants bleed; a trust with
`Principal: "*"` gated only by a condition key (`aws:PrincipalOrgID`,
ExternalId) stands or falls on that one condition's evaluation;
`AssumeRoleWithWebIdentity` moves the check to the OIDC token's
`aud`/`sub` claims against the provider's condition keys — the same
attribute-pinning questions as the federation playbook below, one API
over. Role chaining re-checks trust at every hop (chained sessions are
duration-capped by the platform), so a chain proof names each hop's
trust separately. And `iam:PassRole` is a resource-scoped check (role
ARN + `iam:PassedToService` condition): New-PassRole paths die when the
role resource is properly scoped, which is exactly the closing condition
to record per path.

**Workload identity / federation abuse.** In our tenant: OIDC federation
pools (GitHub Actions etc.) with loose attribute conditions (wildcard repo/
org, missing audience/subject pinning) that let an outside identity mint our
SA's tokens; metadata-derived identity on our own workloads; confused-deputy
trusts (a service that will act on an arbitrary caller's behalf with its own
elevated SA). *Verify:* a token actually issued to the unintended principal,
used once against the canary.
*Where the check lives (vendor-documented):* in GCP Workload Identity
Federation the gate is the pool's *attribute condition* (a CEL expression
over the external token's claims) plus the attribute mapping that decides
which claims the condition even sees — test the pair, since a strict
condition over a loosely-mapped attribute is decorative; impersonation
through federation additionally requires the Workload Identity User role
on the target SA, a second check to test separately. In AWS the same
questions live on the identity provider's condition keys
(`<provider>:sub`, `<provider>:aud`) in the role trust. On both
platforms the research question is identical: which claim, from an
identity provider the tenant does not control, does the condition
actually pin — repository, branch, environment, audience — and which
claims can the outside identity choose for itself?

**Metadata service chains.** From our own workload only: SSRF in our own
app (or a platform feature) reaching the instance metadata endpoint;
metadata responses carrying SA tokens broader than the workload needs;
metadata reachable from containers/serverless runtimes that were assumed
isolated. The platform finding shape: a *Google/AWS product's own feature*
that can be induced to fetch the metadata URL — not our own app's SSRF
(that's a web2 finding). *Protection reality, per platform* (vendor docs;
know exactly which gate you are testing, because both gates stop naive
SSRF and neither is authentication):
- **GCE:** every metadata request must carry the `Metadata-Flavor: Google`
  header; without it the server denies the request (documented). The
  header proves *intent*, not identity — any fetching feature that lets
  the caller set one header, or that copies inbound headers through,
  collapses the gate. The token endpoint serves the attached SA's OAuth
  token; legacy access scopes bound that token on paper, but the SA's IAM
  bindings are the real boundary — a token broader than the workload's
  job is a scoping observation until a platform feature hands it out.
- **AWS IMDS:** IMDSv2 is a session protocol — a `PUT` returns a token
  (TTL up to 6 hours, valid only on that instance) that later `GET`s
  must carry; with `httpTokens=required`, tokenless requests get 401.
  Two settings decide the whole surface: `optional` vs `required`, and
  the *hop limit* on token responses (the account-level default sets it
  to 2) — at ≥2, a container behind the host's network namespace can
  spend the host's role credentials, which is why the container question
  is a hop-limit question. A tenant leaving IMDSv1 `optional` is a
  tenant setting, not a platform flaw; the platform angle is a product
  whose *own* feature defaults to token-optional, proxies the `PUT`, or
  forwards headers into the metadata path.
- Method consequence: hunt fetching features by *capability* (can it
  issue a PUT? set a header? follow a redirect to 169.254.169.254?), not
  by URL reachability alone — reachability behind either gate proves
  nothing.

**Storage and resource exposure — platform angle.** Public-by-default
behaviors, signed-URL scope creep (a URL minted for one object usable for
others / longer than intended / surviving revocation), snapshot/share
permissions crossing project boundaries, log/marketplace/registry surfaces
where our private resource becomes enumerable. Anonymous row of the harness
is the test. (A bucket *we* set public is a misconfiguration, not a bounty;
a bucket the platform exposes despite our private setting is.)
*Confusion families — ask which layer actually decides, then test the
documented precedence in our tenant:* GCP — object ACLs vs bucket IAM
(uniform bucket-level access disables ACL evaluation entirely, so an
ACL that *looks* permissive under UBLA is inert, and one that looks
inert pre-UBLA is live), public access prevention (enforced vs merely
inherited from the org), and V4 signed URLs (a bearer capability minted
by a signer SA: test whether the platform's revocation story — removing
the signer's access — actually kills a URL minted for a longer window
than intended). AWS — four layers can each grant public access (bucket
policy, bucket ACL, object ACL, and S3 Block Public Access at account
*and* bucket level), and the effective answer is their combination, not
whichever layer the console happens to display; presigned URLs ride the
signer's permissions, so signer-side changes are the revocation test.
The candidate shape is always the same: layers set in our tenant to
contradict each other, anonymous row as the judge, and a deviation from
the *documented* precedence as the finding — a layer behaving exactly
as documented is the control, however ugly it looks.

**Cross-project / cross-account boundary.** Shared VPC, folder/org policy
inheritance, and service-agent accounts: does a principal in project A gain
any path into project B's resources through platform-managed service agents
or default bindings the platform creates? Verify with two projects we own.

**Platform defaults — when the configuration IS the platform's.**
Configuration written by *us* is a hardening note; configuration written
by the *platform* is platform behavior, and the one place "configuration
is the finding" survives triage. In a fresh project/account we own,
inventory what the platform created before we touched anything:
platform-created service accounts and service agents and the roles they
arrive holding, default bindings granted automatically at project
creation, default networks and firewall rules, product features that
default to the permissive metadata/storage settings above. The test is
mechanical: in the untouched tenant, can `lowpriv` (or the anonymous
row, where the default faces outward) reach anything the vendor's own
best-practice docs say a fresh tenant should not expose? Google's docs
themselves flag the classic shapes (SA keys and code execution on
privileged resources as escalation/non-repudiation risks) — a default
that contradicts the vendor's own guidance, proven in a tenant we never
reconfigured, is the report; the same state reached after our own
choices is not.

### 4. Evidence and report

- The exact permission set of `lowpriv` (policy export), the single API call
  that succeeded, and the before/after binding state — all inside our tenant
- The platform invariant stated in the vendor's own docs language ("a
  principal without X must not be able to Y"), then the deviation
- Cleanup confirmation: test bindings/keys/resources removed
- Severity in cloud-VRP terms: platform flaw vs tenant misconfiguration
  stated honestly up front; cross-tenant impact claimed only if the proof
  design actually crosses a boundary we own on both sides
- **Frame the report as a privilege-escalation delta.** Google's Cloud
  VRP grid prices the gap between starting and ending access (its
  severity rows run from cross-tenant/no-permissions down to
  single-service escalation, multiplied by product tier) — so state the
  start (exact role and scope of `lowpriv`) and the end (the one
  capability proven) in the report's first lines, not its appendix. The
  top *Root-in-Cloud* tier (announced Oct 2026, up to $250K) is the one
  sanctioned exception to in-tenant proof design: it asks for admin
  control of *arbitrary* tenants with no prior access, and Google
  provides a designated service account as a cryptographic proof-of-root
  target precisely so nobody tests against real customers. If a
  candidate ever looks Root-in-Cloud-shaped, stop and design the proof
  around that mechanism and the rules page — never around a stranger's
  project, and per the program's own terms, execution inside Google's
  production infrastructure means halt immediately.
- **Submission is the user's action** — deliver paste-ready text (house rule)

## Kill signals

- The "escalation" uses a permission that *is* the documented grant for
  that action (e.g. an admin-equivalent role being admin) → by-design
- Only works because we misconfigured our own tenant in a way the platform
  documents as dangerous → misconfiguration, not a platform finding; write
  it up as a hardening note, not a report
- Requires a victim tenant to have made a specific mistake we cannot
  demonstrate inside our own two projects → speculative, kill
- Same behavior already in the vendor's security bulletins → duplicate

## References

- Rhino AWS methods — https://github.com/RhinoSecurityLabs/AWS-IAM-Privilege-Escalation
- Rhino GCP methods — https://github.com/RhinoSecurityLabs/GCP-IAM-Privilege-Escalation
  (method list only — its `ExploitScripts/` and `PrivEscScanner/` were
  **not** adopted or run)
- Pathfinding.cloud — https://github.com/DataDog/pathfinding.cloud
  (per-path prerequisites; the model for verification notes)
- Hacking the Cloud (web reference) — https://hackingthe.cloud
- Google Cloud — Service account impersonation (vendor docs, Round 4) —
  https://docs.cloud.google.com/iam/docs/service-account-impersonation
- Google Cloud — Create short-lived credentials for a service account —
  https://cloud.google.com/iam/docs/creating-short-lived-service-account-credentials
- Google Cloud — View and query VM metadata (the `Metadata-Flavor`
  requirement) — https://docs.cloud.google.com/compute/docs/metadata/querying-metadata
- AWS — Use the Instance Metadata Service (IMDSv2 mechanics) —
  https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html
- AWS — Configure instance metadata options for new instances (account
  defaults, hop limit, enforcement) —
  https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-IMDS-new-instances.html
- Google Cloud VRP rules (grid, tiers, proof-of-root terms) —
  https://bughunters.google.com/about/rules/google-friends/cloud-vulnerability-reward-program-rules
- Rejected tooling, named for the record: Pacu, CloudGoat, Stratus Red Team
  (see ADOPTIONS.md Round 2) — frameworks/labs, not methodology sources

## Field lessons (Nov 2026)

Hard rules earned on live passes (Google Cloud VRP own-tenant lab, Safe,
1inch); they outrank the playbooks above wherever they overlap.

- [ ] **Corpus first, probes second.** Build the fixed-bug corpus before the
      first probe: vendor security bulletins, published audits, disclosed
      reports, documented-behavior notes. A candidate matching the corpus
      is **dead on arrival**. Precedent (Safe C1, 13 Nov 2026): a real,
      PoC-proven bug rejected unpaid as a *documented limitation*. Cloud
      twin: owner-role mutations on org-less projects returning `SOLO_*`
      validation errors instead of 403s looked like an enforcement gap —
      the writes never landed and the behavior was the documented solo-
      project invitation path (Cloud VRP probe batches 2–3). Error-shape
      anomalies are observations until a forbidden write actually lands.
- [ ] **Quote the AI-report policy verbatim in the prepass.** Blanket ban
      (1inch: *"AI-generated reports will not be considered"*; BNB Chain
      §4.3) vs accuracy-only (Patchstack §6.7 sanctions only *incorrect*
      AI-generated assumptions). Cloud VRP programs carry their own report
      terms — record the clause per program, never assume.
- [ ] **Verify end-to-end in our own tenant with raw evidence.** The proof
      standard is the harness's middle row: the forbidden call succeeds
      *and* the post-state read-back shows it (policy etag/binding actually
      changed). A scary response with unchanged state is an observation,
      recorded and never dressed up — accuracy is money (Patchstack cuts
      the monthly bounty 1:1 by rejection rate; every program remembers a
      noisy reporter).
- [ ] **Timestamp every candidate at discovery** (Asia/Jakarta, in the
      probe log, immediately). Strict clocks exist (1inch: report within
      **24 hours of discovery**) — and in cloud work the timestamp also
      pins the exact policy state the proof ran against.
- [ ] **Re-verify the platform's current enforcement, not last year's
      map.** Outside maps missed fresh 2026 audits three passes running
      (Safe). Cloud enforcement changes silently between console/API
      versions: re-run the baseline harness (low-priv principal, one
      forbidden call per plane) at the start of every pass instead of
      trusting an older probe log — the 12 Nov baseline is a historical
      record, not a standing fact.

## External Kubernetes surface (added 2026-11-18)

Different posture from the own-tenant work above: this section is for
k8s endpoints exposed on an in-scope external asset (a program that
scopes the host, or a cloud asset the program owns). The proof standard
is unchanged — state change or data read, never a status code.

Confirmation gate: impact proof is the artifact — literal `id` output
(exec), decoded Secret bytes (redacted in the report), the NODE's
hostname distinct from the container's (escape). Blind hops need an OOB
interaction; a delayed response or echoed URL is not proof. Never exec
production workloads beyond one non-destructive `id`; prefer a test
namespace/pod where you have create rights.

- **Fingerprint:** `GET :6443/version` (`gitVersion` — gates the CVE
  list; anonymous on most clusters), `/api`, `/healthz`. Ports:
  6443/8443 API, 10250/10255/10256 kubelet, 2379/2380 etcd, 44134
  Tiller, 8443 dashboard, 9090/9100 monitoring.
- **API server anonymous/low-priv:** `POST /apis/authentication.k8s.io/
  v1/selfsubjectreviews` (anonymous shows `system:anonymous`), then the
  only honest privilege check: SelfSubjectRulesReview per namespace, and
  SelfSubjectAccessReview for `create` on `secrets`, `pods`,
  `nodes/proxy`, `pods/exec`. Classic misconfig: `system:anonymous` /
  `system:unauthenticated` bound to cluster-admin. FP killer: anonymous
  200 on `/api/v1/namespaces` with RBAC-filtered `items: []` is common
  and low-impact — not admin. Only if allowed: `GET /api/v1/secrets`,
  count items, decode ONE value, redact.
- **Kubelet 10250 (HTTPS) = exec surface:** `GET /pods` enumerates
  namespace/pod/container (often anonymous). Primitive A `/run`:
  `POST /run/$NS/$POD/$CTR -d "cmd=id"` returns output directly.
  Primitive B `/exec` is a SPDY/WebSocket stream — a plain POST returns
  302 to `/cri/exec/<token>`; "no body on POST" ≠ patched (use
  `kubeletctl` or a websocat client). **10255 (HTTP) is read-only**
  (`/pods /stats /metrics`) — info disclosure only, never report as RCE.
- **`nodes/proxy`:** any token (even a low-priv pod SA) granted
  `nodes/proxy` gets `POST :6443/api/v1/nodes/$NODE/proxy/run/...` =
  node-wide RCE that bypasses 10250 firewalling.
- **etcd 2379 unauth:** v3 gateway `POST /v3/kv/range` (base64 keys:
  `Lw==` = `/`, `L3JlZ2lzdHJ5L3NlY3JldHM=` = `/registry/secrets`); v2
  `GET /v2/keys/?recursive=true`. Secrets are plaintext unless
  EncryptionConfiguration is set — claim plaintext only with decoded
  bytes shown. A 200 from peer port 2380 or a TLS error is NOT unauth
  access. Replay a recovered SA token against the API server to confirm
  its grants before claiming impact.
- **SA token discipline:** decode the JWT first — `aud` must match the
  API server (a `["vault"]`-audience token authenticates nowhere),
  `exp` ~1h rotation, token dies with its pod. Then
  SelfSubjectRulesReview WITH the token, then one real read.
- **docker.sock / escapes:** reachable via SSRF/LFI/host RCE —
  `curl --unix-socket /var/run/docker.sock http://localhost/v1.41/info`;
  escape proof = create a privileged container binding `/:/host` and
  read the NODE's `/host/etc/hostname`. Version-gated: CVE-2024-21626
  runc ≤ 1.1.11 (leaked host FD), CVE-2019-5736 (very old), CVE-2022-0492
  (cgroups v1 release_agent — check caps first).
- **IngressNightmare (CVE-2025-1974 family):** ingress-nginx admission
  controller :8443 reachable → crafted AdmissionReview injects NGINX
  config → RCE in the controller pod (powerful SA). Vulnerable
  <1.11.5 / <1.12.1; fingerprint the controller version first.
- **Dashboard 8443:** an HTML shell 200 is just a login page (FP).
  Token-less access is proven only by real resource JSON at
  `/api/v1/secret/default`, `/api/v1/pod/default`, `/api/v1/namespace`.
  Helm 2/Tiller gRPC 44134 answering `helm ls` = install/delete as
  Tiller's SA (historically no auth).
- **Named CVEs (fingerprint first; version match is a lead, PoC output
  is proof):** CVE-2018-1002105 API-server proxy upgrade (< v1.10.11 /
  1.11.5 / 1.12.3) → cluster-admin; CVE-2020-8558 kube-proxy loopback
  reachability; CVE-2022-3294 apiserver node-address validation →
  proxy-to-internal SSRF.
- Severity: Critical — anon→confirmed Secret read, kubelet/nodes-proxy
  RCE, etcd dump, docker.sock/runc escape, CVE-2018-1002105. High —
  dashboard token-less data access, exposed Tiller. Medium — read-only
  kubelet, anonymous /version + /pods disclosure.

*Source: distilled 2026-11-18 from the public Claude-BugHunter bundle
(elementalsouls, MIT), rewritten in house method. Unverified against a
live target at adoption.*
