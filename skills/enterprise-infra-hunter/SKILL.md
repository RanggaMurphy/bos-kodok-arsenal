---
name: enterprise-infra-hunter
description: "Reference matrix for internet-exposed enterprise infrastructure in bounty scope: Microsoft 365/Entra ID (tenant discovery, AADSTS semantics, enumeration differentials), VMware vCenter/Workspace ONE (version fingerprint → CVE matrix), SSL VPN appliances (Cisco ASA, Fortinet, Citrix NetScaler, Palo Alto, Pulse/Ivanti, SonicWall, F5), SharePoint on-prem (version/build → patch state, anonymous endpoint matrix), and NTLM Type-2 AD-topology disclosure. Use when recon surfaces any of these products on an in-scope asset. Posture is bounty, not red-team: fingerprint, version-gate, prove the minimum — credential attacks stay inside the program's attempt rules."
---

# Enterprise Infrastructure — Fingerprint → Version → Proof

These products rarely appear in web-app programs, but when a wildcard or
infra scope includes them they carry the highest density of known,
version-gated, pre-auth issues. The method is always the same:
**fingerprint the exact build → map to the CVE/patch matrix → prove
exposure with the least invasive check that settles it.** A version
match is a lead; output is proof.

## 1. Microsoft 365 / Entra ID

Tenant discovery per owned domain (domains may share or split tenants —
test each): tenant ID, federation type (`Managed` = cloud-only auth;
`Federated` = ADFS, different surface), SharePoint presence, admin-consent
endpoint exposure.

AADSTS semantics (the codes are the oracle — Microsoft returns these
only AFTER credential validation where noted):

| Code | Meaning | Reading |
|---|---|---|
| 50034 | user does not exist | enumeration answer: no |
| 50126 | invalid username/password | user EXISTS |
| 50053 | account locked (Smart Lockout) | pre-existing state — do not retry |
| 53003 | Conditional Access blocked | **password was VALID** |
| 50076 / 50079 / 50158 | MFA / strong auth / external auth required | **password was VALID** |
| 530003 | device state required | **password was VALID** |
| 65001 | consent required | app issue, not auth |
| 700016 | app not in tenant | wrong tenant |
| 90002 | tenant does not exist | — |

Enumeration status (re-verify before relying — Microsoft hardens these):
- HARDENED (tenant-level only, no user differential): `getuserrealm.srf`,
  `GetCredentialType` (returns AADSTS1659001 without a session),
  `autodiscover.json` (identical 200/body for any address).
- STILL DIFFERENTIAL (as of the source's May 2026 re-verification):
  OneDrive personal-site check — `GET /personal/<user>_<domain>_com/
  _layouts/15/onedrive.aspx` on `<tenant>-my.sharepoint.com`: **302/200
  ≈ user exists, 404 = does not**. Zero authentication attempts → zero
  lockout impact. Caveats: needs SharePoint provisioned; licensed users
  only (false negatives for unlicensed/shared mailboxes).

Attempt discipline (binding): Smart Lockout's counter is shared across
ALL flows (ROPC + SAML + IMAP + EWS + SMTP + device-code); defaults trip
at 10 failures/10 min. House cap: **≤2 attempts per user per engagement,
1 preferred** — with 1 attempt you mathematically cannot cause a
lockout, and any 50053 you observe is pre-existing (report it as
observed state, never deepen it). Any credential testing follows the
program's own rules first; where the program is silent, this cap rules.

## 2. VMware vCenter / Workspace ONE / Aria

Fingerprint (mostly anonymous):
- `GET /sdk/vimServiceVersions.xml` — build info
- `/ui/login` page source — build string; `/api/appliance/system/version`
- TLS cert SANs (`vcenter`, `vsphere`, `vcsa`); `/websso/SAML2/Metadata`,
  `/sso-adminserver/sdk/vsphere.local` — SSO/domain disclosure
- Workspace ONE: `/SAAS`, `/SAAS/auth`; Aria: `/vco`, `/lcm/api/v1`;
  Horizon: `/portal`

CVE matrix (external pre-auth, build-gated — map build → advisory):
- CVE-2021-21972 vCenter ≤6.7/7.0 pre-build: vRealize plugin
  `/ui/vropspluginui/rest/services/uploadova` unauth file upload → RCE.
  Detection only: 405 = endpoint present/vulnerable era, 404 = removed,
  401 = patched. Never execute the upload without explicit RCE sign-off.
- CVE-2021-21985 vSAN Health plugin pre-auth RCE (6.5/6.7/7.0 pre-build);
  CVE-2021-22005 analytics pre-auth file upload.
- CVE-2023-34048 vCenter 7/8: DCE/RPC pre-auth heap OOB write → RCE
  (patched Oct 2023); CVE-2023-20892 use-after-free same service.
- CVE-2022-22954 Workspace ONE Access: pre-auth SSTI → RCE. Two-stage
  discipline: Stage A baseline reachability only; Stage B (only with
  explicit sign-off) must return a **unique canary + `uid=` output absent
  from the baseline** — a bare `uid=` string is not confirmation.
  CVE-2022-31656/31659: Workspace ONE SSRF + auth-bypass chain.
- CVE-2023-20887 Aria Operations for Networks: pre-auth command injection.
- CVE-2024-37085 ESXi: AD "ESX Admins" group auto-admin (config issue,
  needs AD context — usually out of external bounty reach).
- ESXi OpenSLP history: CVE-2020-3992, CVE-2019-5544 (pre-auth RCE).
- `/mob` Managed Object Browser: 401 = healthy; 200 anonymous = exposed
  object tree (VMs, hosts, sessions).
- Credential discipline: `administrator@vsphere.local` locks at ~3
  attempts — ONE high-confidence attempt maximum, or none.

## 3. SSL VPN / remote-access appliances

Fingerprint by cookie/banner: Cisco `webvpn=` + `+CSCOE+` paths ·
Fortinet `SVPNCOOKIE=` + `/remote/login` · Citrix `NSC_AAA=`/`NSC_USER=`
+ `Server: NetScaler` · Palo Alto GlobalProtect `PHPSESSID=` +
`/global-protect/login.esp` · Pulse/Ivanti `DSAuthSession=` +
`/dana-na/auth/url_default/welcome.cgi` · SonicWall `swap=` + `/cgi-bin/
welcome` · F5 `BIGipServer*`/`MRHSession=` + `/my.policy`.

Pre-auth CVE matrix (version-gated; nuclei templates exist for most —
a template hit is a lead, the response body is the proof):
- Cisco ASA: CVE-2018-0296 path traversal (translation-table →
  `portal_inc.lua`); CVE-2020-3452 file read via
  `/+CSCOE+/files/file_name.html?Filename=...` (retrievable files can
  reveal local users); CVE-2023-20269 SSL-VPN auth bypass (needs valid
  creds + group — usually out of bounty reach).
- Fortinet: CVE-2018-13379 `/remote/fgt_lang?lang=/../../../..//////////
  dev/cmdb/sslvpn_websession` — the most reliably fingerprintable file
  read (response contains session data if vulnerable; read the minimum,
  never harvest credentials); CVE-2022-42475 / CVE-2023-27997 /
  CVE-2024-21762 heap/OOB pre-auth RCE family; CVE-2024-55591 admin
  websocket auth bypass.
- Citrix NetScaler: CVE-2019-19781 (`/vpn/../vpns/cfg/smb.conf`
  traversal → RCE chain); CVE-2023-3519 pre-auth RCE; CVE-2023-4966
  "Citrix Bleed" memory disclosure → session-token theft (crafted Host
  on the OIDC discovery path); CVE-2022-27518 (SAML-configured) RCE.
- Pulse/Ivanti, Palo Alto, SonicWall, F5: fingerprint the build first,
  then check the vendor advisory for that exact build — these fleets
  patch unevenly and version is everything.

## 4. SharePoint on-prem

Fingerprints: headers `SPRequestGuid`, `X-MS-InvokeApp`,
`X-SharePointHealthScore`, `MicrosoftSharePointTeamServices: 15.0.0.0`;
paths `/_layouts/15/` (SP2013+), `/_vti_bin/`, `/_api/`, `/_catalogs/`.
Version leaks anonymously: `/_vti_inf.html` (FPVersion), `POST
/_api/contextinfo` → `LibraryVersion` (full build), `start.aspx` body.

Patch-state reality: SP2013 EoL 2023-04-11 (final build 15.0.5545.1000)
— every later CVE is permanently unpatched there; SP2016/SP2019 EoL
2026-07-14. Build → CVE mapping is the whole game.

Anonymous-endpoint matrix (walk once, note what answers):
`/_vti_inf.html` version · `/_api/contextinfo` digest + build ·
`/_layouts/15/ToolPane.aspx?DisplayMode=Edit` (ToolShell sink) ·
`/_layouts/15/Picker.aspx` (SafeControl reflection) · `/_vti_bin/
Authentication.asmx` (legacy SOAP `Login` — the forgotten-auth surface:
accepts Forms credentials even when the branded UI has lockout; treat
any testing under §1's attempt discipline) · `/_api/$metadata` ·
`/_catalogs/*`.
- **ToolShell CVE-2025-53770 preconditions** (all three): anonymous 200
  on ToolPane.aspx Edit mode + signed-only ViewState
  (`__VIEWSTATEENCRYPTED=""`) + anonymous FormDigest via contextinfo.
  Full treatment lives in the ASP.NET section of
  `stack-specific-surfaces`.
- NTLM dual-auth farms: see §5 — the Type-2 leak discloses the parent
  forest, which is topology disclosure programs do sometimes accept.

## 5. NTLM / Negotiate information disclosure

Signal: anonymous `WWW-Authenticate: NTLM` or `Negotiate` on IIS /
SharePoint / Exchange (`/_api/web/CurrentUser`, `/EWS/Exchange.asmx`,
`/owa/`, `/Autodiscover/`, ActiveSync, WSUS).
Method: send a standard NTLMSSP Type-1 anonymously over a KEEP-ALIVE
connection (one-shot curl usually closes before the Type-2 arrives —
use Burp Repeater with keep-alive or a raw socket), base64-decode the
Type-2 challenge, parse the TargetInfo AV_PAIRS:
`1` NetBIOS computer name · `2` NetBIOS domain · `3` DNS computer FQDN ·
`4` DNS domain (the AD domain) · `5` DNS tree (forest root) · `7`
timestamp · `9` target name.
Reading: a default `WIN-XXXXXXXXXXX` hostname signals rushed
provisioning; the DNS tree name can reveal the target sits INSIDE a
parent corporate forest (topology disclosure). Severity calibration:
internet-exposed + default hostname + forest disclosure ≈ Medium;
named-server + forest ≈ Low–Medium; intranet-only = Informational.
The leak is protocol-intended behaviour — the finding is the exposure
context, so the report must carry that context, not just the decode.

## Cross-cutting ROE

- Internet-exposed instances only, and only where the program's scope
  actually includes the asset — enterprise infra is frequently carved
  out of web programs; check scope literally before touching it.
- Detection-grade probes first; exploit-grade steps (uploads, SSTI
  execution, file reads beyond a fingerprint line) need the program to
  allow them or an explicit go. Real session/credential material found
  in a response is never harvested — one redacted sample proves it.
- Okta-specific material was NOT banked: the source file for it tripped
  a safety check during review on 2026-11-18 and its content was not
  used. Okta surfaces route through `identity-sso-bug-hunter` until a
  clean source is reviewed.

---
*Provenance: patterns distilled 2026-11-18 from the public
Claude-BugHunter bundle (elementalsouls, MIT) and the vendor advisories
it cites, rewritten in house method. Unverified against a live target
at adoption; validate on first use.*
