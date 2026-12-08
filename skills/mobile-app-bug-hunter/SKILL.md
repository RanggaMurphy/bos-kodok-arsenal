---
name: mobile-app-bug-hunter
description: Use when hunting mobile app bug bounties (Google Play / App Store app scope in Google, Microsoft, Meta-class VRPs, or platform programs) or testing an Android/iOS app for bounty: insecure local storage, exported components, IPC and deep-link flaws, WebView issues, weak transport/pinning as observable behavior, API endpoints exposed by the app, token handling. Android first, iOS second. Trigger on "mobile bounty", "Android app testing", "APK", "MASVS", "MASTG", "deep link", "exported activity", "app's API".
---

# Mobile App Bug Bounty Hunting (Android first, iOS second)

Methodology cherry-picked and rewritten in our own words from the sources
statically audited on 2026-11-12 (see `~/workspace/custom-skills/ADOPTIONS.md`,
Round 2): OWASP MASTG v2 and the OWASP MASVS control taxonomy (both CC BY-SA
4.0). Deepened 2026-11-14 (Round 4) from MASTG v2 pages read first-hand that
day: MASTG-TEST-0028 (deep links), MASTG-TEST-0009 (backups), MASTG-TEST-0027
(WebView URL loading), MASTG-TEST-0334 and MASTG-BEST-0035 (WebView bridges).
The version-specific Android behaviors below are as documented in those
pages; the component-redirection and PendingIntent material reflects
platform-documented behavior and the MASVS-PLATFORM-1 mapping rather than a
single MASTG page re-read in this pass, and the iOS passes were not deepened
in Round 4 (see the iOS paragraph's own limits). **Text only — no crackmes, sample apps, demo code, or tooling from any
source repo was installed or run.** Tools the guide names (Frida-class
instrumentation, proxy tooling, decompilers) are named as methodology; adopting
any specific binary follows the house pipeline (audit pinned source first,
user decides).

This skill feeds the other skills: the app is mostly a *recon and credential
surface* for the API behind it — most payable mobile findings are the
cross-account/API effect proven with the `web2-api-bug-hunter` harness, or an
on-device flaw that reaches another user's data. Static source review of a
protocol/app codebase uses `non-evm-l1-audit` habits.

## Rules of engagement (non-negotiable)

1. **Our devices, our accounts, our app copies.** Test only apps in program
   scope, installed on devices/emulators we control, signed in with our own
   A/B accounts (the same A/B/anonymous harness as the web2 skill). Never
   install or inspect a build obtained outside official stores/program
   channels.
2. **Program rules outrank the guide.** Several VRPs exclude whole classes by
   default (e.g. "SSL pinning absent" alone, jailbreak/root-detection absence,
   findings requiring a rooted device or physical access, tapjacking on
   old OS versions). Read the program's mobile exclusions *before* hunting —
   MASTG is a completeness map, not a payout map.
3. **On-device proof stays on our device.** Demonstrate storage/IPC flaws
   against our own install and our own accounts' data. If a flaw would read
   another app's or another user's data in the wild, the PoC still only ever
   touches our own.
4. **No distribution.** Do not redistribute a target's APK/IPA or decompiled
   code; keep analysis artifacts local, quote only the snippets a report
   needs.

## Workflow

### 1. Recon and triage

- [ ] Program: is the app itself in scope, or only its backend APIs? Mobile
      exclusions list, minimum OS version, whether rooted-device findings
      count, test-account provisions
- [ ] Identity of the build: package/bundle ID, version, store listing vs
      sideloaded build — test the build users actually run
- [ ] Surface split, in payout order: (a) backend API + auth tokens the app
      uses, (b) inter-app surface (exported components, deep links, IPC),
      (c) local storage of tokens/PII, (d) WebViews and hybrid bridges,
      (e) transport behavior
- [ ] MASVS control areas as the checklist skeleton: storage, crypto, auth,
      network, platform interaction, code quality, resilience — work the
      areas in the payout order above, not in document order

### 2. Harness

Two devices/emulators (or one device, two installs/profiles where the OS
allows), accounts A and B, one intercepting proxy profile per account, and a
clean snapshot to reset to. Every API observation is replayed through the
web2 two-account matrix before it is called a finding; every on-device
observation is verified from a *cold start* (fresh process, not the mutated
runtime state) before it is called real.

### 3. Bug-class playbooks

**Backend API via the app (highest yield).** Treat the app as an API client
with leaked documentation: endpoints, parameters, and auth flows the web UI
never exposes. Run the full web2 playbook set (BOLA/IDOR, function-level
auth, mass assignment) with A/B tokens harvested from the app. App-only
endpoints and older API versions pinned in the binary are the classic
duplicate-free zone. *Verify:* the deviating harness cell, replayed from the
proxy history with raw requests — the app is only the discovery vehicle.

Build the map deliberately instead of browsing the app and hoping: inventory
base URLs, versioned path prefixes, feature-flag / remote-config endpoints,
and staging or dev hosts left in the release config (the binary's resources
and string tables are the index). Capture one full pass of the app's flows
through the proxy, then diff against the web client's surface — endpoints
the web never calls are where mobile-only auth gaps live. Treat the classic
client privileges as *testable claims, not assumptions*: mobile clients
often get longer-lived refresh tokens, skipped step-up checks, and static
"attestation" or signature headers — replay A's app-issued token and
headers from the plain web2 harness and observe which checks the server
actually performs for a non-app caller. If the program's scope covers older
app versions, the API versions they pin are in scope too; servers rarely
retire them, and they rarely got the newer auth fixes.

**Insecure local storage.** Inventory what the app persists: shared
preferences / plist & NSUserDefaults, SQLite databases, files on external
storage, keystore/keychain usage and its accessibility class, logs, caches,
clipboard writes, keyboard/autofill caches, backups (whether app data rides
into cloud/device backups). Hunt: session tokens, refresh tokens, PII,
encryption keys stored next to their ciphertext. *Verify:* name the exact
file/store, the protection (or absence) on it, and whose data it holds —
A's store read in A's context is by-design; the finding is an *access path*
(other app, backup extraction, world-readable location) or a token that
outlives logout/password change.

Extraction order — work the channels in rising attacker-cost order and
name the channel each artifact came from in the report. (1) *Static flags
first:* `android:allowBackup`, a custom `backupAgent`, the exclusion files
(`fullBackupContent` on API ≤ 30, `dataExtractionRules` on API ≥ 31),
`debuggable`. (2) *Backup channel — no root needed:* Auto Backup is on by
default for apps targeting API 23+ and ships nearly all app-private files
(up to ~25 MB per app) into the user's cloud backup; exercise the app's
functions, take a backup on our own device/account, and unpack it
(MASTG-TEST-0009). On Android 12+ the extraction rules split *cloud-backup*
from *device-transfer* — test both channels; an exclusion written for one
does not automatically cover the other. (3) *Shared/external storage* the
app writes to — downloads, media, exported files, and anything a bridge or
share flow drops there even when the app's own prefs look clean.
(4) *Residue:* logs, clipboard, keyboard caches, recent-task screenshots.
(5) *Private sandbox* via `run-as` (debuggable builds) or our own rooted
test device — highest cost, and findings that only work here often die on
the program's root/physical-access exclusions; check that before investing
the time. One decisive detail when judging an "encrypted" store: platform
keystore keys do **not** ride into backups, so ciphertext extracted from a
backup either is plaintext in disguise or its key was stored alongside it —
both are findings; properly key-wrapped ciphertext that stays undecryptable
is not.

**Exported components & IPC (Android).** Enumerate exported activities,
services, receivers, and content providers from the manifest. For each:
can an arbitrary app (write a throwaway caller app with no permissions)
invoke it, pass it parameters, and reach a privileged action or data?
Providers: path-permission gaps, SQL injection in provider queries,
grant-URI-permission leaks. Intents: implicit-intent hijack, intent
redirection (a component forwarding attacker extras into a privileged
component). *Verify:* our permissionless caller triggers the effect on our
device, cold start, with the target signed in as A.

Method per component. Enumerate from the *shipped* (merged) manifest, not
just the app module — SDKs merge their own exported components into the
final app, so the shipped manifest plus `dumpsys package` is the only
honest inventory. Mind the version rule: since Android 12 a component with
an intent filter must declare `android:exported` explicitly; in older
targets an intent filter alone made it exported by default — read the
target SDK before assuming either way. For each exported component ask, in
order: (a) *Caller check* — does it verify who is calling (signature-level
permission, caller UID), or is any installed app served? (b) *Input trust* —
which extras and URIs does it consume, and do they reach a sink: a provider
query built by concatenation (SQLi), `openFile` on a caller-supplied path
without canonicalisation (traversal out of the private directory), a
FileProvider whose path config is broader than the files it means to share,
a URL handed to a WebView (chains into the deep-link/WebView playbooks)?
(c) *Redirection* — does it re-dispatch an attacker-supplied `Intent` (a
nested intent extra, or an `intent://` URI it parses and launches)? A
forwarder turns our unprivileged call into the *target app's own identity*
reaching its non-exported components — the escalation that makes this class
pay; watch for URI grant flags (`FLAG_GRANT_READ/WRITE_URI_PERMISSION`)
surviving the re-dispatch, which hand the receiver live access to provider
URIs it could never address directly. (d) *PendingIntents handed out* — a
mutable PendingIntent given to another app lets the receiver fill in the
fields the creator left unspecified before it fires with the creator's
identity; check what the base intent leaves blank. Providers get one extra
pass: `readPermission` and `writePermission` are separate gates,
`pathPermission` can widen or narrow access per path, and
`grantUriPermissions` plus one leaked content URI is an access path even
when the provider itself is not exported.

**Deep links / universal links.** Map every scheme and app-link the app
claims. Test: which links land in an authenticated context, parameter
injection into the target screen (open-redirect chains, account-linking
CSRF via deep link, token leakage to a handler page), verification gaps in
Android App Links / iOS universal links (host claims the app accepts
without proper asset-file validation where the program counts it), and
scheme collisions with other apps. *Verify:* a link opened from a *different*
app (browser/notes) drives the target app into the unexpected state with
A signed in.

Verification failure catalogue (MASTG-TEST-0028). An https link is an
*App Link* only if verification actually succeeded; everything else is a
claim any installed app can contest. Check per host: `autoVerify` missing
entirely (the link was never verified — another app can register the same
host and intercept or win the prompt); the Digital Asset Links file
(`/.well-known/assetlinks.json`) missing, served over plain HTTP, invalid
JSON, or not naming this package and signing fingerprint; a redirect
anywhere in the host chain (apex → www counts — the system refuses to
verify through redirects); subdomain gaps (every host in the filter needs
its own valid file; a wildcard host needs the file at the root domain);
and partial states — read the *device's* verification state
(`pm get-app-links`) rather than trusting the manifest, since a domain can
sit in a legacy/failed state while the XML looks correct. Version shape:
before Android 12, one non-verifiable link could undermine verification
for the app's links generally; from Android 12 a generic web intent goes
to the browser unless the domain is approved for the app. Two enumeration
traps: multiple `<data>` elements in one intent filter *merge* — schemes,
hosts and paths combine as a cross-product, so the effective link set is
wider than any single line suggests; and custom schemes have no ownership
at all, which is why a custom-scheme OAuth or magic-link callback is an
interception finding (any app can claim the scheme and receive the code),
not a quirk. Finally, verification says nothing about the *handler*: trace
`getIntent().getData()` consumers in the receiving activity — parameters
are fully attacker-controlled, and the sink that pays is usually
downstream: a `url` parameter fed to `loadUrl` chains straight into the
WebView playbook, a reflected parameter is XSS in the WebView's context,
and a token parameter bounced to a web landing page leaks the token to
whoever hosts or logs that page.

**WebViews and hybrid bridges.** For each WebView: JavaScript enabled,
file/content access flags, bridge objects exposed to page JS, navigation
policy (does it follow links to arbitrary origins while keeping the bridge?),
and whether remote content can reach native capabilities. The classic chain:
attacker-controlled page loaded in the app's WebView calls the bridge →
native action or token exposure. *Verify:* our own hosted page, loaded via
the app's normal flow, invokes the bridge — no third-party content involved.

Bridge escalation reasoning (MASTG-TEST-0334, MASTG-BEST-0035). The bridge
*mechanism* sets the severity before any testing: the legacy
`addJavascriptInterface` injects the object into **every frame — iframes
included — with no origin control**, and the app cannot reliably learn
who is calling from the page's current URL (redirects and frame navigation
make the reported URL diverge from the executing origin); only methods
annotated `@JavascriptInterface` are exposed on API 21+, so check the
target level before assuming the whole object is reachable. The modern
`addWebMessageListener` is origin-allowlist-based — the real boundary;
note which mechanism the app uses before rating anything. Escalation is
then a reachability problem: enumerate every road by which attacker JS
can run in that WebView — (1) any XSS in any first-party page the WebView
loads; (2) navigation-policy gaps: once a `WebViewClient` is set, all
navigation stays inside the WebView unless the app's
`shouldOverrideUrlLoading` deliberately hands URLs off, and allow-lists
matched by substring/prefix, or pages kept in-WebView for UX (help
centers, ad/partner content, user-shared links), put foreign origins in
the bridged context (MASTG-TEST-0027); (3) the deep-link road — a link
parameter loaded via `loadUrl` lands attacker content in the bridged
WebView in one tap; (4) cleartext or unpinned loads (see transport).
Then grade the exposed methods: token/credential getters, file read/write
helpers, and generic dispatchers (one method invoking arbitrary actions
by name) are the crown jewels; narrow single-purpose methods are usually
informational. File-access flags multiply everything — JS plus
`setAllowFileAccessFromFileURLs` / `setAllowUniversalAccessFromFileURLs`
turns a `file://` page into a reader for the app's private files, and
content-provider access from WebView pages deserves the same suspicion.
Also check whether the bridge is removed before untrusted content loads,
and whether WebView debugging is enabled in the release build (device +
cable = a JS console inside the app's context).

**Transport and pinning — as behavior, not checklist.** Observe: cleartext
endpoints still called, TLS errors accepted anywhere (custom trust managers,
hostname verifiers), tokens sent to third-party hosts (analytics/ads SDKs
receiving auth headers), and whether pinning exists *and is fail-closed*.
Per program rules, "no pinning" alone is usually informational; the finding
is the exploitable behavior (a MITM on our own device, with our own CA,
actually reading/modifying A's traffic to a sensitive endpoint).

Pinning test reality: judge pinning per *host* and per *stack*, not per
app. The main API may pin while analytics/crash/SDK hosts, older API
hosts, and update/config endpoints do not; and WebView traffic runs on the
WebView's own network stack, not the app's HTTP client — a pinned API says
nothing about WebView requests, and vice versa. The behaviors that pay are
the fail-open ones: a TLS error proceeded past on any code path, silent
fallback to cleartext for a subset of endpoints, a pin set so broad (any
cert from a large public CA set) that it excludes nobody. Bypassing
pinning on our own device in order to *see* the traffic is recon
methodology, not a finding — never report the bypass; report what the
traffic shows, proven through the web2 harness.

**Auth/session on device.** Token lifetime vs logout and password change,
biometric unlock that merely hides a UI while the token stays valid for API
replay, account switching residue (A's data visible after B signs in on the
same device), clipboard/pasteboard leakage of OTPs and tokens.

**iOS-specific passes.** URL-scheme and universal-link behavior above;
keychain accessibility classes (`whenUnlockedThisDeviceOnly` vs looser) as
observable via backup/sharing behavior; pasteboard reads/writes; app-group
shared containers readable across the vendor's app family; custom keyboards
and share extensions inheriting the parent app's session.

### 4. Evidence and report

- Static claims: package/version, the manifest/decompiled snippet, and the
  MASVS area it maps to
- Dynamic claims: cold-start reproduction steps, the caller app / link /
  page used, and the observed effect with A's vs B's data kept clearly apart
- API claims: full request/response pairs per the web2 skill
- Impact stated as the realistic attacker position ("any installed app, no
  permissions" / "a link the victim taps once" / "physical access required"
  — the last usually kills it; say so honestly)
- **Submission is the user's action** — deliver paste-ready text (house rule)

## Kill signals

- Program's mobile exclusion list names the class (pinning absent, root
  detection absent, outdated-OS-only) → kill without arguing
- Requires physical access, an already-compromised device, or a malicious
  app the victim must install *and* grant dangerous permissions → downgrade
  or kill per the program's model
- Storage finding holds only data the user typed and the app owns, with no
  cross-app/backup path → by-design, record and move on
- API deviation reproduces in the plain web2 harness → it is a web finding;
  file it once, under the stronger surface

## References

- OWASP MASTG — https://github.com/OWASP/mastg (test IDs `MASTG-TEST-*` are
  a good naming scheme for probe notes); rendered at https://mas.owasp.org
- OWASP MASVS — https://github.com/OWASP/MASVS (control taxonomy)
- Round 4 pages (mas.owasp.org): MASTG-TEST-0028 (deep links),
  MASTG-TEST-0009 (backups), MASTG-TEST-0027 (WebView URL loading),
  MASTG-TEST-0334 (native code exposed through WebViews), MASTG-BEST-0035
  (origin-scoped messaging over legacy JS bridges)
- Companion skills: `web2-api-bug-hunter` (the API harness most findings
  land in), `identity-sso-bug-hunter` (token/SSO flaws the app exposes)
