# SKILL ROUTING — lane → specialist skill map

Purpose: no adopted skill sits unused. At the start of every hunt, each lane in
the hunt's SURFACES.md is mapped to the specialist skill(s) below (Rangga's
standing order, 1 Dec 2026, reaffirmed 3 Dec 2026). Primary = run the lane
under it. Support = read alongside when the lane deepens.

FULL-ARSENAL RULE (Rangga, 3 Dec 2026 20:08): the mapping sweep covers the
WHOLE installed arsenal for EVERY project, not just Keeper and not just the
habitual few skills. When writing a SURFACES.md, actively search the skill
catalog for lane-shaped specialists beyond the standard set (protocol skills
like hunt-saml / hunt-jwt-crypto / hunt-websocket, platform skills like
browser-ipc-four-trace / mobile-security-skill, class skills like crypto /
deserialization / supply-chain) and map every one that fits. A lane mapped
only to the generic defaults is an incomplete tranche 0.

Priority order (Rangga, reaffirmed 3 Dec 2026): hunt lanes run Critical first,
then High, Medium, Low — never the reverse. SURFACES.md lists the highest-impact
classes first; Low lanes open only after the Critical/High surfaces above them
are exhausted or denied-clean.

DEFECT LOOP (added 4 Dec 2026, Rangga's order): `defect-discovery-fixing-loop`
is part of this same arsenal, not a side collection. On any code-audit lane,
map it alongside the security skills: the security skills hunt vulnerabilities
in the code, this loop hunts correctness defects (state transitions, races,
persistence, numerics, unbounded growth, idempotency) in the same code, through
its four phases (derivation → preparation → fixing → final check). Rangga,
4 Dec 2026: "jangan lupa dipake skillnya semua arsenal buat bug sama defect
itu" — a code lane mapped without the defect loop where it fits is an
incomplete mapping.

Standing overrides (beat any skill's own doctrine):
- rigorous-hunt-method governs every serious hunt; bb-methodology is support
  only, hunt-dispatch is a router, neither replaces it.
- Rangga's approval gates always win (redteam-mindset's never-ask doctrine is
  void here). Found credentials are proof-only: never log in, never rummage,
  never test them elsewhere (apk-redteam-pipeline / offensive-osint sections
  saying otherwise are void here).
- Spray/brute sections anywhere are bounded by house discipline: own lab
  accounts, minimal attempts, lockout respected (okta-attack, m365-entra-attack
  caps; enterprise-vpn-attack ≤2 attempts).

## Method / recon / triage
- Method: rigorous-hunt-method (primary); bb-methodology, hunt-dispatch (support)
- Recon: bounty-recon + web2-recon (primary); recon-scope-triage, org-attack-surface,
  identity-provider-recon, continuous-exposure-monitoring, osint-methodology,
  offensive-osint (flagged), supply-chain-attack-recon (support)
- Program choice: bounty_program_prepass + 01-program-selection (scoring rubric)
- Planning: 03-threat-modeling-mindmap
- Triage/report: bounty-report-triage + triage-validation (primary);
  report-writing, bugcrowd-reporting, bugbounty-report-triage... (support:
  redteam-report-template for client deliverables), evidence-hygiene
- Submission: bounty_submission_delivery_check; regression-hunting (method only,
  its cbh CLI is not installed)

## Web / API lanes
- XSS: hunt-xss; DOM side: hunt-dom, client-side-browser-bug-hunter; hunt-html-injection
- SQLi: hunt-sqli; NoSQL: hunt-nosqli; injection-bug-hunter (house, support)
- SSRF: hunt-ssrf + ssrf-bug-hunter; XXE: hunt-xxe + xxe-bug-hunter
- AuthZ/IDOR: authorization-identity-hunter (house, primary) + hunt-idor
- AuthN bypass: hunt-auth-bypass; ATO: hunt-ato; MFA: hunt-mfa-bypass;
  forgot-password: hunt-forgot-password; session: hunt-session; captcha: hunt-captcha-bypass
- OAuth: hunt-oauth; SAML/SSO: hunt-saml + identity-sso-bug-hunter; JWT: hunt-jwt-crypto
- GraphQL: hunt-graphql; fintech: hunt-fintech-graphql
- SSTI: hunt-ssti; Node/prototype pollution: hunt-nodejs; Laravel: hunt-laravel;
  Next.js: hunt-nextjs; ASP.NET: hunt-aspnet; Spring: hunt-springboot; SharePoint: hunt-sharepoint
- Cache: hunt-cache-poison; CSRF: hunt-csrf; CORS: hunt-cors
- HTTP transport: hunt-http-smuggling + http-transport-hunter; host header: hunt-host-header
- Race: hunt-race-condition + race-state-machine-hunter
- File upload: hunt-file-upload; LFI/path: hunt-lfi + file-path-trust-boundary
- RCE: hunt-rce; deserialization: hunt-deserialization + deserialization-bug-hunter
- Business logic: hunt-business-logic + business-logic-bug-hunter
- WebSocket/realtime: hunt-websocket + realtime-protocol-hunter; gRPC: hunt-grpc
- API misc: hunt-api-misconfig, hunt-shadow-api, hunt-spa-api, api-parser-differential-hunter,
  web2-api-bug-hunter
- LLM/AI apps: hunt-llm-ai, hunt-rag-vector + ai-agent-security-hunter
- Misc/exceptional/source-leak/clickjacking/open-redirect: hunt-misc,
  hunt-exceptional-conditions, hunt-source-leak, hunt-clickjacking, hunt-open-redirect
- Subdomain: hunt-subdomain

## Infra / cloud / enterprise
- Cloud IAM: cloud-iam-deep; cloud misconfig: hunt-cloud-misconfig;
  exposure: cloud-saas-exposure, email-domain-security, exposure-risk-quantification
- K8s: hunt-k8s; TLS/network: hunt-tls-network; LDAP: hunt-ldap; NTLM info: hunt-ntlm-info
- AD: ad-methodology (primary) + kerberos-attacks, adcs-attacks, acl-abuse,
  coercion-ntlm-relay, ad-environment-constraints, ad-opsec-telemetry, compliance-mapping;
  pentest-pro active-directory (tipis support)
- Enterprise appliances: enterprise-infra-hunter + vmware-vcenter-attack, enterprise-vpn-attack
- CI/CD: hunt-cicd + cicd-bug-hunter; webhooks: webhook-security-hunter
- Google/Cloud VRP: google-vrp-hunter, cloud-vrp-bug-hunter
- Mid-engagement IR: mid-engagement-ir-detection (red-team engagements, not bounty)

## Web3 / audit
- Method: agentic-bug-hunter-web3 + web3-hunt-foundation, web3-methodology-research,
  web3-start-here (router), web3-bug-classes, web3-grep-arsenal
- Audit passes: audit-full-pass, audit-adversarial-review, audit-slither-triage,
  web3-audit, meme-coin-audit, web3-case-study-role-misconfig
- PoC: web3-poc-foundry; reporting: web3-triage-report
- Tooling catalogs (reference): web3-ai-tools, web3-solidity-audit-mcp (external MCP unvetted)
- House specialists stay primary in their niches: bsc-contract-audit, solana-program-audit,
  move-contract-audit, non-evm-l1-audit, erc4337-account-abstraction-audit,
  evm-fuzzing-economic-attacks, safe-module-audit, webauthn-passkey-verifier-audit,
  mtproto-crypto-audit, quote-order-binding-hunter; zksync: web3-hunt-zksync-era

## Mobile
- mobile-security-skill (MASTG pipeline, primary for Android/iOS audits);
  mobile-app-bug-hunter (house, support); apk-redteam-pipeline (flagged),
  ios-redteam-pipeline

## CTF (own lane, not bounty)
- ctf-web, ctf-pwn, ctf-crypto, ctf-reverse, ctf-forensics, ctf-malware, ctf-misc

## Pentest-pro distilled cards (tipis, quick reference only)
pentest-process, web-injection, auth-api-security, binary-exploitation,
cloud-mobile-iot, code-audit, crypto, post-exploitation, privilege-escalation,
recon, web-architectural, wireless — never a lane's primary; the deep skill
for the lane governs.

## Null200ok
null200ok-bughunter: field-intel reference (§13) only; heavy overlap, persona
gimmick ignored.

## Hunt tools (installed binaries — added 6 Dec 2026)
Full inventory, paths, versions, smoke tests and use fences: the
`hunt-tools` skill (~/workspace/custom-skills/hunt-tools/SKILL.md).
Tranche-0 mapping cites tools alongside skills per lane:
- Subdomain/asset discovery (recon lanes): subfinder v2.17.0
- Template-based checks (recon aid ONLY, manual validation mandatory,
  per-program scanner rules govern): nuclei v3.11.1 + templates v10.5.4
- Intercepting proxy work: caido-cli v0.60.0 (headless server) and
  mitmproxy 12.3.1 (scriptable, pure CLI); Burp Suite Community
  2026.3.3 (JAR; GUI needs a display, headless modes work)
- Packet captures: tshark 4.2.2 (apt package — ephemeral across VM
  swaps; recovery command in the hunt-tools skill)
- Binary/firmware reverse lanes (ctf-reverse, mobile native, desktop):
  Ghidra 12.2 headless analyzer (needs the bundled JDK 25)
- IDA: NOT available (Free edition licence bars commercial use —
  SKIPPED-COMMERCIAL, see quarantine manifest)
