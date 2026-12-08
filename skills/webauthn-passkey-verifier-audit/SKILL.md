---
name: webauthn-passkey-verifier-audit
description: Audit methodology for on-chain WebAuthn / passkey signature verification — challenge binding, clientDataJSON reconstruction, authenticatorData flags and rpIdHash limits, DER signature decoding, P-256 (secp256r1) verifier core checks (r/s ranges, public-key on-curve, malleability semantics, RIP-7212 precompile fallback), and verifier configuration surfaces including shared-signer storage slots. Use when a target verifies passkey/WebAuthn assertions on-chain (e.g. Safe Passkey Module, Daimo/FCL-based verifiers, account-abstraction signers), or whenever P-256 verification appears in scope. Not for web-side WebAuthn ceremonies (no on-chain verifier) or generic ECDSA/secp256k1 review.
---

# WebAuthn / Passkey Verifier Audit (on-chain)

An on-chain WebAuthn verifier is a hand-rolled parser plus a hand-rolled
cryptographic verifier wearing a standards costume. Formal verification and
audits usually cover the *modelled* pipeline; findings live in the gap
between the model and the byte-level code — the JSON rebuild, the DER
parser, the storage reader. Audit the bytes first.

## 1. Pipeline anatomy — know what the attacker controls

The signed digest is `authenticatorData ‖ sha256(clientDataJSON)`, verified
under a P-256 key. In an assertion:

- **challenge** — must be the verifier's own binding to the action being
  authorized (see §2). Attacker-influenced by design; its *derivation* is
  the security property.
- **clientDataJSON** — browser-built JSON containing `type`, `challenge`
  (base64url), `origin`, `crossOrigin`. On-chain verifiers cannot parse
  arbitrary JSON cheaply, so they **rebuild** an expected JSON around the
  challenge and compare hashes (see §3).
- **authenticatorData** — `rpIdHash` (32 B) ‖ flags byte (offset 32) ‖
  signCount (4 B) ‖ optional attested data. Flags: UP (bit 0, user
  present), UV (bit 2, user verified), BE/BS (backup state), AT (bit 6).
- **signature** — DER-encoded ECDSA from the authenticator (see §5).

## 2. Challenge binding — the replay question

- The challenge must be *derived from* the exact payload being authorized
  (the UserOperation hash, the ERC-1271 digest, the transaction hash) —
  never a static value, a counter alone, or anything the signature
  presenter can choose freely. A presenter-chosen challenge is a
  signature that means whatever the presenter wants it to mean.
- **Cross-context reuse probe:** where one passkey signer serves two
  validation contexts (4337 `validateUserOp` and ERC-1271
  `isValidSignature` are the canonical pair), write out both digest
  constructions and compare their structure. If the challenge in context
  A is the bare hash and in context B a wrapped/typed hash, ask whether
  any input makes them collide — one ceremony silently authorizing the
  other context is a High-grade candidate.
- Check the challenge length/encoding the verifier expects: a verifier
  that truncates the challenge, or accepts a challenge that is a prefix
  of the real one, weakens binding proportionally.

## 3. clientDataJSON reconstruction

- The template must pin `type` to `"webauthn.get"` for assertions. A
  verifier that also accepts `"webauthn.create"` material, or that does
  not check the type at all, lets registration-ceremony data cross over.
- The challenge is spliced into the JSON as base64url. Verify: the
  encoding used is exactly base64url (not base64 — `+`/`/` vs `-`/`_`),
  padding handling matches what browsers emit (unpadded), and the
  splice offsets are computed from the *encoded* challenge, so no
  challenge value can shift the surrounding fields (quote/backslash
  bytes in a raw challenge would — challenges must be hash outputs,
  never raw user bytes).
- Fields after the challenge (`origin`, `crossOrigin`) are typically
  covered by a fixed suffix in the template. Anything the template does
  not cover is not verified — enumerate what a malicious or compromised
  client could vary freely, and grade honestly: on-chain origin checking
  is generally impossible (see §4), so uncovered origin is expected;
  an uncovered *type* or *challenge* field is not.

## 4. authenticatorData — flags, rpIdHash, signCount

- **UP must be required.** An assertion without user presence is not a
  user action. **UV must be required wherever the design's security
  story claims user verification** (biometric/PIN); if the flow claims
  "the passkey owner confirmed" but the verifier ignores the UV bit,
  the claim and the code disagree — that disagreement is the finding.
- **rpIdHash:** most on-chain libraries either receive authenticatorData
  as given or check rpIdHash against a configured value. Know which.
  The hard limit of the whole design: a signature alone cannot prove
  which origin the browser showed — phishing resistance on-chain comes
  from the challenge being bound to the account's operation, not from
  origin checks. **Absence of rpId/origin binding, by itself, is a
  documented platform limitation in mature modules (Safe documents it)
  — do not file it.** File only a verifier that *claims* a binding it
  does not actually perform, or that checks rpIdHash against an
  attacker-influenced value.
- **signCount:** clone detection (counter must strictly increase) is
  almost never enforced on-chain, and synced passkeys report 0 forever,
  so absence is normally accepted design. It becomes a finding only if
  the system's own documentation promises clone detection.
- Attestation (AT bit / attested credential data) is registration-time
  material; a verifier parsing it during assertion, or trusting
  authenticator model claims without an attestation chain, is scope
  creep worth one probe — then move on.

## 5. Signature decoding — DER is where parsers die

- Authenticators return **DER-encoded** signatures: a SEQUENCE of two
  INTEGERs whose encodings are variable-length, with a leading `0x00`
  whenever the high bit is set. Any parser that reads r and s at fixed
  offsets, assumes 32-byte limbs without checking the length bytes, or
  ignores trailing/short encodings is a forgery or griefing candidate.
  Fuzz the decoder with: high-bit r and s (33-byte limbs), short limbs
  (31 bytes), zero-length integer, oversized declared lengths, trailing
  garbage after the sequence.
- Where the input format is raw `(r, s)` instead, the parser risk moves
  to padding/alignment: signature bytes with excessive zero padding
  inflate validation gas that the account pays. Mature code bounds this
  explicitly (Safe's `castSignature` rejects padding beyond 32-byte
  alignment) — absence of a bound is the griefing Low pattern, already
  paid once in that ecosystem.

## 6. The P-256 verifier core

- **Range checks are mandatory:** r and s must lie in [1, n−1]. A
  verifier that skips them accepts degenerate inputs (r or s = 0,
  s ≥ n) whose behaviour depends on the internal math — probe them all.
- **Public-key validation:** the key must be on the curve and not the
  point at infinity. Serious implementations check this explicitly
  (FreshCryptoLib ships a dedicated on-curve check; Daimo's verifier is
  the audited reference implementation). A verifier that never validates
  the stored key lets a malformed key — registered through whatever
  path sets keys — warp verification semantics.
- **Do not re-derive the curve math by reading it.** Jacobian/Shamir
  implementations are audited with test vectors, not eyeballs: run the
  verifier against Wycheproof P-256 vectors (invalid-curve, edge-case,
  and malleability sets) in the lab and diff accept/reject against a
  reference implementation. A divergence on an *invalid* vector that
  the target accepts is the finding.
- **Malleability:** accepting both s and n−s (`verifySignatureAllow­
  Malleability`) matches the NIST behaviour authenticators rely on and
  is **correct for authentication — not a finding by itself**. It turns
  into one only where signature *uniqueness* is load-bearing: replay
  registries, nullifiers, or consumed-signature mappings keyed by
  (r, s) — there, the malleable twin is a second, distinct key entry
  for the same authorization.
- **Precompile path (RIP-7212 / EIP-7951):** when a chain offers the
  secp256r1 precompile, verifiers typically try it and fall back to a
  Solidity implementation. The fallback logic is the audit target: on a
  chain *without* the precompile the call returns empty — that must
  route to the audited fallback and ultimately fail closed, never to
  "no result = success". Also check the reverse: a precompile result
  must not be *overridable* by the fallback path's answer.

## 7. Verifier configuration and signer storage

- Who chooses the verifier? Immutable per-signer configuration set at
  creation is the strong shape. A settable verifier address — by the
  owner, by the account, by a factory default — is a substitution
  surface: probe who can change it and whether existing signers are
  silently re-pointed. Deterministic (CREATE2) verifier deployments add
  a second question: can the expected verifier address be occupied by
  different code on some chain or at some earlier time?
- **Shared-signer storage patterns:** designs that store signer config
  inside the account's own storage at a derived slot (the Safe
  SharedSigner shape: slot derived from the signer contract address and
  a mapping slot, read via `getStorageAt` with a strict-shape assembly
  reader) need three probes: (1) can any other module or storage
  pattern the account might legitimately use write that slot —
  config overwrite means attacker passkey; (2) does the reader fail
  **closed** — malformed or short returndata must mean "no signer
  configured", never "skip the check"; (3) can the fail-closed fallback
  be *induced* on a configured account (e.g. via the configure path
  itself), silently disabling or replacing the intended signer?

## Kill signals

- No-rpId-binding, missing signCount, or allow-malleability presented
  alone — all three are documented, accepted design in mature modules.
- "Verification costs ~330k gas in pure Solidity" — a cost fact, not a
  vulnerability, unless a *bound* the design itself sets is exceeded.
- The flaw requires a malicious or compromised authenticator/browser —
  the threat model of WebAuthn starts after the authenticator; findings
  must work with an honest authenticator and a hostile presenter.
- The target version carries formal verification (Safe Passkey v0.2.1
  has Certora FV with zero findings): FV proves modelled properties.
  Your candidate must name the model-vs-code gap it lives in, or it is
  almost certainly inside the model and already dead.

## Sources (method, rewritten — no text or code copied)

- Daimo `p256-verifier` (MIT) — README and `WebAuthn.sol` read in the
  repo: flags byte at authenticatorData[32], UP/UV/BE/BS check order,
  EIP-7212-shaped interface, Veridise audits as the reference point.
- FreshCryptoLib (MIT, Renaud Dubois) — `FCL_Webauthn.sol` error
  taxonomy (authenticator data / client data / signature as separate
  rejection classes) and `FCL_elliptic.sol`'s explicit on-curve point
  check.
- W3C WebAuthn Level 3, assertion verification steps (public standard)
  — the numbered checks on-chain libraries selectively implement; the
  selection itself is the audit map.
- Safe Foundation prepass corpus (house, `~/workspace/ef-bnb-prepass/SAFE.md`)
  — Passkey module audit history (Hats 2024, Certora v0.2.1 FV) and the
  documented no-rpId-binding limitation.
