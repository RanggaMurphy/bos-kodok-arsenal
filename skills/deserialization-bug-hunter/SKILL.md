---
name: deserialization-bug-hunter
description: Use when hunting insecure-deserialization bug bounties or auditing code that deserializes untrusted data: Java (ObjectInputStream, ysoserial gadget chains, Shiro rememberMe, WebLogic T3/XMLDecoder, RMI), PHP (unserialize magic-method chains, PHPGGC, Phar), Python (pickle, unsafe PyYAML, jsonpickle), Ruby (Marshal, YAML.load), .NET (BinaryFormatter, ViewState, JSON.NET $type), Node (node-serialize). Covers traffic fingerprinting by magic bytes, safe DNS-only confirmation before any RCE chain, gadget-chain selection by classpath/framework, and JDK/framework version constraints. Trigger on "deserialization", "unserialize", "pickle", "ysoserial", "ViewState", "rememberMe", "phar", "gadget chain", "deserialisasi".
---

# Insecure Deserialization Bug Hunting

Methodology cherry-picked and rewritten in our own words from
humb1e9/Pentgo `deserialization-insecure` (verified 2026-11-14; see
`~/workspace/custom-skills/ADOPTIONS.md`), cross-checked against the
yaklang/hack-skills deserialization index entry. The distinction base
knowledge misses: finding the SINK is not finding a usable GADGET CHAIN.
Both halves are required before a report exists.

Deepened Round 4 (2026-11-14) from primary sources read first-hand:
PortSwigger's deserialization topic, the OWASP Deserialization Cheat
Sheet, Microsoft's BinaryFormatter security guide and migration guide,
and the Python `pickle` documentation's own security warning. The
JEP 290/415 filter material follows the OWASP sheet (which references
Oracle's Serialization Filtering guide) plus reproduced JVM error
output; Oracle's guide itself was not re-read this pass — §2 says so
where it matters.

## House discipline — confirmation ladder

1. **Fingerprint** the format from traffic (table below). No fingerprint,
   no payloads — blind chain-spraying is scanner behaviour.
2. **Confirm with a DNS-only probe** (Java URLDNS, or an equivalent
   callback-bearing benign object): a collaborator/DNSLog hit proves the
   sink deserializes attacker data without executing anything.
3. **Identify the classpath/framework before choosing any chain** —
   from the error oracles in §1, product fingerprinting, leaked stack
   traces. Classpath-probing tools (the GadgetProbe approach) exist for
   Java: they test which candidate gadget classes the target's loader
   actually resolves. A chain for a library that isn't loaded is a
   failed request, not a near-miss — and firing the whole ysoserial
   menu at a target is scanner behaviour, not hunting.
4. **Escalate to the minimum RCE proof the brief allows** — a benign
   `id` output or a timed sleep; never data access, never persistence.
   Many programs cap proof at the DNS step; read the brief (prepass).
5. **Proof-floor honesty.** A chain proves RCE only when the target
   actually carries its gadgets — never claim the class from the sink
   alone. Where no chain exists, weaker effects may still be findings
   in their own right: PortSwigger's impact framing includes privilege
   escalation and arbitrary file access via attribute/type manipulation
   of the *expected* object, with no gadget chain at all. File those as
   exactly that class — never dressed up as "potential RCE".
6. Not in scope / not our own lab = not tested. Deserialization payloads
   are state-changing by nature; there is no "harmless look" at a
   stranger's endpoint outside a program's rules.

## 1. Traffic fingerprinting — is it deserialization?

| Format | Indicator | Where it hides |
| --- | --- | --- |
| Java serialized | hex `AC ED 00 05`; base64 `rO0AB` | body, cookies (`rememberMe`), hidden fields |
| Java transport | `Content-Type: application/x-java-serialized-object`; T3/IIOP on WebLogic 7001/7002 | headers, ports |
| PHP serialized | `O:<n>:"ClassName"`, `a:<n>:{` | POST body, cookies, session files |
| PHP Phar | `phar://` reaching any file operation | path parameters, upload handling |
| Python pickle | hex `80 03`/`80 04`/`80 05` (protocols 3/4/5); base64 of a pickle typically starts `gASV`; text-form pickle ends in `.` (the STOP opcode) | API params, cookies, queue/Redis values, ML model files |
| Flask session cookie (itsdangerous) | three-part `payload.timestamp.signature`; leading `.` on the payload = zlib-compressed; inside the JSON, a `" b"` key tags a base64 BYTES value — decode it, it may be a pickle | session cookies on Flask apps, esp. OAuth/login flows; an oversized cookie (~1 KB+) for a "CSRF token + return URL" is the anomaly that starts §8 |
| Java JSON/YAML polymorphic | `@type`/`@class` keys in JSON (fastjson, json-io), Jackson type ids, SnakeYAML `!!fully.qualified.ClassName` tags, XStream XML with class names as element tags | JSON APIs on JVM stacks, YAML config import, XML endpoints |
| Java binary RPC (Hessian/Kryo/Burlap) | opaque binary WITHOUT the `AC ED` magic — identified from the endpoint/product (Dubbo, Hessian servlets), not from bytes | RPC endpoints, service-to-service ports |
| Ruby Marshal | binary blob starting `04 08` | cookies, cache values |
| .NET BinaryFormatter | hex `AA EA AD`, base64 `AAEAAAD/////` | body, viewstate-adjacent fields |
| .NET ViewState | hex `FF 01`, base64 prefix `/w` | `__VIEWSTATE` form field |
| .NET JSON.NET | `"$type"` property inside JSON | API JSON bodies |

Source-side sinks to grep in whitebox: `readObject`, `unserialize(`,
`pickle.loads/load`, `yaml.load(` without SafeLoader, `Marshal.load`,
`BinaryFormatter.Deserialize`, `node-serialize` `unserialize(`,
`ObjectInputStream` behind RMI/JMX/T3 listeners.

**Error-message oracles — the classpath leaks through failures.** Send
malformed or truncated variants of a legitimate blob and read the
exceptions before sending any chain:

- Java `ClassNotFoundException` naming a class = the loader tried to
  resolve it; differences between names that error and names that don't
  map what is on the classpath. A `serialVersionUID` mismatch error
  confirms the *exact* class and that the stream reached it.
- Java `InvalidClassException: filter status: REJECTED` = a JEP 290
  serialization filter is active (§2): the sink is real but filtered —
  change strategy, don't change chains.
- PHP output or errors showing `__PHP_Incomplete_Class` = `unserialize()`
  ran but that class is not loaded in the app (or was filtered out via
  `allowed_classes`, §3): sink confirmed, but a chain can only be built
  from classes that ARE loaded.
- Python unpickling errors (`ModuleNotFoundError`, `AttributeError: Can't
  get attribute …`) name the modules/classes the pickle tried to import —
  a module inventory of the server, free of charge.
- .NET `SerializationException` messages naming assemblies/types play
  the same role.

These differentials are the black-box substitute for reading the
classpath, and they are what ladder step 3 runs on.

## 2. Java

- **ysoserial** is the chain generator. Order attempts by likelihood of
  the dependency: CommonsCollections1–7 (CC 3.x/4.x), Spring1/2,
  Groovy1, Hibernate1, JBossInterceptors1, Jdk7u21 (JDK-only), URLDNS
  (confirmation; works everywhere).
- **URLDNS first, always:** `ysoserial.jar URLDNS "http://TOKEN.collab"`
  — a DNS hit confirms the sink with zero code execution.
- **CommonsCollections core idea:** `InvokerTransformer →
  ChainedTransformer → TransformedMap` reaches `Runtime.exec()` during
  `readObject()` when CC 3.x is on the classpath.
- **Apache Shiro rememberMe (SHIRO-550):** the cookie is an AES-CBC
  encrypted serialized object; shipped default keys make it forgeable
  (most common default `kPH+bIxk5D2deZiIxcaaaA==`, plus a small known
  set). Detect: invalid session → response sets `rememberMe=deleteMe`.
  Flow: URLDNS payload → encrypt with candidate key + random IV →
  base64 → send as cookie → watch DNS before attempting any RCE chain.
  Random-key builds may still fall to SHIRO-721 padding-oracle key
  recovery — advanced, brief permitting.
- **WebLogic:** T3 (7001) serialized-object injection; XMLDecoder via
  `/wls-wsat/CoordinatorPortType` (CVE-2017-10271); IIOP as alternate.
- **RMI Registry (1099):** accepts serialized objects by design;
  ysoserial's RMIRegistryExploit needs a vulnerable library on the
  target classpath and a pre-JEP-290 JDK.
- **JDK version constraints:** <8u121 RMI/LDAP remote class loading
  works; 8u121–8u190 RMI codebase off, LDAP still on; ≥8u191 both off —
  the bypass is an LDAP response carrying a SERIALIZED GADGET OBJECT
  (no remote class loading), which is why chain selection still matters
  on modern JDKs. Also route JNDI-shaped findings via the injection
  skill's LDAP material.
- **Serialization filters (JEP 290; JEP 415).** JDK 9+ exposes
  `ObjectInputFilter` (JEP 290): a per-stream or JVM-wide
  (`jdk.serialFilter`) pattern filter combining a class allowlist with
  resource limits (`maxdepth`, `maxrefs`, `maxbytes`, `maxarray`),
  rejecting a disallowed class *before* instantiation with
  `InvalidClassException: filter status: REJECTED`. Built-in filters
  for the RMI-registry path arrived in the 8u121 update train; JEP 415
  (JDK 17) adds context-specific filter factories so frameworks can
  layer their own filter over the JVM's. Hunting read: a REJECTED
  error on your probe while a benign app class passes = filtered sink.
  The remaining surface is what the filter ALLOWS — app DTOs and any
  JDK/library classes the allowlist names; check whether an allowed
  class is itself a gadget entry point. Whitebox trap (per OWASP): an
  allowlist pattern list WITHOUT a trailing reject-all leaves
  unmatched classes UNDECIDED, and undecided classes are still
  deserialized — "a filter is configured" is not "the sink is closed".
  (Filter mechanics per the OWASP cheat sheet + reproduced JVM output;
  Oracle's Serialization Filtering guide is the canonical reference
  and was not re-read this pass.)
- **The polymorphic JSON/XML family — same bug, no `AC ED` bytes.**
  Jackson with default typing enabled (or a permissive
  PolymorphicTypeValidator) honours a type id in JSON; fastjson's
  `autoType` resolves `@type` (fastjson2 is safe by default with
  autoType off; fastjson 1.x <1.2.68 is broadly unsafe, later 1.x
  needs SafeMode); SnakeYAML with the default `Constructor` — not
  `SafeConstructor` — instantiates `!!class` tags; XStream before
  1.4.17 has no default allowlist (1.4.17+ flips to allowlist by
  default); Kryo is only safe while class registration is required
  (v5 default — wrappers such as Chill may turn it off); JDK
  `XMLDecoder` cannot be used safely with untrusted input at all.
  Here the chain question is per *library version*, not per classpath:
  pin the library and version from errors/banners/docs before claiming
  anything. (Safety map per the OWASP cheat sheet.)
- **Look-ahead streams in whitebox.** A custom `ObjectInputStream`
  overriding `resolveClass()` is the pre-JEP-290 allowlist pattern
  (SerialKiller / ValidatingObjectInputStream family). Check its list
  for the same undecided-class trap and for gadget classes the author
  allowlisted by mistake; note the override never sees proxy classes
  (`resolveProxyClass` is separate) and bounds no resource use — both
  are review findings even when the class list looks tight.

## 3. PHP

- **Magic-method order is the attack surface:** `__wakeup()` on
  unserialize → `__destruct()` at GC → `__toString()` on string use →
  `__call()` for inaccessible methods. Craft the object so a magic
  method reaches a dangerous operation (file write, SQL, command, SSRF).
- **Format:** `O:<len>:"Class":<props>:{s:<len>:"prop";<value>;…}`.
  Property visibility changes the key encoding (`\0Class\0prop` for
  private) — a malformed key silently yields an empty object.
- **PHPGGC** generates framework chains: Laravel/RCE1–10, Symfony/RCE1–4,
  Guzzle, Monolog, WordPress, Slim. Match the chain to the fingerprinted
  framework; `phpggc -l` lists what your build carries.
- **Phar:** archive metadata is serialized; ANY file operation on a
  `phar://` path deserializes it even when `unserialize()` is never
  called — `file_exists`, `file_get_contents`, `fopen`, `is_file`,
  `copy`, `stat`, `getimagesize`, `include`… Flow: upload a phar
  polyglot (e.g. JPEG header + phar body) through the upload feature,
  then trigger a file op on `phar://uploads/<file>`. This is the bridge
  between the web2-api file-upload playbook and this skill.
- **`allowed_classes` is the filter analogue.** Since PHP 7,
  `unserialize($data, ['allowed_classes' => [...]])` restricts which
  classes may instantiate; everything else degrades to
  `__PHP_Incomplete_Class` and its magic methods never fire.
  `allowed_classes => false` makes the sink data-only (arrays/scalars)
  — a kill signal for object injection. Hunting read: incomplete-class
  output where a live object was expected means a filter is present;
  the allowed app/framework classes are the remaining surface, exactly
  as with a Java serialization filter.
- **Hand-crafting gotchas.** String length fields are BYTE counts —
  multi-byte content breaks naive counts and silently truncates the
  object (a common false "not vulnerable"); `r:`/`R:` references alias
  values already in the graph, which is how a property is made to point
  at an object built earlier in the same payload.
- **Session-handler mismatch (labelled: documented PHP behaviour, the
  session docs were not re-read this pass).** When two code paths that
  share one session store use different `session.serialize_handler`
  values (`php` vs `php_serialize`), data written under one handler is
  parsed by the other — a classic object-injection route into apps
  that never call `unserialize()` on input directly. Worth a cell
  whenever sister apps/subdomains share session storage.

## 4. Python

- **The docs say it themselves.** The `pickle` documentation carries
  the warning verbatim: the module "is not secure. Only unpickle data
  you trust", and malicious pickle data "will execute arbitrary code
  during unpickling". There is no safe mode and no stdlib allowlist —
  the only integrity pattern the docs bless is signing pickles (hmac)
  before they cross a trust boundary. Hunting read: an *unsigned*
  pickle sink is the finding; a correctly HMAC-verified one moves the
  target to the key, not the parser.
- **pickle:** `__reduce__` returning `(os.system, ("id",))` is the
  canonical proof. Analyse foreign pickles with `pickletools.dis` —
  GLOBAL opcodes naming os/subprocess/builtins are the tell.
- **Sinks:** `pickle.loads/load`, `yaml.load` without SafeLoader,
  `jsonpickle.decode`, `shelve`, dill/marshal equivalents, and pickle
  inside "ML model" files (.pkl/.pt legacy loads) and cache layers.
  The wrapper sinks are where modern instances hide: `pandas.read_pickle`,
  `joblib.load`, `numpy.load(..., allow_pickle=True)`, and `torch.load`
  wherever `weights_only` is disabled — all of them are pickle
  underneath. A model-file upload (.pkl/.pt/.joblib) into a serving or
  fine-tuning endpoint is the current delivery vehicle for this class.
- **PyYAML fingerprints:** YAML that carries `!!python/object`,
  `!!python/object/apply`, or `!!python/name` tags is meant for the
  unsafe loaders; an endpoint accepting those tags at all has already
  told you which loader it runs. With SafeLoader the same document is
  a parse error — the differential is a one-request loader oracle.
- **RestrictedUnpickler is not automatically safe:** if its
  `find_class` allowlist admits `eval`, `exec`, `__import__`, or broad
  builtins, the restriction is decorative — check the allowlist contents
  in whitebox, probe the boundary in blackbox.

## 5. Ruby

- **Marshal.load** on untrusted data = RCE via published chains; blob
  fingerprint `04 08`.
- **YAML.load (Psych, unsafe):** pre-2.7.2 the `Gem::Requirement` chain;
  2.x–3.x the longer `Gem::Installer → TarReader → Kernel#system` chain.
  Class-instantiation probe: `--- !ruby/object:Gem::Installer`. 
  `YAML.safe_load` / `Psych.safe_load` are safe — don't report the
  loader's mere presence; report the UNSAFE call on attacker data.
- **Rails session cookies.** A Marshal session cookie base64-decodes to
  the `04 08` blob (base64 prefix `BAh`). Modern Rails signs (and by
  default encrypts) it, which moves the target to the secret; the
  live cases are older apps, apps that downgraded the serializer, and
  leaked `secret_key_base` values in repos/config disclosures. Read
  the cookie's protection before spending payloads: signed-but-readable
  Marshal is fingerprintable, encrypted is opaque — treat opaque as
  "cannot confirm" rather than spraying chains.

## 6. .NET

- **BinaryFormatter:** arbitrary type instantiation; deprecated in
  .NET 5+ but persists in legacy apps. ysoserial.net is the generator.
  Microsoft's own security guide is unusually blunt and worth quoting
  in reports: BinaryFormatter "is insecure and can't be made secure",
  `Deserialize` is *never* safe with untrusted input, no
  SerializationBinder or configuration switch mitigates it, and the
  behaviour is by design. Since .NET 9 the in-box implementation
  throws on use; the unsupported compatibility package restores the
  vulnerable implementation wholesale — finding that package
  referenced in a modern app is itself a report point. Microsoft puts
  SoapFormatter, LosFormatter, NetDataContractSerializer and
  ObjectStateFormatter in the same unrestricted-polymorphic family.
- **The "check after Deserialize" fallacy.** Execution happens *during*
  deserialization, so code that type-checks the returned object has
  already lost (OWASP's example is exactly this pattern). The same
  logic kills "we validate the object after parsing" defences in every
  ecosystem — cite it when a triager pushes back with a post-check.
- **ViewState:** exploitable when the machineKey is known/leaked
  (config disclosure, public repos, default keys in shared hosting) —
  fingerprint `/w` prefix; Blacklist3r helps identify key candidates.
  An unknown, properly random machineKey makes ViewState a dead end —
  say so and move on.
- **JSON.NET:** a `$type` field honoured server-side
  (TypeNameHandling ≠ None) lets the attacker name the instantiated
  type; gadget availability decides impact. A custom
  `SerializationBinder` is the allowlist analogue — in whitebox, audit
  its bind logic the way you would a Java filter (what falls through
  undecided?).
- **Type steering beats "safe serializer" labels.** DataContractSerializer
  and XmlSerializer are safe only while the CODE fixes the type. If
  the type argument itself is attacker-steerable — a type name read
  from a database row, config value or request field the attacker can
  influence, fed to `Type.GetType(...)` and then to a serializer
  constructor — the safe serializer becomes the sink. Grep for
  serializers constructed from variable types.
- **Gadget inventory is the .NET classpath question.** Known dangerous
  types recur across apps (`ObjectDataProvider` for method invocation,
  `AssemblyInstaller`, `PSObject`, `ResourceDictionary` among them —
  OWASP's sheet carries the list); the hunt question is whether such
  an assembly is referenced by the deserializing process, which is why
  WPF-adjacent assemblies inside a web service are a red flag on
  sight.

## 7. Node

- **node-serialize `unserialize()`** executes IIFE-tagged functions
  (`_$$ND_FUNC$$_...`) — a cookie/body value carrying that marker into
  an unserialize sink is immediate RCE. Rare in modern stacks; lethal
  where present. (Server-side prototype pollution is a separate class —
  see the client-side skill's prototype-pollution section.)
- **The revival question for binary formats.** Plain JSON.parse and
  plain MessagePack are data-only. The surface appears when an
  implementation *revives typed objects*: BSON with class wrappers,
  msgpack ext-type handlers that reconstruct application classes, or
  "smart" revive hooks keyed on a type field in the payload.
  Fingerprint from content types (`application/bson`,
  `application/x-msgpack`) and from type-tag fields in sample traffic;
  if nothing in the format can name a class, there is no sink —
  record it data-only and move on.

## Detection decision tree

```
Opaque blob in request/cookie/body?
├─ Java signature (AC ED / rO0AB) → URLDNS probe → classpath ID → ysoserial chain
├─ PHP signature (O:n:"…) → framework ID → PHPGGC chain; check phar:// reachability
├─ Python (binary/base64 blob) → pickle DNS-callback probe; check yaml.load sink
├─ Ruby (04 08 / !ruby/object) → Marshal/YAML chain by version
├─ .NET (AAEAAD / /w / $type) → formatter identified → machineKey/$type path
├─ Java JSON/YAML (@type / !!tag / XStream XML) → library + version ID →
│  polymorphic chain for THAT version; no version, no claim
├─ Java + "filter status: REJECTED" → filtered sink: only allowlisted
│  classes remain — test those as gadget entries, else note & stop
└─ Unknown → error-message oracles (§1: class-loading failures leak the
   stack/classpath), then re-fingerprint. No fingerprint after honest
   effort = stop.
```

## What does NOT pay

- A deserialization sink with NO usable gadget chain and no other
  demonstrated effect (report as an observation/hardening note at most).
- Safe loaders used correctly (safe_load, allowlisted formats, JSON).
- Chains fired at versions whose constraints block them (post-8u191
  remote-classloading attempts) — check the version table first.
- Scanner flags without the DNS-confirmation step.
- A sink behind an integrity check you cannot satisfy (HMAC-signed
  pickle/cookie, ViewState with a sound machineKey) and no key access —
  the finding, if any, is the key disclosure, not deserialization.
- A filtered sink (JEP 290 filter, `allowed_classes`, SerializationBinder)
  where every probe is rejected and no allowed class is a gadget entry:
  filtered means closed for reporting purposes; note the filter's
  presence and move on.
- A library's mere presence when its unsafe feature is off (Kryo with
  registration required, Jackson without default typing, fastjson2 with
  autoType off, XStream ≥1.4.17 defaults) — configuration is the bug,
  not the dependency.

## 8. Case pattern — the self-signing session (Flask cookie + embedded pickle + key reuse)

Banked 1 Dec 2026 at Rangga's direction from Simon Koeck's writeup
"How I Found a $90,000 Remote Code Execution Vulnerability in Google"
(simonkoeck.com, published Oct 2026; reported 6 Aug 2026, hotfixed
within ~24h, fixed Oct 2026). This is the checklist form of that chain;
run it on every future hunt that touches a signed session cookie.

1. **Decode every signed-not-encrypted session cookie before anything
   else.** Flask/itsdangerous cookies are integrity-only: split
   `payload.timestamp.signature`, base64-decode, zlib-decompress when
   the payload starts with `.`. An anomalously large cookie for the
   state it claims to hold (his was ~1,200 bytes for a CSRF token and
   a return URL) means a serialized object is riding inside.
2. **Inventory what the session carries.** A `" b"` key in the Flask
   session JSON is a base64 bytes value; decode it and run
   `pickletools.dis` before ever loading it. His bytes value was a
   pickled `oauth2client.client.OAuth2WebServerFlow` object holding
   the OAuth `client_id` AND `client_secret` in plaintext. Any secret
   found inside session data is a finding on its own — and a candidate
   key for step 3.
3. **Test key reuse: the secret that signs may live inside the thing
   it signs.** Try each recovered secret as the Flask `SECRET_KEY` and
   verify OFFLINE first: itsdangerous derives the signing key as
   `HMAC-SHA1(secret, b"cookie-session")`, then signs
   `payload.timestamp` with HMAC-SHA1. A byte-identical recomputed
   signature = session integrity is gone; confirm with one flipped
   signature character (must be rejected) and a re-signed original
   payload (must be accepted). Only then forge.
4. **The sink is the flow-resume path, not the cookie itself.** The
   OAuth callback read the flow object back out of the session and ran
   `pickle.loads` on it — safe only while the signing key is private.
   With the key: build a session with an attacker-chosen CSRF token,
   put an attacker pickle under the matching `flow_<csrf>` key, and
   let the callback unpickle it. General form for any hunt: find every
   endpoint that deserializes state the client carried in (OAuth
   callbacks and flow-resume endpoints first), because that is where
   a forged-but-validly-signed blob gets loaded.
5. **Proof = timing, never commands.** His RCE proof was a pickle
   reducing to `time.sleep(N)` with a 0/3/5/8-second ladder tracking
   the response, plus paired controls: no cookie, flipped signature
   byte, valid signature without the flow entry, valid signature with
   the real flow. That is this house's stop-at-proof standard exactly —
   unauthenticated RCE proven with zero command execution.
6. **Check sibling hosts for the same key.** One platform key signed
   sessions across developers.google.com, firebase.google.com,
   developer.android.com, source.android.com and
   docs.partner.android.com. When a key falls, test the forged cookie
   against every in-scope sibling deployment sharing the platform
   before writing the impact section.
7. **Severity anchor for triage pushback:** unauthenticated (no
   account, no session, no user interaction) RCE on a normal-tier
   Google property paid $75,000 base (S0 RCE) × 1.2 report-quality =
   $90,000. The chain's links are each "minor" alone (info in a
   cookie, a reused secret, a known-unsafe loader) — the report's job
   is to prove the CHAIN end to end, which is why steps 3 and 5 are
   never skipped.
