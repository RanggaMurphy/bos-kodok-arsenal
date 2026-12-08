# MTProto audit — SOURCES

Annotated bibliography for `SKILL.md`. Compiled 2026-11-14 from the
live pages and papers listed; every entry was located and read (at
minimum at abstract/primary-text level) during compilation. Titles,
authors, venues and DOIs are as published — none paraphrased into
existence. Telegram publishes **no** disclosed-report archive for its
bounty program, so §B is the duplicate map for the protocol lane.

## A. Official specification & program documents (core.telegram.org)

- **MTProto Mobile Protocol** (overview) — protocol architecture:
  high-level API component, cryptographic (authorization) layer,
  transport component; MTProto 2.0 current, 1.0 deprecated.
  https://core.telegram.org/mtproto
- **Mobile Protocol: Detailed Description** (MTProto 2.0) — record
  layer: auth_key_id + msg_key external header, AES-256-IGE, msg_key
  derivation (middle 128 bits of SHA-256 over auth_key fragment ‖
  plaintext ‖ 12–1024-byte padding), key/IV derivation (x = 0/8 by
  direction), msg_id rules (mod-4 parity, monotonic, −30 s/+300 s
  rejection window, non-zero low 32 bits), seqno construction, salt
  rotation (30 min, 1800 s grace), and the **"Important Checks"**
  section (msg_key verification, msg_id parity, last-N replay store).
  https://core.telegram.org/mtproto/description
- **Creating an Authorization Key** — the DH exchange end to end:
  req_pq_multi / resPQ (pq factorisation as proof of work),
  RSA_PAD-encrypted p_q_inner_data, server_DH_params_ok /
  server_DH_params_fail, set_client_DH_params; safe-prime and
  generator checks expected of the client; temporary keys
  (p_q_inner_data_temp_dc, expires_in) and auth.bindTempAuthKey;
  note the −404 handshake-poisoning behaviour on malformed
  req_DH_params.
  https://core.telegram.org/mtproto/auth_key
- **Security Guidelines for Client Developers** — the normative
  validation checklist: DH parameter validation (safe 2048-bit
  prime; g a quadratic residue, with per-g conditions on p mod 4g),
  g_a/g_b range checks (1 < g_x < p−1; recommended window
  2^(2048−64) … p − 2^(2048−64)), SHA-1 answer-hash verification,
  CSPRNG requirement for DH exponents, msg_key (SHA-256) check after
  decryption, message-length check (padding 12–1024), discard-on-
  mismatch rule. A deprecated v1.0 twin exists
  (security_guidelines_v1) — useful for spotting 1.0-compat drift.
  https://core.telegram.org/mtproto/security_guidelines
- **End-to-End Encryption, Secret Chats** (MTProto 2.0) — the E2E
  layer: participant-held keys, server as relay, layer system
  (Layer ≥ 73 ⇒ MTProto 2.0 mandatory for outgoing messages).
  https://core.telegram.org/api/end-to-end
- **Perfect Forward Secrecy (in Secret Chats)** — re-keying triggers
  (>100 messages encrypted+decrypted, or >1 week, provided ≥1 sent),
  the four-step re-keying exchange (decryptedMessageActionRequestKey
  with exchange_id and g_a), the rule against concurrent re-keying
  instances, secure discarding of old keys.
  https://core.telegram.org/api/end-to-end/pfs
- **Telegram Bug Bounty Program** — scope ("any Telegram-owned or
  operated app, web service, domain, server and protocol that either
  handles or stores private user data"; protocol: flaws that "could
  realistically result in unauthorized access to user data"), reward
  bands ($100–$100,000+; protocol-level up to $100k), the 10-item
  non-qualifying list, first-report-only duplicate rule, submission
  by email to security@telegram.org. House program card with
  verbatim extracts: `~/workspace/telegram-pass/PROGRAM.md`.
  https://core.telegram.org/bug-bounty
- **Test environment mechanics** — `core.telegram.org/api/auth`
  ("Test Accounts": test-DC phone numbers 99966XYYYY, X = DC 1–3,
  login code = DC digit ×5; shared numbers, periodic wipes, flood
  limits) and `core.telegram.org/bots/features` ("Dedicated test
  environment": full separation from production, test Bot API base
  `https://api.telegram.org/bot<token>/test/METHOD_NAME`). Client
  entry points (Desktop Shift+Alt+Right-click "Add Account" →
  "Test Server"; iOS/macOS debug menus) are documented in
  `~/workspace/telegram-pass/TEST_PLAN.md` §2 from the same sources.

## B. Academic / industry corpus (the dup map)

Ordered chronologically. "Property" = what was attacked or proved;
"Status" = fix/version record where public; "Bounty" = what is
publicly documented about Telegram's response — amounts were not
disclosed in any of these cases.

1. **Early MTProto 1.0 weakness (Habr, 2013)** — a weakness in the
   first protocol version allowing a man-in-the-middle attack in
   which the victim would not be alerted by a changed key
   fingerprint. Property: server/peer authentication signalling in
   1.0. Status: historical; superseded by 2.0 design. Indexed in
   Wikipedia's Telegram security-issues list (§D). Telegram also ran
   public crypto contests in this era (telegram.org/blog/
   cryptocontest, advertised prize $300K for decrypting intercepted
   secret-chat traffic); no winner was publicly announced.
2. **Jakob Jakobsen, Claudio Orlandi — "On the CCA (in)security of
   MTProto"**, Cryptology ePrint Archive, Paper 2015/1177.
   Property: IND-CCA security of MTProto **1.0**'s symmetric scheme —
   any ciphertext can be transformed into a different ciphertext
   decrypting to the same message (padding was outside the integrity
   computation). Authors' own framing: theoretical, no path shown to
   plaintext recovery. Status: Telegram disputed user impact;
   nevertheless MTProto 2.0 (clients ≥ 4.6, Dec 2017) moved padding
   *inside* the msg_key computation and switched SHA-1 → SHA-256 —
   the spec deltas trace to this paper. Bounty: none documented.
   http://eprint.iacr.org/2015/1177
3. **Nadim Kobeissi, Karthikeyan Bhargavan, Bruno Blanchet —
   "Automated Verification for Secure Messaging Protocols and Their
   Implementations: A Symbolic and Computational Approach"**, IEEE
   European Symposium on Security and Privacy (EuroS&P) 2017,
   DOI 10.1109/EuroSP.2017.38. Property: secret-chat DH validation
   in implementations. Finding (verbatim substance): Telegram for
   Windows Phone "did not check the size of the received prime, nor
   did it validate the received Diffie-Hellman values against
   1, 0 or p − 1." Status: reported to the developers, who
   "acknowledged them and awarded us a bug bounty." **The lane's
   canonical precedent: an omitted-validation-check finding, in
   Telegram's own client, paid.** (Later Verifpal work by Kobeissi
   also modelled Telegram among other protocols; the 2017 paper is
   the one with the paid implementation bugs.)
4. **Sungsook Kim, Jeeun Lee, Rakyong Choi, Kwangjo Kim — "Security
   Analysis of End-to-End Encryption in Telegram"** (2017).
   Property: the secret-chat E2E layer. Cited by Albrecht et al. in
   connection with a replay observation on secret chats; background
   reading for checklist family S. (Full text not re-read at
   compilation; cited conservatively.)
5. **Martin R. Albrecht, Lenka Mareková, Kenneth G. Paterson, Igors
   Stepanovs — "Four Attacks and a Proof for Telegram"**, IEEE
   Symposium on Security and Privacy 2022, pp. 87–106,
   DOI 10.1109/SP46214.2022.9833666; full version: Cryptology
   ePrint Archive, Paper 2023/469; journal version: Journal of
   Cryptology 2025, DOI 10.1007/s00145-025-09566-1.
   The central work in the corpus. Disclosed to Telegram
   16 April 2021; behaviours acknowledged 8 June 2021.
   - *Attack 1 (specification):* a network attacker could **reorder
     or delete client→server messages** — metadata validation
     (seqno) gap in MTProto 2.0 as deployed. Practical.
   - *Attack 2 (specification):* a **distinguishing attack** —
     detecting which of two special (ack-class) messages was
     encrypted, under special conditions. Theoretical.
   - *Attack 3 (implementation):* **timing side channel** in the
     Android, iOS and Desktop clients — decrypted data (notably the
     length field, §6.2 "Leaky length field") was processed before
     msg_key verification completed, enabling plaintext recovery in
     principle after millions of crafted messages.
   - *Attack 4 (implementation, server side):* an attack on
     Telegram's **key-exchange implementation on the servers**
     (§7: recovering the salt, recovering the session ID, breaking
     server authentication), chaining with Attack 3 to a MitM break
     of key-exchange authentication.
   - *Proof:* a slightly modified variant of the record protocol is
     proven secure in a bidirectional secure-channel model, under
     previously unstudied assumptions.
   Status: fixed — Android 7.8.1, iOS 7.8.3, Desktop 2.8.8 plus
   server-side changes (June 2021). Bounty: **Telegram awarded a bug
   bounty for the timing side channel and for the overall analysis**
   (paper's disclosure section); a cash prize was also awarded for
   the formal analysis itself (researchers' project page).
   http://eprint.iacr.asia/2023/469.pdf ·
   https://iacr.org/cryptodb/data/paper.php?pubkey=36355
6. **Marino Miculan, Nicola Vitacolonna — "Automated verification
   of Telegram's MTProto 2.0 in the symbolic model"**, Computers &
   Security 2023, DOI 10.1016/j.cose.2022.103072; preprint
   arXiv:2012.03141. Property: the full MTProto 2.0 suite in
   ProVerif (Dolev–Yao): automated proofs of authentication,
   integrity, secrecy and PFS for authentication, normal chats,
   E2E chats and re-keying — **and the discovery that the re-keying
   protocol is vulnerable to an unknown key-share (UKS) attack**
   (a malicious client can make two honest clients misattribute
   their key-sharing partners). Symbolic-level result; no practical
   exploit or bounty documented. Their ProVerif model is public
   (github.com/miculan/telegram-mtproto2-verification) — the
   starting point for any modelling work under this skill.
   https://www.sciencedirect.com/science/article/abs/pii/S0167404822004643
7. **Theo von Arx, Kenneth G. Paterson — "On the Cryptographic
   Fragility of the Telegram Ecosystem"**, ACM ASIACCS 2023,
   DOI 10.1145/3579856.3582811. Property: MTProto 2.0 as implemented
   across the client ecosystem. Findings: **practical replay attacks
   against Pyrogram, Telethon and GramJS** (received-msg_id
   bookkeeping failures) and a **timing attack against
   MadelineProto**. Status: real, published, and **out of Telegram
   program scope** (third-party clients) — value here is as proof
   of which invariants break in independent implementations, and as
   dup-screen anchors. The paper's references also pin the official
   audit targets: tdlib/td `td/mtproto/AuthData.cpp` and tdesktop's
   `mtproto/details/mtproto_received_ids_manager.h`.
   https://dl.acm.org/doi/10.1145/3579856.3582811
8. **Martin R. Albrecht, Lenka Mareková, Kenneth G. Paterson, Eyal
   Ronen, Igors Stepanovs — "Analysis of the Telegram Key
   Exchange"**, EUROCRYPT 2025, DOI 10.1007/978-3-031-91101-9_8;
   full version: Cryptology ePrint Archive, Paper 2025/451.
   Property: the client–server key-exchange protocols — formally
   modelled (from spec *and client source*) and **proven secure**
   in a new multi-stage key-exchange model; includes a proof of
   IND-CCA security for Telegram's RSA-OAEP+ variant, and identifies
   a **hypothetical attack exploiting current Telegram server
   behaviour** not captured by the protocol descriptions. The
   authors' conclusion on the design ("the brittle monolith that is
   Telegram") and their catalogue of ad-hoc assumptions are the
   best map of where model and deployment can diverge. Status: no
   practical break of the deployed exchange; no bounty documented.
   Implication for this skill: new key-exchange candidates must be
   *deviations from the modelled protocol*, not attacks on the
   modelled protocol itself.
   https://eprint.iacr.org/2025/451.pdf

## C. Official client implementations (audit targets)

Audit own clones at pinned commits; paths verified at compilation
time (Nov 2026) except where noted.

- **TDLib** — `github.com/tdlib/td`. Protocol implementation under
  `td/mtproto/` (auth data, DH handshake, sessions, transports);
  `td/mtproto/AuthData.cpp` is cited by von Arx & Paterson (§B.7)
  as part of their audit surface. TDLib documentation:
  https://core.telegram.org/tdlib
- **Telegram Desktop** — `github.com/telegramdesktop/tdesktop`.
  Protocol code under `Telegram/SourceFiles/mtproto/`:
  `session.cpp`, `session_private.h/.cpp`,
  `details/mtproto_received_ids_manager.h` (replay-window
  bookkeeping, checklist R3), `details/mtproto_serialized_request.*`,
  `mtproto_auth_key.cpp` (key derivation / auth-key handling),
  `mtproto/dc_options.*`, `scheme/` (TL schemas).
- **Telegram Android** — `github.com/DrKLO/Telegram`. MTProto is
  implemented in native C++ under `TMessagesProj/jni/tgnet/`
  (`ConnectionsManager.cpp/.h` and the tgnet library), with the Java
  surface in `org.telegram.tgnet` (`ConnectionsManager`) and app
  glue in `org.telegram.messenger`. The README itself points
  developers at the Security Guidelines (§A).
- **Telegram iOS** — one of the three clients examined in §B.5;
  current repo/component layout was **not** verified during
  compilation — confirm before auditing; do not cite unverified
  paths in a report.
- **Third-party implementations (reference only, out of scope for
  Telegram filings):** gotd/td (Go; its `internal/crypto` exposes
  `CheckDHParams` / `CheckGP` reference implementations of the §A
  guideline checks), Telethon, Pyrogram, GramJS, MadelineProto
  (breaks: §B.7), xelaj/mtproto, telegram-micro (readable Java
  walk-through of the auth_key exchange).

## D. Indexes & secondary sources (orientation, not evidence)

- **Wikipedia — "List of security issues associated with Telegram"**
  (served as Reception_of_Telegram_Security_Features): chronological
  index 2013–present; used here to anchor the 2013 item (§B.1).
  https://en.wikipedia.org/wiki/Reception_of_Telegram_Security_Features
- **Lupyd — "Telegram Security Incidents and Data Leaks"**: incident
  timeline 2016–2026 summarising the 2021 four-attacks disclosure
  dates, fixed versions (Android 7.8.1 / iOS 7.8.3 / Desktop 2.8.8)
  and the bounty payment; corroborates §B.5 — prefer the paper
  itself for anything load-bearing.
  https://blogs.lupyd.com/blog/telegram-security-incidents-and-data-leaks/
- **Researchers' project summary — "Security Analysis of Telegram
  (Symmetric Part)"** (Royal Holloway / ETH Zürich team page,
  mirrored): plain-language summaries of the four 2021 attacks and
  the disclosure timeline; confirms "Telegram also awarded a 'bug
  bounty' for these vulnerabilities" and the separate cash prize
  for the formal analysis.
- **Telegram FAQ for the Technically Inclined** (telegram.org):
  Telegram's own responses on IND-CCA and design choices — read for
  the *vendor's* framing before filing anything definitional; the
  program pays for realistic unauthorized access, not for winning
  the design argument.
