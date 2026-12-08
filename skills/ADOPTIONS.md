# Skill Adoption Ledger

How third-party knowledge enters Bos Kodok's custom skills. House precedent:
every source is **statically audited read-only, never installed or executed**,
and adopted as **rewritten text methodology only** — no code blobs, no
payload files, no third-party scripts. Anything in a source repo that pushes
installers, `curl | bash`, prebuilt binaries, or "run this toolkit" flows is
rejected by default and flagged here.

## Sweep of 2026-11-12 — bug-hunting expansion

Stats are the values shown on each repo's GitHub page on 2026-11-12.

### Adopted (methodology rewritten into the skills named)

| Source | Author / license | Signal | Adopted into | What was taken |
|---|---|---|---|---|
| [OWASP/wstg](https://github.com/OWASP/wstg) | OWASP Foundation / CC BY-SA 4.0 | 10,249★, 1,440 commits, not archived, v5.0 in progress | `web2-api-bug-hunter` | Web test-case taxonomy and scenario structure (WSTG IDs) |
| [OWASP/API-Security](https://github.com/OWASP/API-Security) | OWASP (Erez Yalon, Inon Shkedy et al.) / CC BY-SA 4.0 | 2,396★, 927 commits | `web2-api-bug-hunter` | API Security Top 10 2023 framing (BOLA, BFLA, property-level flaws) |
| [shieldfy/API-Security-Checklist](https://github.com/shieldfy/API-Security-Checklist) | Shieldfy / MIT | 23,351★, 374 commits | `web2-api-bug-hunter` | Auth/OAuth/input-processing checklist points, GraphQL hardening checks (inverted into probes) |
| [KathanP19/HowToHunt](https://github.com/KathanP19/HowToHunt) | Kathan Patel + contributors / GPL-3.0 | 7,385★, 810 commits | `web2-api-bug-hunter` | Practitioner per-class hunting flows (IDOR, race condition, GraphQL, OAuth, JWT, password reset) — rewritten, nothing copied verbatim |
| [foundry-rs/book](https://github.com/foundry-rs/book) | Foundry / Apache-2.0 + MIT | 966★, 1,723 commits, official docs | `evm-fuzzing-economic-attacks` | Stateful/invariant fuzzing methodology (handlers, ghost variables, targeting) |
| [crytic/building-secure-contracts](https://github.com/crytic/building-secure-contracts) | Trail of Bits / AGPL-3.0 | 2,484★, 921 commits | `evm-fuzzing-economic-attacks`, `non-evm-l1-audit` | Program-analysis method (Echidna/Medusa property approach, analyzer-as-lead-generator) and the Not So Smart Contracts class lists for Cosmos/Solana/Substrate/Cairo — methodology only, no text or code reproduced |
| [SunWeb3Sec/DeFiHackLabs](https://github.com/SunWeb3Sec/DeFiHackLabs) | SunWeb3Sec / Apache-2.0 | 6,842★, 4,036 commits | `evm-fuzzing-economic-attacks` | Root-cause taxonomy of public DeFi incidents, distilled into attack families + the invariant that exposes each |
| [OWASP/Go-SCP](https://github.com/OWASP/Go-SCP) | OWASP (orig. Checkmarx research) / CC BY-SA 4.0 | ~5.3k★, versioned releases (v2.5.x) | `non-evm-l1-audit` | Go secure-coding pitfall classes used as audit checks (input validation, error handling, crypto misuse) |
| [ANSSI-FR/rust-guide](https://github.com/ANSSI-FR/rust-guide) | ANSSI (French cybersecurity agency) / Open Licence 2.0 | 664★, 309 commits | `non-evm-l1-audit` | Secure-Rust pitfall classes (panics, arithmetic, unsafe, FFI) reframed as audit checks |

Also used as a **web reference** (no repo): PortSwigger Web Security Academy
(portswigger.net/web-security) for race-condition and access-control depth.

### Reference-only (consulted, not adopted as a text source)

| Source | Why reference-only |
|---|---|
| [coral-xyz/sealevel-attacks](https://github.com/coral-xyz/sealevel-attacks) (668★, 18 commits) | No license stated in the repo and effectively unmaintained since ~2022. Its Solana bug classes were cross-checked against the Trail of Bits material, which is the adopted source; nothing was taken from this repo directly. |
| [swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) (82,610★, MIT) | A payload corpus, not methodology. Canned payload/Intruder files go stale and conflict with the house class-based probing style; the web2 skill names it as a consult-only pointer. Nothing copied. |

### Rejected / flagged in this sweep

- **DeFiHackLabs executable content — REJECTED as tooling.** The repo ships
  runnable Foundry exploit reproductions of real incidents (plus helper
  scripts `test.py`, `add_new_entry.py`). Only its incident *taxonomy* was
  mined, from README/index reading. None of its code was cloned, run, or
  copied into any skill.
- **ANSSI rust-guide build instructions — NOT followed.** Its README tells
  readers to `cargo install mdbook --git …` from a fork plus local plugin
  builds. The guide was read as rendered text online only; no build was
  performed and no binary was installed.
- **OWASP/API-Security Docker setup — ignored.** The repo carries a
  Dockerfile/docker-compose for building its docs site. Irrelevant to text
  adoption; nothing was built or run.
- **Awesome-lists and checklist aggregators — rejected as sources.** Per
  the sweep brief, list repos were treated as pointers at most; every
  adopted item above is the primary material itself.
- **awarexone/Agentic-Bug-Hunter — not re-adopted.** Already processed in
  the 2026-11-11 adoption (text-only into `agentic-bug-hunter-web3`, with
  its binary-downloading parts rejected). This sweep adds nothing from it.

### Standing safety notes

- No repository in this sweep was cloned-and-run; no installer, script, or
  binary from any candidate was executed. Skills contain original prose
  written for Bos Kodok's workflow.
- New binaries were **not** added to the toolchain by this sweep. Where a
  skill names a standard analyzer (Slither-class, gosec-class, clippy,
  cargo audit), it is named as methodology — adoption/installation of any
  such tool remains a separate, separately-audited decision.
- Existing skills' safety rules are unchanged: local-only PoCs, own
  accounts only for web testing, program rules outrank curiosity, and the
  user personally submits every report.

---

## Sweep of 2026-11-12 — Round 2: fields outside web3

Same pipeline as Round 1: static audit read-only, rewritten text
methodology only, nothing installed or executed. Stats are the values
shown on each repo's GitHub page on 2026-11-12.

### Adopted (methodology rewritten into the skills named)

| Source | Author / license | Signal | Adopted into | What was taken |
|---|---|---|---|---|
| [OWASP/mastg](https://github.com/OWASP/mastg) | OWASP Foundation / CC BY-SA 4.0 | 13,333★, 10,754 commits, not archived, v2.0.0 released 2026-06-30 | `mobile-app-bug-hunter` | Testing methodology and test-case structure (MASTG-TEST IDs), Android-first with iOS passes |
| [OWASP/MASVS](https://github.com/OWASP/MASVS) | OWASP Foundation / CC BY-SA 4.0 | 2,481★, 2,854 commits, not archived | `mobile-app-bug-hunter` | Control-area taxonomy (storage, crypto, auth, network, platform, code, resilience) as the checklist skeleton |
| [RhinoSecurityLabs/AWS-IAM-Privilege-Escalation](https://github.com/RhinoSecurityLabs/AWS-IAM-Privilege-Escalation) | Rhino Security Labs (Spencer Gietzen et al.) / BSD-3-Clause | 936★, 7 commits (static canonical list, complete rather than stale) | `cloud-vrp-bug-hunter` | The 28-method AWS escalation taxonomy (required permission → impact), reframed as own-tenant audit questions |
| [RhinoSecurityLabs/GCP-IAM-Privilege-Escalation](https://github.com/RhinoSecurityLabs/GCP-IAM-Privilege-Escalation) | Rhino Security Labs / BSD-3-Clause | 429★, 28 commits | `cloud-vrp-bug-hunter` | The GCP permission-family taxonomy (binding editors, impersonation, actAs+deploy, role editors, credential side-doors) — **method list only; see rejection below** |
| [DataDog/pathfinding.cloud](https://github.com/DataDog/pathfinding.cloud) | Datadog (Seth Art, maintainer) / Apache-2.0 | 162★, 294 commits, created 2025-10, actively maintained | `cloud-vrp-bug-hunter` | 65+ AWS paths in five categories with per-path prerequisites — the model for prerequisite-exact verification notes |
| [xsleaks/wiki](https://github.com/xsleaks/wiki) | XS-Leaks community (launched by Google Security) / Apache-2.0 | 187★, 827 commits (star count understates it — it is the canonical wiki, rendered at xsleaks.dev) | `client-side-browser-bug-hunter` | The inclusion → detectable-difference → oracle leak model and the channel taxonomy (timing, frame counting, error events, redirect counting, cache probing), incl. mitigation checks |
| [OWASP/CheatSheetSeries](https://github.com/OWASP/CheatSheetSeries) | OWASP Foundation / CC BY-SA 4.0 | 34,026★, 2,729 commits, not archived | `identity-sso-bug-hunter`, `client-side-browser-bug-hunter` | The OAuth2, SAML Security, JSON Web Token, Forgot Password, XS-Leaks and CORS cheat sheets — defensive requirements inverted into attack probes |

Also used as **web references** (no repo adoption): PortSwigger Web
Security Academy (portswigger.net/web-security — XSS/DOM, cache deception
and poisoning, request smuggling, OAuth and JWT tracks); Hacking the Cloud
(hackingthe.cloud / GitHub `Hacking-the-Cloud/hackingthe.cloud`, 2,796★,
994 commits — GitHub reports its license as NOASSERTION, so it is cited
as a read-only encyclopedia reference rather than a text-adoption source);
IETF RFC 9700, *OAuth 2.0 Security Best Current Practice* (the standard
the OAuth playbook is checked against).

### Reference-only (consulted, not adopted as a text source)

| Source | Why reference-only |
|---|---|
| [ticarpi/jwt_tool](https://github.com/ticarpi/jwt_tool) (6,818★, GPL-3.0) | It is a toolkit (scanner/forger/cracker with wordlists); per pipeline rules the tool is not adopted or installed. Its GitHub wiki "JWT Attack Playbook" is fair reading and is named as a pointer in the identity skill; the playbook content in the skill was written from the OWASP/RFC sources instead. |
| [RhinoSecurityLabs/cloudgoat](https://github.com/RhinoSecurityLabs/cloudgoat) (3,780★, BSD-3-Clause) | A Terraform "vulnerable by design" lab deployer (`pipx install cloudgoat`) — tooling, and deploying it is exactly the clone-and-run this pipeline forbids. Its scenario catalogue is a useful study syllabus (names only); nothing was deployed. |

### Rejected / flagged in this sweep

- **Rhino GCP repo's executable content — REJECTED as tooling.** Unlike
  its AWS sibling (pure documentation), `GCP-IAM-Privilege-Escalation`
  ships an `ExploitScripts/` folder (per-method exploit scripts, a Cloud
  Function, a Docker image) and a `PrivEscScanner/` enumerator/scanner.
  Only the README/blog permission taxonomy was read and adopted. None of
  the scripts were copied, cloned, or run.
- **RhinoSecurityLabs/pacu — REJECTED as tooling.** (5,392★, BSD-3-Clause,
  1,613 commits.) A modular AWS exploitation framework distributed via
  `pip install pacu` / Docker. Its module catalogue mirrors the escalation
  taxonomy already adopted from Rhino's documentation repos; the framework
  itself adds execution capability, not knowledge, and was not installed.
- **DataDog/stratus-red-team — REJECTED as tooling.** (2,445★, Apache-2.0,
  1,119 commits.) Adversary-emulation delivered as prebuilt Go binaries /
  Homebrew / `go install` — the exact distribution shapes the pipeline
  rejects. Its technique catalogue overlaps the pathfinding.cloud and
  Hacking the Cloud material adopted as text.
- **OWASP MASTG's executable content — NOT run.** The repo carries
  `Crackmes/`, `Samples/`, and `demos/` (intentionally vulnerable training
  apps and Frida demo code). Only the guide's text methodology was
  adopted; no app was installed and no demo was executed. Instrumentation
  tools the guide names (Frida-class) remain methodology mentions, subject
  to the separate audited-install decision if a real job ever needs one.
- **Docs-build machinery — ignored, as in Round 1.** Dockerfiles /
  `make generate-site` in CheatSheetSeries, the Hugo build in xsleaks/wiki,
  and the mkdocs setup in hackingthe.cloud are publishing plumbing;
  everything was read as rendered text.
- **Awesome-lists and aggregators — rejected as sources**, per the sweep
  brief; every adopted item above is primary material.

### Standing safety notes (Round 2)

- No repository in this sweep was cloned-and-run; no installer, script,
  binary, crackme, or lab from any candidate was executed or deployed.
  The four new skills (`mobile-app-bug-hunter`, `cloud-vrp-bug-hunter`,
  `client-side-browser-bug-hunter`, `identity-sso-bug-hunter`) contain
  original prose written for Bos Kodok's workflow.
- New binaries were **not** added to the toolchain by this sweep. Tools
  named inside the skills (Frida-class instrumentation, proxy tooling,
  cloud CLIs) are methodology references only; installing any of them
  later follows Rangga's pipeline — audit the pinned source first, then
  install from that audited source, only when a real job needs it.
- Existing skills' safety rules are unchanged: own accounts/projects/
  devices only, program rules (including each VRP's class exclusions)
  outrank the guides, effective-impact proof over theoretical impact, and
  the user personally submits every report.


---

## Round 3 — GitHub sweep 2026-11-14 (Rangga: "cari di github lagi, siapa tau ada yang ketinggalan")

Method: a research subagent swept GitHub by suspected gaps; every adopted
source below was then read directly by Bos Kodok (full page) before
anything was written. Nothing was cloned, installed, or executed; all
adoptions are original prose in our own words.

### Adopted — new skills

- **bounty-report-triage** ← theakshat1/bug-bounty-harness
  `skills/report-writer/SKILL.md` (read in full). Platform reputation
  economics (H1 N/A −5 vs self-close 0; Bugcrowd accuracy >50%/90d;
  Intigriti duplicates raise validity; YesWeHack RTFS), two-part N/A
  test, title formula, canonical body order, 6-clause impact anatomy,
  8 CVSS over-scoring mistakes, 16-point NMI checklist, dup-dispute and
  mediation mechanics. Fused with house channel rules (Google plain-text
  drafts, direct-email format, MSRC portal, embargo, researcher-name
  rule) from our own filed cases.
- **bounty-recon** ← Ormus-Solutions/LibreSecOps-Claude-Code
  `recon-methodology` (read in full) + TBHM v4 seed-expansion layer
  (acquisitions/ASN/reverse-WHOIS/analytics pivots, via secondary
  citations) + arkadiyt/bounty-targets-data as a cross-check feed.
- **deserialization-bug-hunter** ← humb1e9/Pentgo
  `deserialization-insecure` (read; 1,115 lines) cross-checked against
  yaklang/hack-skills' deserialization index entry. House confirmation
  ladder added (fingerprint → DNS-only probe → classpath ID → minimal
  proof).
- **cicd-bug-hunter** ← domain/scope confirmed from
  cybermukesh/Agentic-Bug-Hunter CLAUDE.md index (cicd-security:
  Actions injection, secret exfil, runner poisoning, OIDC abuse);
  methodology written from established public research. New domain —
  the library had zero CI/CD coverage.
- **move-contract-audit** ← Shashi6362/WEB3-AUDIT-SKILLS `sui-scanner`
  (read in full): OO/CP/DF/CB/TF pattern taxonomy, detection workflow,
  checklists, grep recipes. Its "real-world exploits" table was
  **rejected** (Cetus root cause misstated there; Turbos/FlowX figures
  uncorroborated) — the skill carries an explicit re-verify rule.

### Adopted — amendments to existing skills

- **web2-api-bug-hunter**: race-condition deep playbook ← zxq092/RedBee
  `hunt-race-condition` (read; 12 disclosed reports, single-packet +
  first-sequence-sync, Gate 0); GraphQL deep section (cybermukesh
  graphql-audit scope, index-verified); file-upload taxonomy
  (bobriva/claude-bug-bounty upload tree, structure-verified via
  crawl).
- **client-side-browser-bug-hunter**: request-smuggling deep section ←
  own2pwn-fr/a2pwn `request-smuggling` (read in full; variants incl.
  0.CL/CL.0 2025, differential-confirm oracle, FP traps); prototype
  pollution section (yaklang PP index entry + PayloadsAllTheThings PP
  corpus).
- **bounty_program_prepass**: bounty-targets-data cross-check section
  with the wildcard caveat.

### Rejected / excluded in this round

- cybermukesh `credential-attack` skill + `/spray`, `/osint-employees`,
  `/wordlist-gen` tooling — password spraying; outside authorized
  posture, never adopted.
- shuvonsec/claude-bug-bounty scanner wrappers and its
  `hai_probe.py`/`hai_payload_builder.py` — prompt-injection payload
  tooling against AI products = house-closed lane (11 Nov 2026). Its
  knowledge sections (bypass tables, 7-Question Gate) duplicate what
  Round 3 adopted from stronger sources.
- awarexone/agentic-bug-hunter — already audited and cherry-picked in
  an earlier round (SKIP-DUPLICATE); hexsecteam methodology README
  (beginner tool one-liners); deathbringer-gd per-class playbooks
  (archived, overlapping); SnailSploit/Claude-Red re-fork family
  (same checklist copied across repos — one lineage maximum).
- PortSwigger http-terminator and guan4tou2 vault-framework —
  REFERENCE-ONLY (frontier technique-generation method; draft-grade
  agent patterns), noted in the sweep report, not adopted as skills.

### Standing safety notes (Round 3)

- No repository was cloned or run; no payload corpus was copied
  verbatim — techniques are rewritten as methodology with house gates
  (scope-first, safe-confirm-first, wrong-party-gains impact bar).
- Move exploit claims require primary-source re-verification before
  any reuse in a report.
- The user personally submits every report; these skills prepare and
  validate, they do not submit.

### Addendum — Round 3b: off-GitHub Move deepening (2026-11-14, same day)

At Rangga's direction ("coba aja cari diluar github"), the Move seam —
the GitHub round's acknowledged thin spot — was deepened from primary
off-GitHub sources, all read directly (the two decisive ones re-read by
Bos Kodok personally, not only by the research worker):

- OpenZeppelin "Critical Bug Patterns in Sui Move" (2026-04-29): four
  new classes — REF-01 reference-vs-value assignment (Lombard), GEN-01
  type-parameter semantic mismatch (Navi, Kuna), VIS-01 public vs
  public(package) (Aftermath MM, SuiFrens), RCPT-01 receipt/ID
  validation (Cetus Limit Order).
- HackenProof access-control + Sui deep-dives: CAP-D1..D9 (dead cap
  parameter — Pawtato; leak by reference; witness bypass; conditional
  authorization; alternate constructors; cap in shared object;
  revocation design; friend transitivity; two-step cap transfer —
  Matrixdock/Zellic), MRG-01 (Walrus), LIM-01, OBJ-D1..D8 + Kiosk and
  currency-cap inventories.
- Red Asgard whitepaper v1.0 (May 2026): friend transitivity, generic
  instantiation, transfer-policy completeness, Aptos resource theft.
- Hacken checklist (2026-01-08): freeze semantics, coin-join sum
  preservation, Aptos ConstructorRef/resource-group items.
- Zellic Top 10 Aptos: full Aptos playbook (generics assert, loop
  bombing, coin registration, global-vector management, stdlib
  semantics).
- Sui official security best practices: randomness gas-balancing,
  capability revocation design, cap↔object binding.
- **Cetus fact-check (decisive):** Cetus's own incident report
  (2025-05-27), corroborated line-by-line by Cyfrin's analysis and
  OWASP SC09:2026 — root cause is the `checked_shlw` overflow-check
  failure in the integer-mate dependency (bound tested at 2^256-scale
  instead of ≥ 2^192 before a `<< 64`), NOT object ownership. The
  GitHub case table's claim is factually wrong; its exclusion in the
  first pass is now confirmed correct. The skill carries a "Verified
  cases" section — the only cases it may cite, each attributed.
- Not located (recorded honestly in the sweep): MoveBit's object
  security guide, SlowMist's Sui primer, aptos.dev security guidelines
  (quoted by others, not read first-hand); no Aptos primary incident
  post-mortem exists that we could find.

## Round 3c — 2026-11-14 (XXE deep playbook)

Trigger: Rangga forwarded a circulating payout screenshot (14 Nov
17:14) — a security team's mail awarding $10,000 for an XXE chain that
reached an internal Redis database and session information ("I HATE
XML"). The program is unnamed and the screenshot's origin is
**unverified**; it is recorded inside the skill as motivation, not as
a citable case. Rangga ordered the upgrade the same minute.

### Sources read first-hand before writing

- PortSwigger Web Security Academy — XXE (main) and Blind XXE pages,
  read in full: attack taxonomy (file retrieval, SSRF, OOB exfil,
  error-based), XInclude, file-upload and Content-Type-swap surfaces,
  parameter entities, malicious-DTD exfiltration, error-based
  extraction, local-DTD repurposing (Sharoglazov 2018).
- OWASP XXE Prevention Cheat Sheet — parser-default reality used as
  the vulnerability prior: Java JAXP enables XXE by default across its
  factories; libxml2 ≥ 2.9 disables entity substitution by default
  (NOENT/DTDLOAD flags re-enable); .NET ≥ 4.5.2 safe defaults;
  XInclude/schema access as separate switches.
- PayloadsAllTheThings — XXE README read in full (1,095 lines) as a
  technique index only: exotic carriers (OOXML part map, `zip -u`
  rebuild warning, remote-DTD-once-build pattern), UTF-16 encoding
  bypass, JSON-endpoint Content-Type conversion, local-DTD path
  catalogue (fontconfig `% constant`, Windows cim20 `% SuperClass`).
  Consistent with this repo's 2026-11-12 ledger status: **no payload
  corpus imported**; the skill carries structural patterns and the
  canonical one-line examples that PortSwigger itself publishes.
- Infosecurity Institute, "XML Vulnerabilities: Ongoing Threats" —
  case-summary corroboration for the Google Toolbar-gallery XXE
  ($10,000, Detectify 2014).

### Case discipline inside the skill

Only sourced cases may be cited: Google production read access
(Detectify 2014), Facebook OpenID XXE $33,500 (Reginaldo Silva;
corroborated by two independent secondary sources read in this pass),
Uber blind OOB XXE 26+ domains (Bisht 2016, via the PATT reference
list). Apache Tika CVE-2025-66516 and SysAid CVE-2025-2775/2776 are
included as recent-class signal from a secondary roundup and labelled
as such, with an instruction to verify against the primary advisory
before citing in a report.

### Result

- **New skill `xxe-bug-hunter`** (14,254 B): confirmation ladder
  (internal-entity differential → OOB DNS/HTTP → parameter-entity
  variant → one minimal impact primitive), surface map incl. hidden
  forms, parser priors by stack, blind-XXE three routes, escalation
  ladder with an explicit honesty rule for the last hop, SAML
  cross-over, never-pays list (Billion Laughs banned outright).
- Pointers added: `injection-bug-hunter` XXE stub now defers to the
  new skill; `identity-sso-bug-hunter` SAML section gains item (d)
  (parser-level XXE, sequenced against the wrapping cells).
- Arsenal: 18 → **19 skills**.

## Round 3d — 2026-11-14 (SSRF + business logic; gap-driven)

Trigger: after Round 3c closed at 19 skills, Rangga judged the arsenal
still thin ("kaya kurang deh 19 skill aja") and ordered another sweep.
This round was **gap-driven, not haul-driven**: a coverage grep across
all 19 SKILL.md files came first. Results — SSRF existed only as
scattered mentions (web2-api ×3, cloud-vrp ×3, one XXE rung);
business logic had exactly one mention (web2-api); gRPC and N-day /
patch-diff had zero. Race, GraphQL, cache and subdomain classes were
already carried inside other skills from the Round 3 amendments and
were left alone.

### Sources read first-hand before writing

- PortSwigger Web Security Academy — SSRF (full: server/loopback and
  back-end shapes, blacklist and whitelist bypass families, open-
  redirect chaining) and Blind SSRF (full: OAST detection floor, the
  honest note that a callback alone is not exploitability).
- YesWeHack, "The ultimate Bug Bounty guide to exploiting SSRF" —
  read lines 1–608 of 879: obvious vs hidden entry points (Referer
  analytics, forwarded-host headers), JS-bundle endpoint mining,
  async/background-worker surfaces and delayed callbacks, cloud
  metadata table (AWS IMDSv1/v2 token gate, GCP `Metadata-Flavor`,
  Azure `Metadata: true`, DigitalOcean), IP-obfuscation set, redirect
  mechanics (307 preserves method), DNS-rebinding TOCTOU, and the
  headless-renderer/PDF class (JS fetch → DOM → PDF exfiltration,
  renderer fingerprinting). Orange Tsai's parser-confusion techniques
  are adopted **as presented by this guide and PortSwigger**; Tsai's
  original 2017 slides were not re-read this pass and the skill says
  so.
- OWASP WSTG Business Logic family (BUSL-01…09) — taxonomy read from
  the WSTG pages (data validation, forge requests, integrity checks,
  process timing, function-use limits, workflow circumvention, misuse
  defences, upload families).
- PortSwigger WSA, "Examples of business logic vulnerabilities" —
  read in full: grouped by developer mistake (client-side trust,
  unconventional input incl. the negative-transfer canonical case,
  flawed behaviour assumptions incl. parameter-removal and sequence
  probing, domain-specific flaws incl. discount-threshold timing,
  encryption oracles, email parser discrepancies).
- House source: our own Across Swap API `exactOutput` finding
  (submitted 14 Nov 2026) generalised into the value-computation
  mismatch family — sibling-path differential with honest-path
  controls. Labelled in the skill as our case.

### Result

- **New skill `ssrf-bug-hunter`** (11,248 B): canary-first ladder,
  classic-vs-blind honesty rules, metadata header gates, renderer
  class, bypass matrix ordered by defence shape, never-pays list.
- **New skill `business-logic-bug-hunter`** (9,251 B): invariant-first
  method, WSTG-BUSL map, PortSwigger mistake themes, value-computation
  mismatch family (quote-vs-settle, buffer/rounding sinks, unit
  confusion), documented-behaviour recheck gate, conservative loss
  arithmetic.
- Amendment: `bounty-recon` gains an N-day / CVE-signal hunting-mode
  section (version fingerprint → literal scope check → lab repro →
  file-fast duplicate awareness).
- Not adopted: gRPC gets no skill (zero current targets in our queue
  run gRPC-facing bounty scope; revisit if one appears). No GitHub
  "skill pack" repos were adopted this round — several surfaced in
  search (anonymous hunt-ssrf skill files, aggregated researcher
  knowledge bases); they are other people's unvetted compilations and
  the primary sources above supersede them.
- Arsenal: 19 → **21 skills**.

## Round 3e — 2026-11-14 (XXE deepening: encoding evasion, XSLT, Tika verification)

Trigger: Rangga, pointing at `xxe-bug-hunter` specifically — "itu
skill XXE/XLM gada lagi yang bisa lu upgrade?" A coverage grep of the
skill answered honestly: XSLT appeared **zero** times, the
encoding/filter-evasion material was two lines, and §8's newest CVE
(Tika) sat in the file explicitly labelled *secondary/unverified*.
Three upgrades, each from sources read first-hand in this pass:

1. **Filter evasion, expanded (§3).** Primary source: Mikhail
   Egorov, "Evil XML with Two Encodings" (mohemiv.com; technique
   discovered 2017-09-05, first published Habr 2017-10-13) — read in
   full. Adopted: the four encoding-detection channels from the XML
   spec (protocol charset, BOM, first-bytes, declaration); whole-
   document UTF-16 re-encode vs UTF-8-only inspection (a PHDays 2016
   WAF-contest winning solution); the two-encodings switch, with the
   parser-specific switch points (Xerces2 after `?>`, libxml2
   immediately after the encoding attribute value). Plus `PUBLIC` ≈
   `SYSTEM` and external-DTD relocation from the PayloadsAllTheThings
   taxonomy (already in the ledger from Round 3c). Framing kept
   honest in the skill: evasion smuggles a live XXE past inspection;
   it creates nothing on a hardened parser.
2. **XSLT sibling surface (§1 row + §4(c) carrier + §5 rung 5).**
   Sources: practitioner notes on XSLT injection (fingerprinting via
   `system-property()`, `unparsed-text()` on 2.0 processors,
   `php:function` reach under PHP/libxslt), the chs.us XXE guide's
   Xalan material (extension functions default-reachable until JDK 15
   flipped `jdk.xml.enableExtensionFunctions`; `XSLTInfo.properties`
   as a local-DTD carrier), and the HackTheBox "conversor" write-ups
   (uploaded stylesheet → EXSLT write into webroot → RCE; cited in
   the skill as a lab pattern, not a bounty case). PortSwigger's own
   XSLT material was searched for and not surfaced this pass — the
   section does not cite it.
3. **§8 case hygiene: Apache Tika CVE-2025-66516 promoted from
   "secondary signal" to VERIFIED.** Checked against the CVE record
   as carried in NVD-derived data (Atomicorp/Snyk/Wiz concordant):
   XFA-in-PDF vector; tika-core 1.13–3.2.1, tika-pdf-module
   2.0.0–3.2.1, tika-parsers 1.13–1.28.5; CVSS v4.0 10.0 / v3.1 9.8;
   disclosed 2025-12-04; fixed 3.2.2; expands CVE-2025-54988 — the
   fix lives in tika-core, so a PDF-module-only upgrade stays
   vulnerable. SysAid CVE-2025-2775/2776 deliberately stays in the
   secondary bucket (primary advisory still unread).
- Not adopted: the PhpSpreadsheet scanner-bypass CVE pair
  (CVE-2026-108357/108358) seen in one secondary notes site — single
  unverified source; revisit only if a hunt touches PhpSpreadsheet.
- Skill size: 14,254 → ~17.9 KB. Arsenal count unchanged (21) — this
  round deepened one skill instead of adding new ones.

## Round 4 — opened 2026-11-14 (host-header / reset poisoning + full-arsenal deepening programme)

Trigger: Rangga forwarded a screenshot of someone else's paid verdict
— **P2: Sensitive Data Exposure → Weak Password Reset Implementation
→ Token Leakage via Host Header Poisoning**, bounty in EUR (amount
redacted in the screenshot itself), program unnamed. Per house
screenshot discipline: **motivation only, not a citable case.** His
standing order with it: deepen *everything* — "upgrade sampe ke akar
akarnya boss… semuanya pokoknya, skill lu pedalam." Round 4 is
therefore a programme worked skill-by-skill from primary sources, not
a single pass.

### Coverage finding

Arsenal-wide grep: "host header" appeared exactly **once** (a surface
note in the new `ssrf-bug-hunter`); reset poisoning existed as a
single line inside `identity-sso-bug-hunter`'s password-reset bullet.
The class that produced the screenshot's P2 was, for practical
purposes, uncovered.

### Sources

PortSwigger Web Security Academy's password-reset-poisoning lab
description (the attack-construction steps) as reproduced verbatim in
multiple independent write-ups read this pass, plus the Academy's
"poisoning via middleware" (X-Forwarded-Host trusted by the URL
builder) and "poisoning via dangling markup" lab variants
corroborated across write-ups. The Academy's main host-header topic
page itself was not re-read this pass — noted honestly, as with the
Tsai slides in Round 3d.

### Delivered this pass

- `identity-sso-bug-hunter`: the one-line mention expanded into a
  full sub-playbook — root cause (emailed URL built from request
  metadata, not configured origin), the two-test-accounts probe
  ladder (Host swap → read the three outcomes incl. the 504 "header
  is used" signal → override-header family → dangling markup →
  one-time redemption proof), generalisation to every emailed
  tokenised URL (verify/invite/magic-link/change-confirm), and a
  never-pays list. Skill triggers gained "host header" / "reset
  poisoning". 13,370 → ~15.3 KB.

### Depth audit (14 Nov, bytes per SKILL.md) and the Round 4 queue

Deep already — no Round 4 work planned: bsc-contract-audit 33.3K,
mtproto-crypto-audit 27.9K, move-contract-audit 26.7K, web2-api
20.1K, google-vrp-hunter 20.0K, xxe-bug-hunter 18.1K (Round 3e),
client-side-browser 17.3K.

Queue, in the order they will be deepened (thinnest high-frequency
money classes first):
1. injection-bug-hunter — 9.7K across 11 sections; the core class,
   shallowest depth-per-class in the arsenal.
2. mobile-app-bug-hunter — 9.6K.
3. cicd-bug-hunter — 7.8K.
4. deserialization-bug-hunter — 9.6K.
5. bounty_program_prepass — 3.6K (thin partly by design as a gate;
   deepen the literal-scope corpus, not the prose).
6. agentic-bug-hunter-web3 9.8K · non-evm-l1-audit 10.6K ·
   evm-fuzzing-economic-attacks 10.9K · cloud-vrp-bug-hunter 12.2K ·
   bounty-recon 9.4K · bounty-report-triage 12.1K.
7. Newborns (ssrf 11.2K, business-logic 9.3K) deepen after first
   field use, when the gaps are empirical rather than guessed.

Method per skill, unchanged from Rounds 3b/3e: primary sources read
first-hand before writing, verified cases only, unverifiable finds
stay labelled, payload corpora are never imported.

### Round 4 batches — COMPLETE 2026-11-14 (11 skills deepened in parallel passes)

All deepenings were done in place: existing structure, voice, ladders
and kill signals preserved; nothing deleted. Method per skill as in
Rounds 3b/3e — primary sources read first-hand, verified cases only,
gaps labelled in each file's own header note.

**Batch 1:**
- `injection-bug-hunter` 9,733 → 20,383 B. SQLi oracle discipline
  (conditional response → error → time → OAST ladder), error-gold,
  DBMS fingerprinting, filter evasion, second-order method; OS-command
  blind routes; SSTI engine-ID; the combined NoSQL/LDAP/XPath/EL block
  split into four per-class playbooks. Sources: PortSwigger SQLi +
  blind SQLi + NoSQL + OS-command topics (full), OWASP WSTG INPV-06/09.
  Gaps: PortSwigger's SQLi cheat-sheet page itself not re-read (skill
  defers per-DBMS syntax to it); XSS stays a pointer by design.
- `mobile-app-bug-hunter` 9,644 → 19,850 B. Backend-API-via-app method,
  storage extraction order (Auto Backup channels, keystore rule),
  exported-component/IPC method, deep-link verification failure
  catalogue, WebView bridge escalation grading, per-stack pinning.
  Sources: OWASP MASTG v2 (TEST-0028, TEST-0009, TEST-0027, TEST-0334,
  BEST-0035). Gaps: iOS NOT deepened this round (stays Round 2 depth);
  no developer.android.com page opened directly.
- `cicd-bug-hunter` 7,834 → 20,096 B. Trigger matrix (workflow origin ×
  secrets × token × who can fire), untrusted-context suffix list,
  redaction-is-not-a-boundary, GitLab runner subsection, OIDC sub-claim
  forms, cache folklore CORRECTED (fork-PR merge-ref scoping; the real
  cross-trust paths named). Sources: GitHub Docs (hardening, OIDC
  reference, dependency caching), GitHub Security Lab pwn-requests,
  GitLab docs via mirrors, Wiz research (labelled research). Gaps:
  2025–2026 platform-change dates marked "recheck live"; Jenkins/
  Buildkite/Azure not covered.
- `deserialization-bug-hunter` 9,556 → 22,031 B. Proof-floor honesty
  (chain proves RCE only if the target carries the gadgets), error-
  message oracles, Java serialization filters (JEP 290/415 +
  undecided-class trap), polymorphic JSON/XML family map, PHP
  `allowed_classes`, Python wrapper sinks (pandas/joblib/torch),
  .NET per Microsoft's own "can't be made secure" position. Sources:
  PortSwigger deserialization topic, OWASP cheat sheet (full), MS
  Learn BinaryFormatter guides, Python pickle docs. Gaps: Oracle's
  filtering guide not re-read; PHP session-handler docs not re-read;
  Hessian/Kryo fingerprint-level only.
- `bounty_program_prepass` 3,638 → 12,221 B. Kill-pattern checklist
  K1–K9 from our own verdicts (Patchstack, Safe W1, YouTube, Groups,
  GTM, Telegram, huntr, Immunefi), live-product verification section,
  fee-gate/name-rule/payout-rail eligibility checks. Coordinator fix
  after the pass: K3's case label corrected Safe C1 → Safe W1 (the
  stale-confirmation case is W1 per safe-pass/FINDINGS.md; C1 is the
  separate unfinalizable-recovery candidate, recorded in MEMORY as
  filed and judged INVALID 13 Nov — FINDINGS.md's "not submitted"
  line predates that filing).

**Batch 2:**
- `agentic-bug-hunter-web3` 9,773 → 22,251 B. First-hour triage order,
  failure-family method notes (access control, upgradeability/proxy,
  oracle-dependency mapping table, cross-chain message trust with the
  three mandatory handler probes), fork-evidence standard (pinned
  block, balance-delta asserts, dual negative controls). Sources:
  OWASP SC Top 10 (2026 data page), OZ proxy docs, Solidity security
  considerations, Chainlink feed docs, Nomad via Veridise + project
  RCA (labelled). Gap: project's own RCA page archived, not opened.
- `non-evm-l1-audit` 10,607 → 23,134 B. Invariants-before-instances
  principle, Go/Rust grep layer, state-transition & replay review
  method (Twice?/Half?/Two-ways?), serialization pitfalls (ADR-027
  canonicality, varint malleability), proof-verification boundaries
  (Dragonberry, Elderflower as review moves), CometBFT mempool
  cost-asymmetry triage. Sources: Cosmos ADR-027, CometBFT mempool
  docs, Cosmos Dragonberry/Elderflower retrospective. Gaps: Solana
  durable-nonce case labelled secondary (primary page unfetchable);
  Substrate depth still thin.
- `evm-fuzzing-economic-attacks` 10,857 → 24,933 B. Ghost-variable
  shapes, per-protocol-type invariant sets (lending / ERC-4626 full
  baseline / AMM / staking), the attacker-profit invariant, campaign
  configuration (runs×depth, time-delay knobs, corpus discipline),
  failure-triage workflow, Euler worked case. Sources: Foundry Book
  invariant + corpus chapters, config reference, ToB Echidna FAQ,
  crytic/properties (168 properties). Gaps: Euler root cause rests on
  Omniscia/SlowMist/Sherlock (Euler's own retrospective 404s —
  labelled); Medusa no new primary reading.
- `cloud-vrp-bug-hunter` 12,184 → 23,777 B. Escalation method
  (enumerate effective permissions → graph → prove one hop), GCP
  token-minting surfaces, AWS role-assumption/PassRole scoping,
  federation check placement, metadata reality per platform, storage
  layer-confusion families, platform-defaults playbook. Sources:
  Google Cloud IAM + metadata docs, AWS IMDS docs, Google CISO
  Root-in-Cloud announcement. Gaps: Azure untouched by design; VRP
  rules announcement-sourced.
- `bounty-recon` 9,352 → 16,670 B. Pipeline order + honest per-stage
  yields, CT as near-census (wildcard limits), passive-source honesty
  (keyed vs free), Wayback CDX method, JS key triage (publishable vs
  sensitive), the recon record format, fingerprint→version two-
  evidence-class discipline. Sources: ProjectDiscovery subfinder
  docs, Wayback CDX API reference, RFC 6962/9162. Gap: yields are
  qualitative by design; httpx behaviour not re-verified.
- `bounty-report-triage` 12,084 → 20,259 B. NEW pre-file recheck gate
  (8 points), per-class title formulas (8), evidence-pack minimums
  per class (8), CVSS honesty anchors, verdict-response playbook
  (DUPLICATE / INFEASIBLE / HOLD / INVALID / scope rejection, each
  with our case). Sources: our own pass files only (Patchstack,
  google-pass-3/4, safe-pass) + MEMORY ledger. Gap: inherited
  platform-economics numbers not re-verified this pass.

**Round 4 totals:** 13 skills deepened (incl. identity-sso 13,370 →
16,100 and xxe 14,254 → 18,134 from the opening passes). The other 8
arsenal skills were already deep and untouched. Arsenal's centre of
gravity moved from ~10 KB to ~20 KB per hunter skill.

### Round 4 addendum — GitHub vetting of Rangga's forwarded list (2026-11-14)

Rangga forwarded a "5 trending GitHub repos for AI developers" list
with his own rules: install only if safe, skip if we already have it.
Each repo was vetted read-only (static audit of a `--depth 1` clone in
~/workspace/github-vet-r4/, nothing executed) by a dedicated pass:

- **cloudflare/security-audit-skill — INSTALLED.** Genuine org repo,
  MIT, HEAD c1c8a8c. 15 Markdown files + report-schema.json + read-only
  .cjs validators (Node builtins only, O_RDONLY opens; no network, no
  child_process, no env access). It is a source-code-audit
  orchestration skill (coverage ledger → isolated hunters → adversarial
  validation → schema findings → independent verification) plus two
  class files we lacked: MEMORY-SAFETY-AND-BINARY and
  DATA-ISOLATION-AND-LIFECYCLE. Installed as-is (text skill) at
  ~/workspace/custom-skills/security-audit/ — arsenal 21 → 22. Caveat
  recorded: re-audit the validators if the repo is ever updated past
  c1c8a8c.
- **NVIDIA/auto-ontology — SKIP (off-lane).** Genuine, Apache-2.0,
  clean audit; an enterprise NL-to-SQL ontology platform (FastAPI +
  Next.js + Postgres + NIM), not hunting methodology. Its bundled
  skills only operate a deployed instance. Deployment caveats noted
  (NVIDIA API key, DB strings, prebuilt vendor wheels) — moot, not
  deploying.
- **vercel-labs/agent-desktop — SKIP (not relevant).** Genuine
  (23.5k stars, Apache-2.0), no telemetry/phone-home (no HTTP stack in
  Cargo.lock), checksum-verified binary installer. Clean — but it is
  desktop-GUI control via accessibility APIs for macOS/Windows/Linux
  desktops; our VM is headless and Rangga is on Android (unsupported).
- **meta/astryx — SKIP (not relevant).** The org-name suspicion did
  NOT hold: genuinely Meta's (astryx.atmeta.com, @astryxdesign npm
  scope, Meta Platforms copyright headers), MIT, zero binary blobs,
  benign postinstalls. It is Meta's open-sourced React design system
  (beta 0.7.x, React 19, 661 MB monorepo) — no use to this arsenal or
  to our lightweight artifacts.
- **anthropics/skills — SKIP as a pack; two methodology adoptions
  deferred.** Genuine (194k stars), Apache-2.0 (except doc-coauthoring,
  which carries no licence — never copy it), invoke-only scripts, no
  auto-execution surface. The document/artifact skills duplicate our
  system skills. Worth adopting later, rewritten in our own words, if
  the gaps go live: `mcp-builder`'s evaluation-harness method (would
  extend custom_connector_setup) and `skill-creator`'s eval/benchmark
  loop (QA for the hunter arsenal). Not adopted now — no live gap.


## Round 5 — GitHub `topic:agent-skills` sweep (15 Nov 2026, from @0xgoryu's X post)

Query per the post: `topic:agent-skills stars:>500 pushed:>2026-11-01`, sorted by updated.
326 results, mostly NOT skills (apps/engines/frameworks riding the topic tag). Nine
skill-shaped candidates vetted statically (clones in ~/workspace/github-vet-r5/, nothing
executed). Star counts on several repos look inflated; verdicts rest on content, not stars.

### Installed
- **ffmpeg-skill** (kajisho5/ffmpeg-skill @ 3350f3d, MIT) → `~/workspace/custom-skills/ffmpeg-skill/`.
  Payload per its own installer: SKILL.md, scripts/ (42 stdlib-Python tools), templates/,
  mcp/, references/, docs/contract.md, package.json, LICENSE. Vetted clean: zero
  dependencies, no postinstall, no network calls anywhere, subprocess only to local
  ffmpeg/ffprobe. Fills the video-editing gap (TikTok clipping, Shopee presenter videos).
  VM check: ffmpeg 8.1.2 (≥6.1 required), Python 3.12.3 — ready.
- **impeccable** (pbakaus/impeccable @ 2b86d9c, Apache-2.0) → `~/workspace/custom-skills/impeccable/`.
  MARKDOWN CORE ONLY: SKILL.md + reference/ (46 files) + LICENSE + NOTICE.md from
  `.claude/skills/impeccable/`. Deliberately NOT taken: scripts/ (launcher downloads a
  native Rust engine from GitHub Releases), plugin hooks (auto-run on every Edit/Write),
  and the live mode whose fallback runs `codex`/`claude` with approvals+sandbox OFF.
  The skill's own docs confirm the methodology runs from markdown alone. Design
  critique/audit/polish vocabulary — a genuine gap for Spaces/artifacts work.

### Method adopted (rewritten in our own words — the skill-eval maintenance loop)
Source: NVIDIA/SkillEvaluator (Apache-2.0, genuine NVIDIA repo). Its SKILL.md NOT
installed (it is a CLI operator's manual; the CLI itself — PyPI + scanner downloads +
Docker — is a separate future decision). Adopted into our skill-maintenance practice:
- **Three-tier ladder** for every custom skill: (1) static quality gate, (2) overlap
  check against the rest of the arsenal, (3) behavioural A/B when a skill changes materially.
- **Quality rubric shape:** weighted dimensions with hard minimums; a missing score is
  NO SCORE, never 0; a smoke run is not evidence; always report what was NOT run.
- **Eval-case format:** per-skill `evals.json` — cases with prompt + expected output;
  taxonomy = explicit / implicit / contextual positives + at least one negative case
  (expected skill: none).
- **Skill-Lift discipline:** same cases, same model, same attempts, with vs. without the
  skill; if the skill never activates, fix its DESCRIPTION first, not the content.
- Lightweight adaptation only: Tier 1 by hand + small manual eval sets. No Docker tier.
Also from **paperthin** (LilMGenius/paperthin, MIT; 45-skill RSI pack — NOT installed:
its install routes self-update, incl. a daily unattended GitHub pull job): borrow the
depth-check pattern (single-artifact checks: fact/scope/why/model consistency) into the
prepass/report-triage recheck gates when next revised.

### Held for Rangga's decision
- **capcut-cli** (renezander030/capcut-cli, MIT) — vetted INSTALL-grade as a TOOL
  (npm CLI v0.34.0, zero deps, local-first; latest-only mandatory — ≤0.17.x had
  command-injection flaws; keep `caption --cloud` OFF, it uploads audio to ByteDance).
  Bundles a `capcut-edit` skill that drives it. Caveat: drafts it builds still need a
  CapCut desktop/JianYing step to open/render; Rangga's editing is phone-based today.
  Not installed — his call whether the desktop step is worth it.

### Skipped / index-only
- **drama-skills** (zenstory-ai, MIT, genuine): full Chinese-first short-drama pipeline;
  off-lane for Shopee/TikTok work. Revisit only if he pivots to drama content (and then
  exclude `short-drama-produce`, which spends via paid provider APIs with user keys).
- **davila7/claude-code-templates** (MIT): INDEX-ONLY. 929 skill dirs; its CLI fetches
  components live from GitHub branch tips — never install via the CLI; cherry-pick only
  from a pinned clone after reading. Its ffmpeg pointer is the same kajisho5 repo
  installed above. One unvetted find noted: `twilio-communications` (WhatsApp Business
  API via Twilio) — deep-vet before any use.
- **jeremylongshore/tons-of-skills-marketplace** (MIT): INDEX-ONLY, weaker — mostly
  weekly auto-mirrors of 45 upstream repos, only 16 verified; heavy duplication.
- **anbeime/skill**: INDEX-ONLY, copy NOTHING — repo license is CC BY-NC 4.0 and 60 of
  its 65 bundled third-party skills have no license at all. Discovery index only; fetch
  anything interesting from its upstream repo instead.

## Round 6 — 2026-11-15 (gap sweep for the Safe + BNB Chain lanes)

Trigger: Rangga's standing order ("jangan lupa upgrade skill lu kalo emang
dibutuhin, github/luar github") issued while the EF / BNB Chain / Safe
Foundation prepasses ran. This round was **gap-driven**: the lanes were
fixed first (from `~/workspace/ef-bnb-prepass/`), then coverage was measured,
then sources were hunted only for measured gaps.

### Coverage measurement (arsenal-wide grep, before any searching)

- **WebAuthn / P-256 (secp256r1): zero hits in every SKILL.md.** Genuine gap —
  and it is Safe Lane 3 (Passkey Module).
- **ERC-4337 / account abstraction: zero hits** in the hunter skills (one
  passing mention in `bsc-contract-audit`, which is a token due-diligence
  skill, not a code-audit skill). Genuine gap — Safe Lane 2 (4337 Module
  v0.3.0 composition seams).
- **Safe-specific methodology: none.** `agentic-bug-hunter-web3` carries one
  passing "Safe" mention. Gap — Safe Lane 1 (Allowance Module) plus the
  program's corpus-first discipline, which no existing skill encodes.
- **BSC system contracts:** `bsc-contract-audit` is investor due-diligence
  (token/mint scoring), not protocol code audit; `agentic-bug-hunter-web3`
  had zero system-contract/genesis methodology (its cross-chain handler
  probes already existed). **Partial gap** — closed with a subsection, not
  a new skill (see Amendments).

### Installed — three new skills (original house prose, sources below)

- **`erc4337-account-abstraction-audit`** (11.8 KB). Validation/execution
  seam method: userOpHash coverage and gas-field binding, validationData
  packing + the validAfter/validUntil signature-slicing trap, validation-
  phase state and ERC-7562 storage rules, prefund/error-path accounting,
  paymaster validate/postOp split, ERC-1271 domain binding, factory/init
  and ERC-7702 races, validation-input gas griefing, kill signals.
- **`webauthn-passkey-verifier-audit`** (11.6 KB). Byte-level verifier
  method: challenge binding and cross-context (4337 × 1271) reuse,
  clientDataJSON reconstruction, authenticatorData flags/rpIdHash/
  signCount honesty rules, DER decoding fuzz set, P-256 core checks
  (r/s ranges, on-curve key validation, Wycheproof-vector auditing,
  malleability semantics, RIP-7212 fallback fail-closed), verifier
  configuration and shared-signer storage-slot probes, kill signals.
- **`safe-module-audit`** (9.5 KB). Safe-specific: the corpus-first
  screening order (audits → past bounties → in-repo docs/CHANGELOGs →
  **vendor docs** → newest-version diff), module trust model,
  packed-struct accounting method for pre-0.8 spending-limit modules
  (field inventory, reset-boundary derivation, re-configuration probe),
  dual-leg payment accounting, delegate lifecycle/nonce domains, and the
  program's own mechanics (enumerated scope, plain-text inline-PoC rule).

### Sources read first-hand (method rewritten; no text or code copied)

- Trail of Bits, "Six mistakes in ERC-4337 smart accounts" (Mar 2026) —
  read in full. Blog content is not openly licensed → **method-only**,
  same treatment as Round 3b's off-GitHub sources.
- EIP-4337, ERC-7562, W3C WebAuthn Level 3 verification steps — public
  standards; the on-chain verifier's *selection* from the WebAuthn steps
  is used as the audit map.
- daimo-eth/p256-verifier (MIT; cloned read-only into
  `~/workspace/github-vet-r6/daimo-p256`) — README + `src/WebAuthn.sol`
  read: flags byte at authenticatorData[32], UP/UV/BE-BS check structure,
  EIP-7212-shaped verifier interface, Veridise audits as reference point.
  The repo is **hunt-stage reference material, not an installed skill**;
  nothing was built or run (its README's `forge test` flow NOT followed).
- rdubois-crypto/FreshCryptoLib (MIT; cloned read-only into
  `~/workspace/github-vet-r6/fcl`) — `FCL_Webauthn.sol` rejection taxonomy
  and `FCL_elliptic.sol`'s explicit on-curve point check read. Same
  reference-only status; nothing executed.
- yAudit, "Security notes on ERC4337 and smart wallets" — pattern corpus
  of real AA audit issues; adopted as corpus with an explicit
  re-verify-before-citing rule (secondary source discipline, as in 3e).
- House primary material: the three prepass files (Safe/BNB/EF) and the
  safe-pass records — program rules, paid precedents, acknowledged items.

### Amendments to existing skills

- **`agentic-bug-hunter-web3`**: new subsection "Privileged system
  contracts (genesis-deployed)" after the cross-chain section —
  governance-execution upgrade path, system-caller gating with
  validator/relayer churn, block-cadence entry points, genesis state as
  configuration. Method from BNB Chain's official program documents via
  the house prepass (`BNB.md`); ~25 lines, deliberately not a new skill —
  the lane's remaining method (handler probes, access-control mapping)
  already lived in this skill.

### Vetted and skipped

- **pashov/skills @ eacfc09 (MIT, 1.3K★, ethereum.org-listed) — SKIP.**
  Cloned and statically audited (`~/workspace/github-vet-r6/pashov-skills`).
  Three counts: (1) **duplicate** — `solidity-auditor` is a generic
  Solidity audit orchestrator squarely on `agentic-bug-hunter-web3` +
  `security-audit` ground, and a full-text grep finds **zero** ERC-4337,
  UserOp, paymaster, WebAuthn, or passkey content — it fills none of this
  round's gaps; (2) **self-update pattern** — its SKILL.md instructs a
  live `curl` fetch of the upstream VERSION file from GitHub main at
  runtime (the paperthin pattern Round 5 refused to install wholesale);
  (3) the sibling `fizz` skill is executable tooling (shell/JS suite
  generators, a foundry installer script) duplicating
  `evm-fuzzing-economic-attacks`. Its judging/report references overlap
  `bounty-report-triage` (Round 4 depth). Nothing adopted.
- **sc-auditor (ethereum.org-listed agent skill, 131★) — SKIP**
  (listing-level vet, not cloned). A tool-orchestration skill driving
  Slither/Aderyn/Solodit via MCP tools; generic Solidity, no AA/WebAuthn/
  Safe content in its own description; duplicates the generic-audit
  ground. Tool installation remains a separate audited decision.
- **Soken paymaster checklist (dev.to) and the smartcontractaudit.com
  ERC-4337 guide — SKIP as sources.** Audit-firm marketing guides; their
  usable fragments (paymaster sponsorship checks) are subsumed by the
  ToB + ERC-7562 material adopted above. The dev.to "six ways" AA
  article is a derivative retelling of the ToB post — the primary was
  read instead, per the one-lineage rule.

### Honest negatives (searched, do not exist)

- **No Safe-specific audit checklist or agent skill exists on GitHub.**
  Search surfaced only generic upgradeable-contract guides and the 2018
  Gnosis audit PDF. `safe-module-audit` is therefore house-written from
  the prepass corpus, not an adoption.
- **No dedicated spending-limit/allowance-accounting skill or checklist
  exists** in the wild; the method in `safe-module-audit` §3–4 was
  derived from the target's own audit + CHANGELOG fix history (the
  $30K nonce-replay, the div-by-zero fix, the removeDelegate collision
  fix) — primary-source derivation, recorded as such.

### Standing safety notes (Round 6)

- All clones in `~/workspace/github-vet-r6/` were static-read only; no
  script, test suite, or build from any candidate was executed, and no
  candidate's installation instructions were followed.
- Licences were taken from each repo's own LICENSE file: pashov/skills
  MIT, daimo-p256 MIT, FreshCryptoLib MIT. ToB/yAudit blog material is
  not openly licensed and was adopted as rewritten method only.
- Arsenal: 24 → **27 skills** (three new), plus one in-place amendment.

## Round 7 — 2026-11-15 (Remotion Skills, from @Feljoy_ix's X list)

Trigger: Rangga forwarded an X post listing 18 GitHub repos as
"animation skills for Muse" and approved vet+install for the one
genuine agent-skill repo on it. The other 17 (Three.js, Blender,
Godot, Babylon.js, Manim, Anime.js, Lottie, Konva, etc.) are
libraries/engines used inside projects, not skills — out of scope,
not touched.

### Vetted: remotion-dev/skills — CLEAN with a licensing caveat

- Official Remotion repo (subtree export of `remotion-dev/remotion`
  `packages/skills`), HEAD `7e541aa` (2026-11-11), ~3.5 MB, version
  4.0.543. Cloned read-only into `~/workspace/skill-vet-round7/
  remotion-skills`; nothing executed.
- **Inventory:** 13 skills, all Markdown (`SKILL.md` + `REFERENCE.md`
  topic files) + inert `agents/openai.yaml` UI metadata + one SVG
  icon per skill; `remotion-maps` additionally carries example
  project code (`.tsx`/`.ts`/`.mjs` assets) for the user's own
  Remotion projects. No bundled executables, no hooks, no
  postinstall (the only `package.json` script is `dev: remotion
  studio`).
- **Scripts read in full:** the 5 upstream monorepo maintenance
  scripts (`scripts/*.ts`) are pure `node:fs`/`node:path` file sync
  and link validation — no network fetches (external links are
  string-checked, never fetched), no `child_process`, no credential
  or env access beyond repo-root path overrides. Not part of the
  skill payload; not installed. The maps `prep-*.mjs` scripts are
  local GeoJSON transforms run inside user projects.
- **API-key mentions are the user's own keys, by design:** the maps
  techniques read `REMOTION_MAPBOX_TOKEN` / `REMOTION_MAPTILER_KEY`
  / `REMOTION_GOOGLE_MAPS_API_KEY` from env and call only the
  respective provider's tile API. (`maptiler/assets/tokens.ts` is
  design tokens — colours — despite the filename.) No exfiltration
  pattern anywhere; no curl-pipe installs; no self-update checks in
  the skill bodies.
- **One behaviour deliberately NOT adopted:** `remotion-upgrade`
  prescribes `npx skills update … --yes` (self-updating the skill
  set). Our wrapper skill forbids that route; updates go through a
  fresh vet round.
- **License verdict (from the repo itself): NO LICENSE file** and no
  `license` field in `package.json`. Remotion the framework is under
  the Remotion License (free for individuals and companies up to 3
  people; paid beyond — remotion.dev/docs/license). Because the
  skill text is not openly licensed, it was **not** installed as-is:
  per the Round 6 treatment of non-licensed sources, the upstream
  set is kept as a read-only reference clone and the installed skill
  is original house prose.

### Installed

- **`remotion`** → `~/workspace/custom-skills/remotion/SKILL.md`
  (house prose, 4.9 KB): when to generate video with Remotion vs.
  edit footage with `ffmpeg-skill` (Round 5 — different capability,
  confirmed not a duplicate; no prior remotion skill existed in
  `~/workspace/custom-skills/` or `/opt/muse/skills`), the
  scaffold → composition → still → render → ffprobe-verify
  workflow, captions/maps pointers into the reference clone, the
  framework-license caution, and the no-self-update rule.
- Duplicate check: none found. Arsenal: 27 → **28 skills**.

### Environment status (verified live 2026-11-15)

- ffmpeg 8.1.2 (`/usr/bin/ffmpeg`) ✓ · Node v24.22.1 · npm 10.9.4 ✓
- Headless Chromium present but NOT usable by Remotion:
  `/opt/meta-chromium/chrome` (the Muse browser build) is
  policy-locked — it aborts under Remotion's launch with "Hatch
  WebGL domain policy is required for browser startup". The working
  route is Remotion's own Chrome Headless Shell, downloaded per
  project into `node_modules` on first render.
- **Smoke test PASSED** (2026-11-15, `~/workspace/video/remotion-smoke/`):
  official blank scaffold (`create-video@latest`, Remotion 4.0.543,
  React 19.3.1), trivial spring-animated title card rendered to
  `out/title.mp4` — H.264, 1280×720, 2.000 s, 101,040 bytes,
  ffprobe-verified.

## Round 8 — 2026-11-16 (skill expansion: codified Relay lanes + gap fills)

Directive (Rangga, 16 Nov 2026): learn new skills BEFORE the next
hunt target, and vary bug classes by default instead of defaulting
to A/B authorization + revocation testing ("copot colok"). Two
workstreams: (A) codify our own proven Relay-hunt lanes as house
skills; (B) external sweep for three named gaps (Solana/Anchor,
webhooks, GraphQL). Arsenal: 28 → **33 skills**.

### Part A — house skills codified from our own field work (no external source)

- **`quote-order-binding-hunter`** — from `relay-hunt/V1-RESULTS.md`,
  `V2-RESULTS.md`, `relay-prepass/RECON.md` (44-point binding map).
  The signed / committed / asserted / executed four-layer map,
  field-mutation matrices, the zero/sentinel/omitted trio (RELAY-1's
  silent recipient rewrite as the canonical shape), cross-layer
  read-back diffs, signature-coverage re-pointing with the
  mitigation check, changelog-vs-live fee validation, non-EVM leg
  bindings (XRPL memo first-match vs fill exact-set, delivered
  amount truth), salt caveat, commitment-layer proof discipline.
- **`api-parser-differential-hunter`** — from `relay-hunt/R2-RESULTS.md`
  + V1-2. Duplicate keys / HPP / query-vs-body / content-type
  matrix / AJV-style coercion / float64 precision above 2^53
  (RELAY-2) / canonicalisation / mass assignment / error-surface
  scan, with the verdict table (consistent collapse = close;
  coercion that binds consistently = hardening note; two different
  reads = finding) and the harness lesson (raw-body probes need an
  explicit Content-Type or they die at the 415 gate).
- **`race-state-machine-hunter`** — from `relay-hunt/R1-RESULTS.md`
  + `V2-RESULTS.md`. State-machine-first method, duplicate/TTL/
  replay/regeneration/cross-view/unfunded-reachability probes,
  four-way gate-ordering analysis, burst discipline (≤10
  concurrent, mid-burst polls), and the verdict taxonomy
  (ENFORCED vs ENFORCED-at-the-gate vs INCONCLUSIVE-by-
  reachability with named reopen conditions). Complements, does
  not duplicate, the race summary in `web2-api-bug-hunter`.

### Part B — external vetting (clones read-only in `~/workspace/skill-vetting-16nov/`; NOTHING executed)

- **gabrielkoerich/skills** (`solana-security-audit`, 66-vector
  A–J taxonomy + 3,427-line patterns reference): **NO LICENSE
  file anywhere in the repo → unclear license → reference only,
  nothing copied** (Remotion precedent). Taxonomy re-derived in
  our own words.
- **agentic-reserve/magic-roullete** (`.agents/skills/solana-
  security-auditing`, classic Sealevel checklist): project repo,
  **no LICENSE** (only an unrelated frontend-design LICENSE.txt)
  → reference only.
- **solana-foundation/solana-com** `security.md`: official
  program+client checklist, read first-hand as reference.
- **inerthel-agi/security-hardening**: **Apache License 2.0**
  (LICENSE, with LICENSE-docs.md confirming repo-wide coverage)
  → its webhook control list + §9 test-suite shape **adapted**
  into the house webhook skill, with attribution in the skill.
- **shuvonsec/claude-bug-bounty**: MIT LICENSE, but the repo is a
  full executable toolkit (`install.sh`, ~50 tools incl.
  credential-attack/spray tooling) — **nothing executed or
  installed**; only the `graphql-audit` SKILL.md prose was read,
  for the duplication judgment below.

### Installed from Part B

- **`solana-program-audit`** (house prose): Sealevel account-model
  audit — framework triage (Anchor/native/Pinocchio), account-
  struct pass, CPI/arithmetic/lifecycle pass, oracle + Token-2022
  pass, economic-invariant pass (donation vs strict equality,
  paired accounting, loss-blind refresh), durable-nonce/upgrade-
  authority pass, off-chain trust boundary. Fills a true gap
  (`move-contract-audit` is Sui/Aptos; `non-evm-l1-audit` is L1
  protocol code, not Anchor programs).
- **`webhook-security-hunter`** (house prose; inerthel Apache-2.0
  material adapted + Lorikeet offensive notes + Relay R2 §7 field
  result): receiver-side forgery probes (downgrade, parsed-body
  verification, unsigned timestamp, dedup races, secret lifecycle)
  and sender-side registration/SSRF probes, incl. the
  no-API-surface → dashboard-only discovery case.

### Skipped — GraphQL standalone skill (duplicate)

`web2-api-bug-hunter` already carries a deep GraphQL playbook
(added 2026-11-14: fingerprinting, introspection, field
suggestions, BOLA-via-structure, aliasing/batching, depth,
injection-via-arguments, auth gaps, subscriptions). The MIT
candidate above overlaps it ~80%. Its marginal deltas —
introspection-bypass encodings (newline / fragment / `__type` /
GET / WebSocket routes) and the graphql-cop automated checklist —
are noted here for a possible future one-paragraph patch to
`web2-api-bug-hunter`; not worth a standalone skill. Verdict
recorded plainly rather than installing filler.

## 2026-11-16 — rigorous-hunt-method (house skill, authored in-house)
Not adopted from outside: distilled from the 16 Nov guided hunts
(NiceHash 5051/5096 gate investigation, Trezor preflight) taught
step-by-step by Rangga's bug-bounty friend and ratified live by Rangga,
who explicitly asked for the method to be saved ("simpen ya... temen
gua 1 hari doang ngajarin") so it survives the teacher leaving.
Covers: evidence-class separation, baseline-before-change, controlled
single-variable experiments with pre-written interpretation tables,
positive-control pairing, proof tiers, corpus-as-exclusion-map,
unvalidated-surface labelling, three-way gate taxonomy
(PASS / FAIL teknis / BLOCKED lingkungan), escalation-over-guessing,
five-criteria surface selection, identifier labelling, and the closing
principle (close with evidence, never force a report).

## 2026-11-17 — three gap skills authored in-house (arsenal upgrade, owner-approved)
From the friend's 7-area curriculum review (16 Nov late): arsenal audit
found 5/7 areas covered, 3 codification gaps. Authored:
- authorization-identity-hunter: actor x object x operation matrix
  method, positive-control discipline, claimed-vs-trusted identity,
  delegation chains. Precedents: NiceHash pools, Ticko R-1, Kiteworks
  KW-FWD-1, Relay RELAY-3.
- browser-ipc-four-trace: the Mozilla four-trace method (CALLER /
  PRINCIPAL / LIFECYCLE / PARENT-SIDE VALIDATION) codified, plus
  send/receive/use staging and process-attribution auditing.
  Precedents: JSActor L2T1/L2T2, Connect 10 screen, S6b.
- ai-agent-security-hunter: LLM apps/agents as trust-boundary systems;
  governing question = can untrusted input move an action, a data
  access, or a privileged tool call. Precedent: MSRC 180669.
Arsenal count: 33 -> 36 skills.

## 2026-11-19 — human-pass checklist distilled into bounty-report-triage
On Rangga's explicit order ("distilasi jadi checklist human-pass
sekarang"), the humanize-skills rulebook (gencharitaci/humanize-skills
by Adem Kurtipek, CC BY 4.0) was read in full (core rules, structural
pass, EN + ID language catalogs, technical mode, voice calibration) and
distilled IN OUR OWN WORDS into a "Human-pass checklist" section of
bounty-report-triage: house rules first (no internal names, fact-lock,
mandated disclosures), rhythm pass, EN surface tells, structural checks
adapted to report genre, ID-language tells, technical-register
protections, injection check, false-positive preserve list. NOT imported
verbatim; no new skill folder created. Labelled UNTESTED at adoption —
first trial is the next live filing draft. Source clone:
~/workspace/humanize-skills-review/.

## 2026-12-02 — Round 9 sweep: 51 community skills adopted after quarantine vetting
On Rangga's explicit order ("cari skill bug bounty lainnya... karantina
dulu, check, aman install gas"; final rule settled by him same evening:
SAFE after full static read = install, no hold category). Twelve repos
were cloned clone-only into ~/workspace/quarantine-skills-2026-12-02/
and static-read file by file; nothing was executed at any point. Two
security-screening stops fired during the install step; the copy was
only executed after Rangga's fresh explicit approval naming the second
stop (23:33 WIB), by the parent directly. Post-copy scan of all 51
folders: zero script/executable files, markdown (+references) only.
Adopted 51: from elementalsouls/Claude-BugHunter (18) hunt-graphql,
hunt-fintech-graphql, hunt-jwt-crypto, hunt-ssti, hunt-nosqli,
hunt-nodejs, hunt-cache-poison, hunt-llm-ai, hunt-rag-vector,
okta-attack, m365-entra-attack, cloud-iam-deep, hunt-grpc,
hunt-subdomain, evidence-hygiene, hunt-api-misconfig, hunt-springboot,
regression-hunting; from 0xnocap/claude-audit-plugin (3, renamed)
audit-slither-triage, audit-adversarial-review, audit-full-pass; from
ADScanPro/Claude-AD (8) ad-methodology, kerberos-attacks, adcs-attacks,
acl-abuse, ad-environment-constraints, ad-opsec-telemetry,
coercion-ntlm-relay, compliance-mapping; from awarexone (6)
web3-bug-classes, web3-poc-foundry, web3-grep-arsenal,
web3-case-study-role-misconfig, web3-hunt-foundation,
web3-hunt-zksync-era; harshdhamaniya mobile-security-skill;
NULL200OK null200ok-bughunter; elementalsouls/Claude-OSINT
osint-methodology; manbamax/pentest-pro-skills (13 cards, marked
"tipis" = distilled summaries) pentest-process, web-injection,
auth-api-security, active-directory, binary-exploitation,
cloud-mobile-iot, code-audit, crypto, post-exploitation,
privilege-escalation, recon, web-architectural, wireless.
Flags recorded at adoption: okta-attack and m365-entra-attack contain
bounded password-spray sections (hard attempt caps, lockout
discipline); regression-hunting is written around an upstream cbh CLI
that was NOT adopted (method transfers, commands do not);
null200ok-bughunter carries an "activation persona" gimmick and heavy
overlap with the individual skills above. REJECTED: MyuriKanao
src-hunter-skill (payload corpus + default-credentials dictionary;
house ban), Evaluris-Solutions claude-active-directory (install.sh +
install_tools.sh auto-setup pattern), Claude-BugHunter's cbh CLI
bundle (executable tooling, never a candidate). Unvetted remainder
(kube-audit-kit scripts, SubhiSec set, further BugHunter/OSINT/
awarexone skills, pentest-pro CTF folders, Sec-88 corpus) went to a
Round 9B read pass the same night. Full record:
~/workspace/quarantine-skills-2026-12-02/ADOPTION-LOG-2026-12-02.md.
Arsenal count: 101 -> 152 skill folders.

## 2026-12-03 — Round 9B: 82 more skills adopted from the previously unvetted remainder
Same pipeline and binary rule as Round 9. The remainder of the
quarantine (117 folders + Sec-88 corpus) was fully static-read;
nothing executed. After the vetting worker hit its own screening stop,
Rangga approved the copy explicitly ("Gas — salin 81 skill Round 9B
sekarang", 00:07 WIB) and the parent executed it. The ready set
proved to be 82 folders, not 81 (the 9B log's own section header
undercounted its BugHunter list by one); copy result ok=82 missing=0
collision=0, post-copy scan zero script/executable files.
Adopted: awarexone remaining 5 (web3-triage-report,
web3-methodology-research, web3-ai-tools [flagged: third-party agent
catalog incl. a credential-stuffing entry], web3-solidity-audit-mcp
[flagged: documents an unvetted external MCP server], web3-start-here
[tipis router]); Claude-OSINT 7 (identity-provider-recon,
org-attack-surface, continuous-exposure-monitoring,
email-domain-security, cloud-saas-exposure,
exposure-risk-quantification, offensive-osint [STRONG FLAGS: found-
credential enumeration sections conflict with house stop-at-proof
credential practice; copied markdown-only, its two benign .py helpers
withheld]); pentest-pro CTF 7 (ctf-malware, ctf-forensics, ctf-crypto,
ctf-misc, ctf-reverse, ctf-web [STRONG FLAG: login brute-force section
keyed to Kali wordlist paths, no wordlist bundled; scripts/ excluded],
ctf-pwn [scripts/ excluded]); Claude-BugHunter 61 (the full hunt-*
methodology set plus vmware-vcenter-attack, enterprise-vpn-attack,
mid-engagement-ir-detection, redteam-mindset [STRONG FLAG: never-ask
mid-engagement doctrine must NOT override Rangga's approval gates],
report-writing, redteam-report-template, bugcrowd-reporting,
triage-validation, bb-methodology [flagged overlap; house
rigorous-hunt-method stays primary], recon-scope-triage, web2-recon,
supply-chain-attack-recon, exploit-completion, hunt-dispatch,
meme-coin-audit, web3-audit, apk-redteam-pipeline [STRONG FLAGS:
found-AWS-key testing + "spray immediately" advice conflicts with
house credential rules], ios-redteam-pipeline); SubhiSec 2
(01-program-selection, 03-threat-modeling-mindmap).
REJECTED in 9B (34): kube-audit-kit (tool-runner + curl|sh setup +
decrypted-Secrets export design), osint-autopilot (executable pipeline
core), hunt-brute-force (credential-attack core), security-arsenal
(payload corpus), bb-local-toolkit and bug-bounty (shallow mega-
duplicates), SubhiSec 28 (duplicates of deeper house/BugHunter skills;
the SubhiSec repo bundle itself also rejected for INSTALL.sh/.ps1 +
arsenal/ payload packs). Sec-88 kept as reference corpus only.
House rules restated by Rangga the same night and governing all of the
above: found credentials are proof-only (never log in, never rummage,
never try them elsewhere); Rangga's approval gates override any
skill's doctrine. Full record:
~/workspace/quarantine-skills-2026-12-02/ADOPTION-LOG-ROUND9B-2026-12-02.md.
Arsenal count: 152 -> 234 skill folders.

## 2026-12-04 — two defect-procedure skills from muse-agent-operations-kit (partial adoption)

Source: [Chisiki1/muse-agent-operations-kit](https://github.com/Chisiki1/muse-agent-operations-kit) v1.9 (2026-12-03), MIT License. Quarantined 4 Dec 2026 at ~/workspace/quarantine-muse-agent-operations-kit-2026-12-04/ on Rangga's order; statically read read-only, never installed or executed.

ADOPTED (methodology rewritten into house skills, faithful condensation, provenance header in each SKILL.md):
- `defect-discovery` — from `defect-discovery-skill.en.md`: Phase 1 (derivation) of a four-phase latent-defect procedure for general code (state transitions, races, persistence, numerics, unbounded growth, idempotency) — behavior tracing as main axis, reading discipline, mechanical enumeration + disposition form gate, defect-class matrix, independent parallel passes with skeptical re-review, dynamic verification, invariant enumeration, candidate gating (§1.5), diagnosticity inventory (§1.6), evidence-linked handoff package, Mode 1/Mode 2, reporting format.
- `defect-fixing-verification-loop` — from `defect-fixing-verification-loop.en.md`: Phases 2–4 — preparation (evidence-linked population, material specification, contract-dependency check, frozen counterexample design gate, no-home-made-gates pass definition), fixing (phase separation, production discipline, proposal-stage adversarial pass), final check (structure-derived population + frame census, differential equivalence, population-aimed adversarial pass, pre-closure attack step, staged convergence + fixed point).

Both source documents were fully read statically by the vetting pass and found clean: pure audit methodology, no exfiltration, no safeguard-weakening, no auto-run/installer content.

NOT ADOPTED (skipped permanently by Rangga's decision, 4 Dec 2026): the kit's main operations documents (`muse-agent-operations-kit.md` / `.en.md`). Reading of the English file was halted by a security prompt-injection stop at ~13% (the file is shaped as an installation instruction set for the receiving agent); per house rule the stop was reported, not routed around, and Rangga decided "kit utama skip". The repo remains in quarantine, untouched and uninstalled.

MERGED (Rangga's instruction, 4 Dec 2026): the two defect skills above were merged into ONE skill, `defect-discovery-fixing-loop` (Phases 1–4 in a single SKILL.md), so the defect loop sits as a single entry alongside the bug-hunting arsenal. The two separate folders were moved to trash (recoverable) the same day.
