---
name: mtproto-crypto-audit
description: Use when analysing the security of MTProto 2.0 or another bespoke encrypted-messaging protocol — auth-key/DH exchange validation, msg_key/msg_id/seqno receive-path checks, secret-chat key lifecycle and re-keying — for the Telegram bug bounty protocol lane. Spec-invariant-driven, implementation-first: hunt omitted or mis-ordered validation checks in official open-source clients, prove locally or on Telegram's test DCs with own test accounts only. Trigger on "MTProto", "Telegram protocol audit", "secret chat crypto", "auth key exchange", "messaging protocol analysis", "protocol tier Telegram".
---

# MTProto / Encrypted-Messaging-Protocol Security Analysis

For Telegram's protocol lane: the program (see
`~/workspace/telegram-pass/PROGRAM.md`) pays up to **$100,000+** for
"vulnerabilities or design flaws in the protocol which could realistically
result in unauthorized access to user data." That tier is real but it is
**not** where this house's proven edge is (web/API access control +
injection). Treat every pass under this skill as a **time-boxed
exploration with low hit probability**, never as a promised tier.

**The one-sentence doctrine of this lane:** nobody wins here by breaking
AES-256, SHA-256, RSA, or 2048-bit Diffie-Hellman head-on. Every
bounty-relevant MTProto result on public record was an **omitted,
mis-ordered, or incompletely enforced validation check** — in a client,
in the key-exchange state machine, or in the gap between the written
spec and a deployed implementation. This skill is a machine for finding
the next one of those, and for killing everything else fast.

Methodology assembled 2026-11-14 from primary sources only: Telegram's
own spec pages and the peer-reviewed MTProto corpus. Full annotated
bibliography in `SOURCES.md` next to this file. Nothing was installed
or run against Telegram systems to produce this skill.

Pairs with `~/workspace/telegram-pass/PROGRAM.md` (program card — scope,
non-qualifying list, submission template, dup rule; check it before
every pass) and `client-side-browser-bug-hunter` / the web skills for
everything that is *not* protocol (see "When NOT to use").

## When to use / when NOT to use

**Use when:**
- The target is MTProto itself: the auth-key creation exchange, the
  MTProto 2.0 record layer (msg_key / msg_id / seqno / salt / session),
  transports, temporary-key PFS binding, or the secret-chat E2E layer
  (DH, re-keying, layers).
- Auditing official open-source client code (TDLib, Telegram Desktop,
  Telegram Android) *for its protocol-validation behaviour* — i.e. does
  the code perform every check the spec and Security Guidelines mandate,
  in the mandated order?
- Screening a protocol-flavoured candidate for the Telegram program:
  is it in scope, is it already in the academic corpus, is the impact
  "unauthorized access to user data" in Telegram's sense?

**Do NOT use when:**
- The bug is web/API/client-logic (IDOR, XSS, CSRF, Mini App bridges,
  portal flaws) → the web skills and Telegram Pass 1 (`TEST_PLAN.md`)
  own that surface. This skill explicitly does not cover it.
- The flaw is in a **third-party** client (Telethon, Pyrogram, GramJS,
  MadelineProto, unofficial apps). Telegram's program puts third-party
  malpractice out of scope — such findings go to that project, not to
  security@telegram.org. (Third-party breaks are still dup-map gold:
  they mark the invariants that break in the wild.)
- Native memory-corruption in clients (rlottie-style RCE etc.) — a
  different discipline, out of this skill and out of the house lanes.
- You would need formal computational cryptanalysis of the deployed
  design as a whole. The symmetric channel has a published proof for a
  close variant (IEEE S&P 2022) and the key exchange has a published
  EUROCRYPT 2025 proof *as modelled*. A from-scratch proof effort is a
  research programme, not a bounty pass. This skill hunts deviations
  between model/spec and deployed code — the residue those proofs do
  not cover.

## Operating principles

1. **The spec's checklists are the attack surface.** Telegram publishes,
   in `mtproto/description` ("Important Checks") and
   `mtproto/security_guidelines`, an unusually explicit list of checks
   every client MUST perform. Each MUST is a falsifiable claim about
   four independent codebases. History says implementations quietly
   drop some (Kobeissi et al. 2017; Albrecht et al. 2021). Audit = diff
   the checklist against the code, client by client.
2. **Order matters as much as presence.** The 2021 timing side channel
   existed because clients *did* verify msg_key — but only *after*
   observably processing the decrypted length field. "Check exists"
   is not "check is safe": verify nothing attacker-observable (timing,
   error behaviour, state change, network reply) happens before the
   integrity check completes.
3. **Server behaviour is a black box; client behaviour is not.** The
   server side of the key exchange has bitten before (Four Attacks §7),
   but it is barely observable from outside and probing it at the
   required scale collides with the program's no-disruption rules.
   Default to client-side and spec-side evidence; treat server-side
   hypotheses as notes, not pass goals.
4. **The academic corpus is the burned map.** MTProto is one of the
   most-analysed bespoke protocols in existence. Before believing any
   candidate is new, screen it against `SOURCES.md` §B. If Albrecht,
   Paterson, Mareková, Stepanovs, Ronen, Jakobsen, Orlandi, Kobeissi,
   Miculan, Vitacolonna, or von Arx already published it — or Telegram
   fixed it in a named client version — it is a duplicate, full stop.
5. **Impact is Telegram's ruler, not CVSS.** The program's protocol
   sentence requires a flaw that "could realistically result in
   unauthorized access to user data." Pure definitional breaks
   (the JO16 IND-CCA result was explicitly theoretical) and metadata
   quirks with no path to data access are background knowledge, not
   filings. Budget effort accordingly.
6. **Embargo is absolute.** Program rule: findings disclosed before
   they are addressed are ineligible. Nothing about a live candidate
   leaves the house until Telegram has fixed it or rejected it.

## The spec in one page (what must be mastered before hunting)

Primary documents (all on core.telegram.org; full citations in
`SOURCES.md` §A):

- **`mtproto`** — protocol overview; three components (API language,
  cryptographic layer, transport); MTProto 2.0 is current, 1.0
  deprecated.
- **`mtproto/description`** — MTProto 2.0 record layer: external header
  (auth_key_id + msg_key), AES-256-IGE, msg_key = middle 128 bits of
  SHA-256(32 bytes of auth_key ‖ plaintext incl. header fields ‖
  12–1024 bytes padding); key/IV derivation with direction offset
  x = 0 (client→server) / x = 8 (server→client); the **"Important
  Checks"** section (checklist C below).
- **`mtproto/auth_key`** — Creating an Authorization Key: req_pq_multi
  → resPQ (factor pq as proof of work) → req_DH_params with RSA_PAD-
  encrypted inner data → server_DH_params_ok (DH params encrypted
  under a nonce-derived temp key) → set_client_DH_params; auth_key =
  g^(ab) mod p; auth_key_id = low 64 bits of SHA-1(auth_key);
  temporary keys via `p_q_inner_data_temp_dc` + `expires_in`, bound to
  the permanent key with auth.bindTempAuthKey (cloud-chat PFS).
- **`mtproto/security_guidelines`** — Security Guidelines for Client
  Developers: the normative validation checklist (DH params, g_a/g_b
  ranges, SHA-1 answer-hash check, CSPRNG exponents, msg_key and
  length checks, discard-on-mismatch). **This page is the single
  highest-value document in the lane.**
- **`api/end-to-end`** — secret chats: a second MTProto 2.0 layer
  between the two clients, relayed by the server; key held only by
  participants.
- **`api/end-to-end/pfs`** — secret-chat PFS: re-key after >100
  messages encrypted+decrypted with one key, or >1 week of use
  (provided ≥1 message sent); four-step re-keying exchange with
  `exchange_id`; never run two re-keying instances concurrently; old
  keys discarded irrecoverably.
- **Transports** (linked from `mtproto`): abridged / intermediate /
  padded-intermediate / full framing, plus obfuscated transport for
  MTProto proxies. Framing and length-prefix handling here is where
  "fragmentation"-class implementation bugs would live; no published
  MTProto transport break is on record — treat as low-prior surface.

Stated security properties to test implementations against:
confidentiality and integrity of the client–server channel; replay
resistance (msg_id window + salt); server authentication during key
creation (RSA fingerprint + encrypted inner data); peer authentication
in secret chats only via the user-verified key fingerprint (the
protocol itself authenticates the *server's relay*, not the peer —
a 2013-era design fact, not a finding); PFS via temp keys (cloud)
and re-keying (secret chats).

## Invariant checklist (spec MUST → where it breaks → history)

Work this list per client codebase. "Verified in code" means you read
the actual receive/handshake path, not a README claim.

**Key exchange (auth-key creation + secret-chat DH):**
- [ ] **K1. dh_prime is a safe 2048-bit prime** — p and (p−1)/2 prime,
      2^2047 < p < 2^2048; **g is a quadratic residue mod p** generating
      the (p−1)/2-order subgroup (per-g conditions on p mod 4g in the
      guidelines). *History:* Telegram for Windows Phone skipped prime
      size/validity checks in secret-chat DH entirely — Kobeissi,
      Bhargavan & Blanchet, IEEE EuroS&P 2017; reported, acknowledged,
      **bounty paid**. The canonical proof this seam family pays.
- [ ] **K2. g_a / g_b range-validated** — strictly 1 < g_a, g_b <
      dh_prime − 1; guidelines *recommend* the tighter window
      2^(2048−64) < g_x < dh_prime − 2^(2048−64). Check whether the
      tighter window is enforced or merely recommended in code, and
      whether trivial values (0, 1, p−1) are rejected on *every* DH
      path (auth key, temp keys, secret chats, re-keying) — the same
      Kobeissi finding was a g-value validation omission (values
      1, 0, p−1 unvalidated).
- [ ] **K3. SHA-1 answer hash verified** on server_DH_params_ok:
      first 20 bytes of the decrypted answer equal SHA-1 of the
      remainder. Omission = forged DH parameters from a network
      attacker go unnoticed.
- [ ] **K4. CSPRNG for all secrets** — DH exponents a/b, nonce,
      new_nonce (256-bit), session ids, salts handled as specified.
      Weak-RNG findings need code-level evidence (seed sources,
      fallback paths), not vibes.
- [ ] **K5. Server identity pinned** — the RSA public-key fingerprint
      used in req_DH_params is one of the built-in server keys; the
      (nonce, server_nonce) pair is bound consistently in plaintext
      and encrypted portions. *History:* the server-side key-exchange
      implementation attack in Four Attacks §7 (salt and session-id
      recovery chained into a break of server authentication → MitM)
      shows this chain is load-bearing; fixes were server-side, so
      client-side audit can only verify the client's half.

**Record layer (every encrypted message):**
- [ ] **R1. msg_key verified before any use of decrypted content** —
      recomputed over the full decrypted plaintext *including padding*
      with the direction-correct auth_key fragment; message discarded
      wholesale on mismatch. *History:* Four Attacks timing side
      channel (§6, "leaky length field"): Android, iOS and Desktop
      clients processed decrypted data — observably, via length-field
      handling — before the msg_key check completed, yielding a
      plaintext-recovery oracle after many crafted messages. Fixed
      June 2021 (Android 7.8.1, iOS 7.8.3, Desktop 2.8.8); **bounty
      paid for the side channel and the overall analysis**. Audit
      question is never "is msg_key checked" but "what happens,
      observably, before it is."
- [ ] **R2. Length & padding bounds enforced** — declared message
      length ≤ actual plaintext length; padding length within
      12–1024 bytes; total length divisible by 16. Same history as
      R1; length parsing is the classic pre-auth processing sink.
- [ ] **R3. Replay window maintained** — receiver stores the last N
      received msg_ids; a message whose msg_id is ≤ a stored value,
      or below all stored values, is ignored. *History:* von Arx &
      Paterson (ASIACCS 2023) demonstrated **practical replay attacks**
      from exactly this bookkeeping failing in Telethon, Pyrogram and
      GramJS (third-party → out of Telegram scope, but the invariant
      is identical in official clients; audit TDLib's and tdesktop's
      received-ids managers line by line).
- [ ] **R4. msg_id time window & parity** — reject msg_ids >30 s in
      the future or >300 s in the past; client msg_ids ≡ 0 (mod 4),
      server msg_ids ≡ 1 or 3 (mod 4) by message kind; monotonic
      increase within a session; lower 32 bits non-zero (fractional
      time component — the anti-replay detail most often dropped).
- [ ] **R5. seqno / ordering discipline** — seqno = 2·(prior
      content-related count) + content-bit; containers carry msg_id
      strictly greater than contents; content-related marking rules
      (bad_msg errors 34/35) respected. *History:* Four Attacks
      attack 1: as originally specified/deployed, a network attacker
      could **reorder or delete client→server messages** undetected —
      metadata (seqno) was not validated the way the proof variant
      required. Fixed by server-side changes + the June 2021 clients.
      Any *new* metadata field or constructor that escapes seqno
      accounting is the modern form of this seam.
- [ ] **R6. Salt & session binding** — messages accepted only under
      the current salt (30-minute rotation; old salt grace 1800 s)
      and the session they were encrypted for; a message for one
      session is never delivered into another (spec is explicit:
      "under no circumstances").
- [ ] **R7. Acks leak nothing** — acknowledgement behaviour must not
      let a network observer distinguish *which* of two candidate
      messages was sent. *History:* Four Attacks attack 2 — a
      distinguishing attack on special (ack-class) messages; assessed
      theoretical. Lowest priority on this list; do not build a pass
      on it.

**Secret-chat layer:**
- [ ] **S1. Peer DH validated like server DH** — K1/K2/K4 applied to
      the secret-chat exchange, where parameters arrive *relayed by
      the server* (untrusted for E2E purposes). This is the exact
      location of the 2017 Windows Phone omissions.
- [ ] **S2. Rekeying state machine** — re-key triggered at the
      >100-message / >1-week thresholds; **no second re-keying
      instance while one is uncompleted** (either party's); exchange_id
      correctly bound across the four steps; old keys destroyed.
      *History:* Miculan & Vitacolonna's ProVerif model (Computers &
      Security 2023; arXiv:2012.03141) proved the suite's main
      properties but found the re-keying protocol vulnerable to an
      **unknown key-share (UKS) attack** at the symbolic level — a
      malicious client can make two honest clients misattribute who
      they share keys with. Symbolic ≠ practical; treat as a map of
      where identity-binding is thin, and as a dup-screen anchor for
      any re-keying candidate.
- [ ] **S3. Layer negotiation cannot silently downgrade** — peers on
      Layer ≥ 73 must use MTProto 2.0 for all outgoing secret-chat
      messages; check negotiation/compat paths for fallback to 1.0
      semantics (padding excluded from msg_key, 0–15 byte padding).
- [ ] **S4. In-chat sequence state** — per-direction message counters
      in the E2E layer are checked (drop/replay/reorder inside the
      secret chat is the peer's attack, not the network's). Kim et
      al. 2017 analysed this layer; Albrecht et al. cite it for a
      replay observation — screen candidates against both.

**Cloud-chat PFS:**
- [ ] **P1. Temp keys expire and stay bound** — temp auth keys are
      created with `expires_in`, live only in server RAM, and are
      used only after auth.bindTempAuthKey ties them to the permanent
      key; a client must not silently fall back to the permanent key
      in a way that voids the PFS claim for the session.

## Client audit map (where the code lives)

Verify paths at audit start; repos move. All are Telegram's official
open-source clients — audit your own clones, statically.

- **TDLib** (`github.com/tdlib/td`, C++) — the shared client library
  behind Telegram X, iOS-era stacks and third-party apps. Protocol
  code under `td/mtproto/` (auth data, DH handshake, session and
  transport handling; `td/mtproto/AuthData.cpp` is the file the
  ASIACCS 2023 paper cites). Highest-leverage target: one TDLib flaw
  is inherited by every TDLib-based client.
- **Telegram Desktop** (`github.com/telegramdesktop/tdesktop`, C++) —
  protocol code under `Telegram/SourceFiles/mtproto/`, notably
  `session.cpp` / `session_private.*`,
  `details/mtproto_received_ids_manager.h` (the R3 replay window),
  `details/mtproto_serialized_request.*`, `mtproto_auth_key.cpp`.
  One of the three clients hit by the 2021 timing attack.
- **Telegram Android** (`github.com/DrKLO/Telegram`, Java + native
  C++) — MTProto is implemented natively in
  `TMessagesProj/jni/tgnet/` (`ConnectionsManager.cpp/.h` and the
  rest of the tgnet library), driven from the Java layer in
  `org.telegram.tgnet`. Audit both sides of the JNI boundary; check
  ordering (R1/R2) lives in the native receive path.
- **Telegram iOS** — covered by the 2021 research (timing attack) but
  its repo layout is not asserted here; confirm the current official
  repo and its MTProto component (historically a dedicated kit
  library) before auditing. Do not guess paths into a report.

Third-party implementations (gotd/td, Telethon, Pyrogram, GramJS,
MadelineProto, xelaj/mtproto) are **reference material**: useful as
independent re-readings of the spec, and their published breaks
(von Arx & Paterson 2023) mark weak invariants — but flaws in them
are not Telegram-program findings.

## Staged workflow

### Stage 0 — Time-box and target selection (before any deep work)
- [ ] Read `PROGRAM.md` (current version) and this skill's checklist.
- [ ] Pick ONE seam family (K, R, S, or P) and ONE client codebase.
      Write the time-box down. Protocol passes that "just explore"
      are how weeks die.
- [ ] Confirm the seam is not already closed by the corpus (Stage 2
      screen, run early and cheap).

### Stage 1 — Spec mastery
- [ ] Read `security_guidelines` and the "Important Checks" section
      of `description` in full; extract every MUST into the pass file
      with its spec citation.
- [ ] For secret-chat work, add `api/end-to-end` + `api/end-to-end/pfs`;
      for key-exchange work, `mtproto/auth_key` end to end (including
      RSA_PAD and the −404 handshake-poisoning behaviour: a malformed
      req_DH_params makes subsequent attempts fail too — relevant
      when designing test handshakes).
- [ ] Note every place where the spec's 2.0 text differs from 1.0
      (SHA-256, padding inside msg_key, auth_key fragment in msg_key,
      12–1024 padding). The deltas are a fossil record of published
      breaks (JO16 drove several) — and 1.0-compat code paths are
      where old semantics survive.

### Stage 2 — Corpus / dup map
- [ ] Screen the target seam against `SOURCES.md` §B in full:
      JO16 (IND-CCA, 1.0), Kobeissi 2017 (DH validation, secret
      chats), Four Attacks + JoC 2025 (record layer, timing, server
      key exchange; fixed versions named), Miculan & Vitacolonna
      (symbolic proofs + re-keying UKS), von Arx & Paterson 2023
      (replay in third-party clients), EUROCRYPT 2025 (key-exchange
      proof + its model-vs-deployment caveats), Kim et al. 2017
      (secret-chat E2E).
- [ ] Check the client repos' own commit history around the
      invariant: a fix commit that already covers your seam kills it
      (same discipline as PROGRAM.md §8 for web clients).
- [ ] Record per-candidate: closest prior work, why this is different
      (different client, different check, different ordering), or
      KILLED with the citation that killed it.

### Stage 3 — Static client-code audit
- [ ] Clone the target client at a pinned commit; record version.
- [ ] For each checklist item in the chosen family: locate the code
      that performs the check; record file/function; classify:
      ENFORCED / ENFORCED-LATE (after observable processing) /
      PARTIAL (some paths) / ABSENT / UNREACHABLE-BY-ATTACKER.
- [ ] Trace the receive path from transport read → decrypt →
      (what happens here, in what order?) → msg_key verify → length
      checks → msg_id window → dispatch. The audit *is* this trace.
- [ ] Trace the handshake path: resPQ handling → RSA_PAD → DH params
      validation → g_b generation → answer-hash check → key storage.
- [ ] Any candidate needs a code-level citation (file, function,
      the missing/mis-ordered check) before it leaves this stage.

### Stage 4 — Local proof (no Telegram infrastructure)
- [ ] Preferred proofs, in order: (1) a unit/integration test against
      the client's own protocol code demonstrating the missing check;
      (2) a two-party local harness — modified client vs stock client
      or a local MTProto-speaking stub — showing the forged/replayed/
      reordered message is *accepted and acted on*; (3) a symbolic
      model delta (extend Miculan & Vitacolonna's public ProVerif
      model rather than modelling from scratch) for state-machine
      candidates like re-keying.
- [ ] Quantify honestly: messages required, time window, attacker
      position (network MitM? malicious peer? malicious server?).
      A candidate needing billions of messages inside minutes —
      the practical shape of the 2021 server-authentication chain —
      is a paper, not a filing, unless the chain shortens.

### Stage 5 — Test-environment validation (own test accounts only)
Telegram runs a fully separate test environment; it is the only live
venue this skill permits.
- Mechanics (official docs: `core.telegram.org/api/auth`, "Test
  Accounts"; `core.telegram.org/bots/features`): register on the
  Test DCs with phone **99966XYYYY** (X = DC 1–3, YYYY any random
  block); the login code is **the DC digit repeated five times**
  (11111 / 22222 / 33333). No SIM or real number needed.
- Desktop reaches it via ☰ Settings → Shift+Alt+Right-click
  "Add Account" → "Test Server"; iOS/macOS via their debug menus.
  For harness work, point a *modified open-source client or library*
  at the Test DCs with test accounts — your two endpoints, your
  traffic, nobody else's data.
- Warnings from the docs and PROGRAM.md §10: test numbers are shared
  public fixtures, storage is wiped periodically, flood limits apply
  and may be stricter. Store nothing private in test accounts; never
  treat test-env behaviour as proof about production configuration
  (note the gap explicitly in any report).
- **Never** validate against production accounts — yours or anyone's —
  beyond what a normal client does. Protocol probing of production
  DCs with crafted traffic is outside the program's no-disruption
  rules and outside this skill.

### Stage 6 — Program fit check + filing
- [ ] Scope: Telegram-owned protocol/client code? Design flaw or
      implementation flaw *on Telegram's end*? (Third-party → stop,
      reroute to that project.)
- [ ] Non-qualifying list (PROGRAM.md §4): requires physical access
      (item 4) or root (item 6) → dead. Scanner-flavoured or
      non-reproducible (items 3, 8) → dead. Anything DoS-shaped →
      prohibited outright, not merely non-qualifying.
- [ ] Impact sentence, written before filing: "a [network attacker /
      malicious peer] can [read / forge / replay] [whose] data,
      because [the omitted check]." If the sentence needs the word
      "theoretically" to survive, downgrade expectations to the
      app-level band or kill.
- [ ] Dup screen re-run the same day as filing (first-report-only;
      Telegram publishes nothing, so the academic corpus + repo
      history is the whole screen).
- [ ] File to security@telegram.org using the PROGRAM.md §5 template
      verbatim; English; include client versions/commits, the spec
      citation for the violated MUST, and the Stage 4/5 evidence.
      Embargo until addressed.

## Kill signals / stop conditions

- The candidate requires breaking AES-256-IGE, SHA-256, RSA, or the
  2048-bit DH problem itself → out. Not a bounty pass anymore.
- The flaw lives only in a third-party client/library → out of
  Telegram scope; write it up for that project or drop it.
- The "flaw" is the documented design (cloud chats are server-readable
  by architecture; secret-chat peer authentication is user-verified
  fingerprints; auth_key_id travels in cleartext as the routing
  identifier) → known design, ineligible. Privacy critiques of the
  design (e.g. metadata exposure of auth_key_id) have been public for
  years and are not, without a new concrete mechanism, findings.
- Impact needs physical access, root, malware, or an unlikely user
  action sequence → non-qualifying items 2/4/6/9. Kill.
- Proof requires traffic volume that would disrupt service or trip
  the program's DoS prohibition → stop; a theoretical write-up is
  the ceiling for that candidate.
- The corpus screen finds the same check, same client family, already
  published or fixed in a named version → duplicate. Kill and log.
- Two full time-boxes on one seam family with only ENFORCED results
  → close the family as negative-clean for this client version and
  say so plainly. A verified "the checks are all there, in order"
  is a real result in this lane, not a failure to hide.

## Honest capability limits (read before every pass)

- The deployed key exchange and record layer have survived dedicated
  academic teams (RHUL/ETH Zürich across 2021–2025) with proofs for
  close variants of both. The realistic residual surface is
  **implementation drift**: new clients, new layers, refactors,
  1.0-compat paths, and checks that exist but fire late. Expect most
  passes to end negative-clean.
- Formal tools (ProVerif/Verifpal-class) can support a state-machine
  candidate but do not substitute for cryptanalysis competence; this
  skill deliberately contains no primitive-level attack recipes,
  because there are none to honestly offer.
- Server-side protocol behaviour is essentially unobservable within
  program rules. The 2021 server key-exchange attack was found by a
  team able to reason about server responses at scale; replicating
  that posture is out of scope for this house.
- Payment reality (PROGRAM.md §6): protocol tier reaches $100k "or
  more", but Telegram decides validity and amount at full discretion,
  the rail is unpublished, and the documented paid protocol-adjacent
  results (2017 DH-validation bounty; 2021 side-channel/analysis
  bounty) were not headline-sized. File protocol findings because
  they are real, not because the ceiling is large.

## References

Full annotated bibliography: `SOURCES.md` in this directory —
official spec pages (§A), the academic corpus with property attacked /
fixed status / bounty record (§B), client code locations (§C),
indexes and secondary sources (§D). Program facts, scope, exclusion
list and the filing template: `~/workspace/telegram-pass/PROGRAM.md`.
