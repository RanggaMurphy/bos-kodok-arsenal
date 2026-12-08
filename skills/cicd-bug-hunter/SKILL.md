---
name: cicd-bug-hunter
description: Use when hunting CI/CD pipeline bug bounties or auditing workflow configuration in authorized scope: GitHub Actions script injection via untrusted contexts in run steps, pull_request_target / workflow_run trust-boundary flaws, secret exfiltration paths, self-hosted runner poisoning and persistence, OIDC cloud-trust abuse (id-token over-broad subjects), actions/cache poisoning, and third-party action supply-chain risk (unpinned refs). Scope discipline is the core of this skill: CI surfaces are usually OUT of bounty scope unless a program explicitly includes them. Trigger on "CI/CD", "GitHub Actions", "workflow injection", "pull_request_target", "runner poisoning", "OIDC abuse", "pipeline", "cicd", "pwn request", "poisoned pipeline", "PPE".
---

# CI/CD Pipeline Bug Hunting

Domain confirmed against cybermukesh/Agentic-Bug-Hunter `cicd-security`
(index verified 2026-11-14; see `~/workspace/custom-skills/ADOPTIONS.md`);
methodology written in our own words from established public research
(GitHub Security Lab, Boost Security, Praetorian, Bishop Fox writing on
Actions abuse). This library previously had ZERO CI/CD coverage.
Deepened Round 4 (2026-11-14) from primary sources read first-hand:
GitHub's security-hardening guide, dependency-caching reference and
OIDC reference, GitHub Security Lab's pwn-request research, and
GitLab's runner/token documentation. Vendor-documented behaviour and
researcher-reported behaviour are labelled as such throughout. Several
2025–2026 GitHub platform changes (checkout v7's fork-checkout refusal,
read-only cache tokens for untrusted triggers, the default-branch rule
for `pull_request_target`) change what is still exploitable; dated
lines must be re-verified against current docs before a report relies
on them.

## Scope discipline — read this before anything else

CI/CD flaws are real and pay (GitHub's own program, several OSS-focused
programs, cloud VRPs for the OIDC side), but the default assumption is
HOSTILE to the hunter:

- Most web bounty briefs do NOT include the target's CI. A workflow flaw
  in a random company's public repo, exploited by opening a PR against
  it, is an unauthorized attack on their build infrastructure — not
  research — unless a program's scope covers that repo/workflows.
- Legitimate grounds, in order of safety: (1) programs that explicitly
  list repos/workflows or run OSS-bounty rules; (2) whitebox review of
  PUBLIC workflow YAML, reported to the project without triggering the
  flaw against their runners (a code-review finding — the diff is the
  PoC); (3) your own repos/orgs for hardening and for learning the
  classes in a lab.
- Run `bounty_program_prepass` and quote the scope line that covers CI
  before any live interaction with a workflow (fork, PR, dispatch).

## Class 1 — Script injection via untrusted context in `run:`

The canonical Actions bug: attacker-controlled data interpolated
directly into a shell step.

```yaml
- run: echo "${{ github.event.issue.title }}"
```

Issue/PR titles, branch names, commit messages, comment bodies, review
bodies, head_ref, and PR file paths are attacker-controlled on public
repos. Inside `run:` they are shell. Payload shape is ordinary command
injection; the vulnerable PATTERN is `${{ … }}` inside `run:` instead of
the safe pattern (bind to an `env:` variable, then use the quoted shell
variable). Grep targets in whitebox: `run:` lines containing
`github.event`, `github.head_ref`, `inputs.` from untrusted events.
`sisakulint` / actionlint-style scanning finds candidates; human review
decides exploitability (does an attacker actually control that context
on an event that reaches this job?).

- **The untrusted-context list is suffix-shaped (GitHub-documented).**
  GitHub's hardening guide names the `github` context properties to
  treat as attacker-controlled by their endings: `body`,
  `default_branch`, `email`, `head_ref`, `label`, `message`, `name`,
  `page_name`, `ref`, `title`. Substitution happens BEFORE the shell
  runs — the expression is expanded into the generated script file,
  so quoting inside the `run:` text does not save it
  (`title="${{ … }}"` is still injectable through the quote character).
- **The same flaw lives outside `run:`.** `actions/github-script`
  `script:` blocks (JavaScript injection — the safe pattern is reading
  `process.env`, not interpolation), composite actions that forward
  inputs into their own `run:` steps, and reusable workflows passing
  event data down a level. Follow the data one level into called
  actions/workflows before clearing a workflow.
- **Second-order sinks:** untrusted text a step writes to
  `$GITHUB_ENV` / `$GITHUB_PATH` / `$GITHUB_OUTPUT` is re-consumed by
  later steps as environment — the injection survives the step that
  received it and fires in a step that never touched the event.
- Confirmed shape in the wild (research-reported): the August 2025 Nx
  compromise began as exactly this — a PR-title interpolation in a
  `pull_request_target` workflow — and ended with a stolen npm
  publishing token (GitHub Security Lab, GHSL-2025-111). Class 1 is a
  lint finding only when the job holds nothing; with publish/deploy
  secrets in scope it is the whole report.

## Class 2 — Trust-boundary events: `pull_request_target`, `workflow_run`

- `pull_request_target` runs in the BASE repo's context (secrets
  available, write token by default) on a fork PR trigger. Safe only if
  it never checks out or executes PR code. The fatal combo:
  `pull_request_target` + `actions/checkout` of
  `github.event.pull_request.head.sha` + any build/test step = arbitrary
  code execution WITH secrets and a write-scoped token.
- `workflow_run` chains inherit the same trap: a privileged follow-up
  workflow consuming artefacts or checkouts from an unprivileged run.
- **Trigger matrix — the event name sets the trust context before any
  YAML is read (GitHub-documented):**

  | Trigger | Workflow file from | Secrets | `GITHUB_TOKEN` | Outsider fires it by |
  |---|---|---|---|---|
  | `pull_request` (fork) | the fork's head | none | read-only | opening a PR |
  | `pull_request` (same-repo branch) | the branch | yes | per `permissions:`/defaults | pushing a branch (needs write) |
  | `pull_request_target` | base repo (default branch since Dec 2025) | yes | write by default | opening a fork PR |
  | `workflow_run` | default branch | yes | write by default | making the upstream workflow run |
  | `issue_comment` / `issues` | default branch | yes | write by default | commenting / opening an issue |
  | `workflow_dispatch` / `repository_dispatch` | chosen ref | yes | per `permissions:` | needs write access / a token — not outsider-fired |

  The middle rows are the PPE (poisoned pipeline execution) surface:
  an unauthenticated outsider fires the trigger and the job runs with
  insider trust. `issue_comment` bot-command workflows ("/test",
  "/deploy") are the same class as `pull_request_target` and are
  missed by audits that only grep for the famous trigger.
- **Platform mitigations changed the ground truth in 2025–2026
  (GitHub changelog / Security Lab, research-reported — recheck the
  dates live).** (a) Since December 2025 the `pull_request_target`
  workflow file always comes from the DEFAULT branch — a vulnerable
  workflow removed from `main` no longer lingers exploitable on stale
  release branches (that lingering was the Nx route). (b)
  `actions/checkout` v7 (June 2026; backported to v2–v6 in July 2026)
  REFUSES to check out fork PR code under `pull_request_target` and
  PR-triggered `workflow_run` unless the step sets
  `allow-unsafe-pr-checkout` — the textbook combo now needs that
  opt-out flag, a pre-v7 pin, a manual `git clone`/`fetch` of the fork
  in a `run:` step, or a third-party action doing the fetch.
  (c) `issue_comment` is NOT covered by the checkout refusal.
  (d) From December 2026 GitHub moves to blocking
  `pull_request_target` in public repos unless an event policy allows
  it (evaluate mode began September 2026; not yet enforced at this
  writing). Audit consequence: record the checkout action's version
  and any opt-out flag as part of the finding — a 2024-shaped report
  against a v7-default workflow dies in triage.
- Audit questions: which events reach this workflow, what token
  permissions result, is PR code ever executed in the privileged
  context, are `permissions:` explicitly least-privilege (absence means
  permissive defaults on older settings).

## Class 3 — Secret exfiltration paths

Given code execution in a job (via class 1/2 or a compromised action),
secrets leave through: direct env dump to a log/URL, encoding into
build artefacts, or DNS/HTTP callbacks. For REPORTING, the demonstrated
primitive is "attacker code runs in a context where secrets exist" —
prove with a benign marker (print the LENGTH or a hash of a secret, or
exfiltrate a planted canary secret in a lab fork), never by capturing a
real production secret's value. In whitebox findings, the exfil path is
argued from the workflow file, not executed against the owner.

- **Redaction is not a boundary (GitHub-documented).** Log masking
  matches exact values (plus common encodings) of secrets used in the
  CURRENT job only; transformed output — substring splits, reversal,
  chunked echo — passes through, and GitHub's own guide demonstrates
  the `${SOME_SECRET:0:4}` split as the bypass. Secrets interpolated
  into an expression also persist in the generated script file on the
  runner's disk, and env-passed secrets fall to a plain `printenv`.
  Reporting consequence: "the log would have masked it" is not a
  defence and never downgrades the finding.
- **The `GITHUB_TOKEN` is itself a first-class target.** It expires
  when the job ends, but GitHub documents attackers exfiltrating and
  using it within the job's lifetime; with write scopes it modifies
  repo contents and releases. Every Class 1/2 finding should state
  the token's effective permissions explicitly — they, not the secret
  list, often define the real impact.
- **Blast-radius multiplier:** any user with WRITE access to the repo
  can modify workflow files and thereby read ALL repo secrets
  (GitHub's own warning). A workflow flaw reachable by outsiders is
  the report; the same workflow in a repo with a permissive
  collaborator model is a standing insider exposure. Name which one
  the report is.

## Class 4 — Self-hosted runner poisoning

- Public repos on self-hosted runners: any workflow code execution
  (including an ordinary `pull_request` from a fork, if the runner
  accepts it) runs on the owner's machine/network. Persistence shapes:
  workspace residue between jobs, poisoned tool caches, background
  processes surviving the job, lateral reach into the host network.
- Ephemeral/JIT runners are the mitigation; a PERSISTENT self-hosted
  runner attached to a public repo is the finding.
- In scope terms this is almost always whitebox/lab territory: do not
  demonstrate persistence on someone else's runner outside an explicit
  program.
- **Vendor position (GitHub-documented):** GitHub-hosted runners are
  ephemeral clean VMs with no persistence between jobs; self-hosted
  runners "can be persistently compromised by untrusted code" and
  should *almost never* be used for public repositories. The finding
  is therefore the CONFIGURATION (persistent self-hosted runner +
  public repo + a trigger an outsider can fire) — the persistence
  chain is argued from GitHub's own wording, not demonstrated.
- **Cross-job contamination on a shared machine (GitHub-documented):**
  jobs interact — shared working directories, files one job writes
  that a later job processes, Docker-socket access to sibling job
  containers. In a multi-job workflow the least-privileged job is a
  stepping stone to the privileged one; trace job-to-job paths, not
  just trigger-to-job.
- **GitLab's model is the same physics with different names
  (GitLab-documented).** *Protected* runners only pick jobs from
  protected branches/tags; *shared* runners execute any project's
  jobs, and GitLab warns that with some executors anyone who can run
  a job on a runner can read its filesystem, other tenants' code and
  the runner's own token. That token (it lives in `config.toml` on
  the host) clones the runner — a rogue clone then intercepts jobs
  and harvests the secret variables they receive; a leaked project
  registration token mints new rogue runners directly. GitLab audit
  questions: executor type (shell = host-level trust for every job),
  protected or not, shared/group/project scope, and whether fork MR
  pipelines can reach the runner at all.

## Class 5 — OIDC cloud-trust abuse

`id-token: write` lets a job mint a JWT for AWS/GCP/Azure federation.
The flaw is in the TRUST POLICY, not the workflow alone:

- Subject claims pinned too broadly (`repo:ORG/*`, missing environment/
  branch/ref conditions) → any workflow (or any fork-triggered job, via
  class 2) in the org can assume the cloud role.
- Audience not validated; environment protection rules absent on
  production roles.
- Finding shape: quote the workflow's `id-token` grant + the role's
  trust conditions (from public config, leaked docs, or the cloud side
  in a VRP lab) and show the weakest job that can reach the role.
- **What "too broad" concretely looks like (GitHub OIDC reference).**
  The `sub` claim is a concatenation — `repo:ORG/REPO:ref:refs/heads/BRANCH`,
  `repo:ORG/REPO:ref:refs/tags/TAG`, `repo:ORG/REPO:pull_request`,
  `repo:ORG/REPO:environment:NAME` — and `aud` defaults to the
  repository owner's URL unless a step requests a custom audience.
  GitHub requires the cloud side to define AT LEAST ONE condition on
  the token. The failure modes: trusting a prefix (`repo:ORG/*`,
  `repo:ORG/REPO:*`) so any branch, tag or PR job in scope assumes
  the role; no `aud` condition at all; a `pull_request` subject
  trusted for a production role (reachability then reduces to: does
  any PR-triggerable job hold `id-token: write` — the Class 2
  intersection). The strong form to measure against: subject pinned
  to one repo + one ref or environment, ideally also
  `job_workflow_ref` so a single workflow file qualifies.
- **GitLab equivalent:** jobs declare `id_tokens:` with an explicit
  `aud` per token; the JWT carries project path, ref and environment
  claims. Same audit — a cloud trust policy keyed only on project
  lets ANY branch pipeline in that project (including MR pipelines
  an author fully controls) present a valid token. Compensating
  controls to check on the GitLab side: protected branches/tags,
  protected environments, and variables marked *protected* (exposed
  only to pipelines on protected refs), because the `.gitlab-ci.yml`
  controls themselves are editable on the branch that runs them.

## Class 6 — Cache and artefact poisoning

- **Cache poisoning — the conditions are narrower than the folklore
  (GitHub caching reference).** Documented scope rules: a run restores
  caches from its own branch + the default branch (+ the base branch
  for PR runs); entries are immutable per key; and a cache CREATED by
  a `pull_request` run is scoped to the merge ref
  (`refs/pull/N/merge`) — restorable only by re-runs of that same PR,
  never by base-branch jobs. A plain fork PR therefore cannot poison
  main's cache, and reports claiming it can will die in triage. The
  paths that DO cross trust levels: (1) historically, privileged
  triggers resolving to the default branch (`pull_request_target`,
  `workflow_run`, `issue_comment`) could SAVE default-branch-scope
  caches from attacker-influenced runs — closed in June 2026 when
  GitHub began issuing read-only cache tokens to untrusted triggers
  (per the caching reference, only `push`, `workflow_dispatch`,
  `repository_dispatch`, `delete`, `registry_package`, `page_build`
  and `schedule` may now create default-branch caches); an explicit
  `cache-mode: write` declared on a low-trust trigger re-opens the
  path — grep for it. (2) A contributor with branch access (or a
  compromised maintainer token) poisons a branch cache that release
  jobs on that branch later restore. (3) `restore-keys` prefix
  matching pulls an attacker-influenced entry into a job that
  expected an exact key. Separately: GitHub warns that cache contents
  are unverified and readable by anyone who can open a PR — secrets
  stored in cache paths are a finding by themselves.
- **Artefact poisoning is the wider door.** `workflow_run` follow-ups
  routinely download artefacts from the unprivileged run
  (download-artifact by run id) inside the privileged context.
  Artefact-as-data (read a coverage number, post a comment) is the
  intended pattern; artefact-as-code — executing the built binary,
  applying an extracted plan or bundle, unzipping into a directory
  later steps run from — re-imports fork code into the privileged job
  with extra steps. Release artefacts built from unprivileged
  triggers but published by privileged ones are the same gap at the
  end of the chain: which trigger's code actually produced the
  shipped bytes?
- Third-party actions referenced by mutable tag (`@v4`, `@main`) instead
  of full-length commit SHA: a compromised action repo silently
  re-tools every consumer — GitHub's wording is that SHA pinning is
  "the only way to use an action as an immutable release." The same
  applies to CALLED (reusable) workflows, which run with the caller's
  token and, under `secrets: inherit`, the caller's secrets. Pinning
  to SHA is the remediation line; unpinned + secrets in the job = the
  reportable combination.

## Hunting workflow (whitebox-first)

1. Prepass: confirm CI is in scope; note the interaction ceiling
   (review-only vs fork/PR allowed).
2. Inventory: `.github/workflows/*.yml` across in-scope repos; rank by
   trigger privilege (pull_request_target/workflow_run/dispatch >
   pull_request > push).
3. Grep pass: `${{` inside `run:` and inside `github-script`
   `script:` blocks; `pull_request_target` / `issue_comment` /
   `workflow_run` + checkout of head SHA — recording the checkout
   action's VERSION and any `allow-unsafe-pr-checkout` opt-out
   (Class 2's platform state decides exploitability); missing
   `permissions:`; `id-token: write`; self-hosted runner labels on
   public repos; unpinned action refs; `cache-mode: write` on
   low-trust triggers; `secrets: inherit` into third-party reusable
   workflows; artefacts downloaded from upstream runs and then
   executed or applied.
4. For each candidate, trace the trust path on paper: who controls the
   input → which job executes it → what token/secrets/runner does that
   job hold → what the attacker walks away with. No complete path, no
   finding (same wrong-party-gains rule as everywhere in this library).
5. Report via `bounty-report-triage`: the workflow file + line is the
   evidence; the demonstrated-vs-argued split must be explicit —
   whitebox-argued impact is scored as such, never dressed as executed.

## What does NOT pay

- Unpinned actions ALONE with no secrets/privilege in the job
  (hardening note).
- `pull_request_target` used correctly (no PR-code checkout/execution) —
  the event name is not a finding.
- Missing `permissions:` on a repo whose org defaults are already
  read-only (check the default before claiming).
- Theoretical runner risk on private repos with no attacker path to a
  trigger.
- A `pull_request_target` + fork-checkout pattern on
  `actions/checkout` v7+ with no opt-out flag and no manual fetch —
  the platform refuses the checkout (the 2026 triage-killer; check
  the pinned version before writing anything up).
- A fork PR "poisoning" a cache it can only write in its own
  merge-ref scope — documented isolation, not a finding.
- `id-token: write` in a workflow whose cloud trust policy pins exact
  repo + ref/environment subjects — the grant alone is not the flaw;
  the trust policy is.
