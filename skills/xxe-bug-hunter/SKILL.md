---
name: xxe-bug-hunter
description: Use when hunting or verifying XML External Entity (XXE) vulnerabilities in authorized bug-bounty scope: raw XML/SOAP endpoints, JSON endpoints that tolerate an XML Content-Type, SAML assertions and metadata, and XML-carrying file uploads (SVG, DOCX/XLSX/PPTX, ODT, RSS/OPML, KML). Covers the safe confirmation ladder (internal-entity differential → OOB callback → one minimal impact primitive), blind XXE by out-of-band exfiltration, error-based extraction, local-DTD repurposing when egress is blocked, parser-default reality by language, and the escalation ladder file-read → SSRF → internal services. Trigger on "XXE", "XML external entity", "DOCTYPE", "DTD", "XInclude", "SVG upload", "SOAP", "SAML XXE", "docx upload parser".
---

# XXE Bug Hunting

Methodology rewritten in our own words from sources read first-hand on
2026-11-14 (see `~/workspace/custom-skills/ADOPTIONS.md`, Round 3c;
deepened same day in Round 3e — encoding/filter evasion from Egorov's
primary "Evil XML" write-up, the XSLT sibling surface, and CVE record
verification for the Tika case in §8):
PortSwigger Web Security Academy (XXE + blind XXE), the OWASP XXE
Prevention Cheat Sheet (parser defaults are the defensive mirror of
where the bug lives), and the PayloadsAllTheThings XXE taxonomy
(consulted as a technique index — no payload corpus imported, per the
house ledger rule for that repo). Trigger for this skill: a circulating
$10,000 payout screenshot whose chain was XXE → internal Redis →
session data. The parser bug was ordinary; the chain was the money.
That is the whole lesson of this skill: **hunt the rungs, not the
entity.**

## House discipline — confirmation ladder

Climb in order; do not skip rungs, do not claim a rung you have not
stood on.

1. **Map the XML surface** (table in §1), including the hidden forms:
   Content-Type conversion and file-format carriers. No XML reaches a
   parser = no XXE; stop there.
2. **Internal-entity differential.** Define a plain internal entity
   (`<!ENTITY example "Doe">`) and reference it in a field that is
   reflected. Expansion proves the parser processes DTDs. Zero external
   calls, zero risk — and a negative here usually ends the pass.
3. **OOB confirmation.** External entity pointing at OUR canary:
   DNS-only first, then HTTP. If general entities are blocked, retry
   with a parameter entity (`%`) referenced inside the DTD — parsers
   and filters that stop `&xxe;` often still resolve `%xxe;`.
4. **One minimal impact primitive.** Reflected file read starts with a
   harmless known file (`/etc/hostname`, never `/etc/passwd` first on
   production), or a two-way SSRF to our own server. For blind cases,
   the OOB/error/local-DTD routes in §4.
5. **Escalation is claimed rung by rung** (§5), each with its own
   evidence. An OOB DNS hit is blind XXE — it is not "file read" and
   it is never "RCE".
6. **DoS variants are never fired.** Billion Laughs / quadratic blowup
   / parameter-laugh payloads appear in the literature and are
   excluded by nearly every program and by house rules. Their
   existence is noted; they are not a confirmation step.
7. Out of scope = not tested. XXE probes make the *server* fetch
   things; that is exactly why scope discipline (§1 of the prepass
   skill) gates every step.

## 1. Attack surface — where XML actually enters

| Surface | Notes |
|---|---|
| Raw XML / SOAP endpoints | The obvious case. Test every data node individually; any reflected node can carry the entity. SOAP bodies that reject a raw DOCTYPE sometimes accept it inside CDATA-wrapped fields. |
| JSON endpoint + Content-Type swap | Many frameworks parse the body per Content-Type. Re-encode the JSON as XML under `application/xml` / `text/xml` (one root element, data converted too). A SAXParseException in the error is a parser fingerprint, not a failure. (Rantasaari 2015.) |
| File uploads: SVG | SVG *is* XML. Even "image" pipelines that expect PNG/JPEG may route SVG to an XML parser; reflection may appear in rendered text, thumbnails, or error output. |
| File uploads: OOXML/ODF | DOCX/XLSX/PPTX/ODT are ZIPs of XML. Inject into `[Content_Types].xml`, `_rels/.rels`, `word/document.xml`, `xl/workbook.xml`, `xl/sharedStrings.xml`; rebuild with `zip -u` (7z recompression breaks the signature for many parsers). A remote-DTD payload means one built file can serve every later read. Tools exist (oxml_xxe, docem) but hand-built files are auditable — prefer them. |
| Feeds & data import | RSS/Atom/OPML importers, KML/GPX, config-file import, plist, "import from URL" (the URL variant is also an SSRF surface). |
| SAML | Assertions and SP/IdP metadata are XML parsed pre-authentication — the highest-value XXE surface in identity. Cross-reference the `identity-sso-bug-hunter` skill; see §6. |
| Server-side embedding → XInclude | When user data is placed *into* a server-built XML document (e.g. a back-end SOAP request), you cannot control the DOCTYPE — but an `xi:include parse="text" href="file:///…"` inside a data value works if XInclude processing is on. XInclude is a separate parser switch from entity resolution; a parser hardened against entities may still process it. |
| Document pipelines | Anything that extracts text/metadata from documents (Apache Tika class), converts formats (LibreOffice), or rasterizes SVG sits on an XML parser — the upload need not "be XML" from the UI's point of view. |
| XSLT pipelines | Where the app transforms XML with a stylesheet — or worse, accepts a stylesheet — the XSLT processor is a second XML engine beside the parser, with its own fetch and code primitives. See §5 rung 5. |

## 2. Parser reality — who is actually vulnerable

XXE is a defaults bug (CWE-611; OWASP Top 10 2017 A4, folded into
Security Misconfiguration in 2021). Priors by stack:

- **Java — highest prior.** Per OWASP, most Java XML parsers enable
  XXE by default; the app must explicitly set
  `disallow-doctype-decl` or disable external general + parameter
  entities + external DTD loading, per factory (DocumentBuilderFactory,
  SAXParserFactory, dom4j SAXReader, JDOM SAXBuilder, StAX
  XMLInputFactory, TransformerFactory, JAXB-via-SAX-source).
  Error strings leak the stack (`java.io.FileNotFoundException`,
  SAXParseException) — fingerprint gold.
- **libxml2-based (PHP, Ruby Nokogiri, Python lxml, C).** libxml2 ≥ 2.9
  does not substitute external entities by default — but the flags
  `XML_PARSE_NOENT` / `LIBXML_NOENT` and `XML_PARSE_DTDLOAD` re-enable
  the dangerous behaviour, and code sets them casually. PHP < 8 needed
  `libxml_disable_entity_loader()`; PHP ≥ 8 defaults it off. Python
  stdlib parsers do not resolve external file entities (still not
  "safe XML" overall); lxml with `resolve_entities=True` is the risky
  configuration.
- **.NET.** Framework ≥ 4.5.2 made `XmlDocument`/`XmlTextReader` safe
  by default; older code, explicit `XmlResolver` assignment, or
  `DtdProcessing.Parse` reopens it.
- **Go** `encoding/xml` does not process external entities — do not
  spend probes there.
- One hardening gap covers all stacks: **XInclude** and external
  schema/stylesheet access are separate switches from entity
  resolution; a fix that only blocks `<!ENTITY` may leave both open.

## 3. Detection — the safe order

1. Internal-entity reflection differential (§ladder step 2).
2. External entity → our canary, DNS then HTTP. A DNS hit alone proves
   resolution; an HTTP hit proves fetch + follow-through.
3. Parameter-entity variant when step 2 is silent but step 1 passed.
4. If values are reflected: entity = `file:///etc/hostname` (Linux) or
   a known benign path; only then a config-shaped target (§5).
   Windows paths differ (`file:///c:/windows/win.ini` class).
5. PHP targets: `php://filter/convert.base64-encode/resource=<file>`
   retrieves source files that plain `file://` would execute/render
   instead of disclose.
6. Nothing reflected and no callback: go blind (§4). Silence after all
   of §4 = negative-clean cell; record it and move on.

Filter evasion — when a probe dies at inspection, not at the parser
(use sparingly, only in scope, and only after the ladder shows a live
parser behind the filter; these tricks smuggle a real XXE past a
string-matching layer — they create nothing on a hardened parser):

- **Encoding is the parser's first decision, and filters rarely make
  it.** Per the XML spec a parser detects encoding four ways: external
  protocol info (HTTP charset), the BOM, the first-bytes pattern
  (`3C 3F 78 6D` vs `00 3C 00 3F`), and the XML declaration. A WAF that
  greps the UTF-8 byte stream for `<!DOCTYPE` / `<!ENTITY` is blind to
  the identical document re-encoded as UTF-16BE/LE (`iconv -t
  UTF-16BE`); every conforming parser must still read it. This was a
  winning solution in the PHDays WAF Bypass contest (2016).
- **Two encodings in one document (Egorov, "Evil XML", 2017 —
  primary source read first-hand).** The declaration is written in
  ASCII but names UTF-16BE; the parser switches encoding the moment it
  has read the declaration, so the rest of the document is genuinely
  UTF-16BE. Switch-point differs by parser: Xerces2 switches after
  the full `?>`, libxml2 switches immediately after the encoding
  attribute value (so on libxml2 even the closing `?>` must already be
  UTF-16). No WAF the author found parses such mixed documents —
  inspection sees one encoding, the parser executes the other.
- **Keyword and placement games.** `PUBLIC` identifiers behave
  near-identically to `SYSTEM` on many parsers while dodging
  SYSTEM-keyed rules; moving the declarations into an external DTD we
  host means the request body contains no `<!ENTITY` string at all
  (which is also the §4(a) blind shape — one construction, two jobs).

## 4. Blind XXE — three extraction routes

**(a) Out-of-band exfiltration via hosted malicious DTD.** The in-band
payload only declares a parameter entity pointing at OUR `.dtd`. The
hosted DTD does the work: load the target file into a parameter
entity, use the `%eval;` pattern to dynamically declare a second
entity whose SYSTEM identifier is our URL with the file content in the
query string, then reference it. Limits, honestly: file contents with
newlines or URL-illegal characters break the request on many parsers
(start with `/etc/hostname`); the FTP variant of the callback carries
larger/uglier contents than HTTP.

**(b) Error-based extraction.** Same `%eval;` construction, but the
second entity points at `file:///nonexistent/<content>` — the parser's
FileNotFound error echoes the path, i.e. the file's contents, into the
response when the app surfaces parse errors. Requires verbose errors;
a Java stack in the error is the tell that this route is open.

**(c) Local-DTD repurposing — when egress is fully blocked.** No
external DTD can be fetched, so borrow one already on the server's
disk. Mechanics (Sharoglazov 2018; PortSwigger top-10 techniques #7 of
2018): the XML spec forbids nesting parameter entities inside an
internal DTD subset — *unless* the entity being redefined was declared
in an external DTD. Load a local DTD file as an external parameter
entity, redefine one of its existing parameter entities to contain the
error-based payload, and the restriction lifts. Enumeration is easy
when errors are visible: referencing a missing local DTD errors
differently from a present one. Known carriers: Linux
`/usr/share/xml/fontconfig/fonts.dtd` (entity `% constant`),
`/usr/share/yelp/dtd/docbookx.dtd`; Windows
`C:\Windows\System32\wbem\xml\cim20.dtd` (entity `% SuperClass`).
GoSecure's dtd-finder automates the catalogue; the manual differential
is the confirmation. One more carrier worth the list on Java servers:
the Xalan jar's bundled `XSLTInfo.properties` DTD
(`/usr/share/java/xalan2.jar!/org/apache/xalan/res/XSLTInfo.properties`).

## 5. Escalation ladder — where the money is

1. **File read.** Priority targets after the harmless proof file:
   application config (`.env`, `web.config`, application properties),
   then source of the parsing endpoint, then credential files. Read
   the minimum that proves the class of data; bulk exfiltration is
   never the proof.
2. **SSRF.** Entity = internal URL. Two-way if the response reflects;
   blind otherwise (timing/port-state differentials are the weak
   oracle — label them as such). Cloud metadata
   (`169.254.169.254`) is the classic high rung: if IAM credentials
   come back, the finding is critical and the report leads with them.
3. **Internal services.** The parser host's network position is the
   prize: internal admin panels, session stores, Redis-class services
   fronted over HTTP. Be precise in claims — classic XXE speaks
   file/HTTP(S)/FTP (plus `jar:`/`netdoc:` on some Java stacks); if a
   raw-TCP service was reached, name the actual intermediary primitive
   that got you there. Overclaiming the last hop is how good findings
   die in triage.
4. **PHP wrappers / Java jar:** — source disclosure and, on legacy
   stacks, worse. Same rule: claim the rung you stood on.
5. **The XSLT co-processor.** If the pipeline transforms with XSLT,
   probe the processor separately from the parser: fingerprint with
   `system-property('xsl:vendor')` / `('xsl:version')` where output
   reflects. Primitives, in climbing order: `document()` fetches
   external XML by URI mid-transform (a built-in SSRF/file-read that
   entity hardening does not switch off — the stylesheet analogue of
   the XInclude gap in §2); XSLT 2.0 `unparsed-text()` reads files
   directly; EXSLT extension elements can *write* files (a stylesheet
   upload that can write into the webroot is RCE with one extra hop —
   demonstrated end-to-end in the HackTheBox "conversor" lab);
   extension *functions* are the top rung — PHP/libxslt `php:function`
   reaches arbitrary PHP functions including `system` when the
   processor's security prefs allow it, and Xalan's Java extensions
   were default-reachable until JDK 15 flipped
   `jdk.xml.enableExtensionFunctions` to false by default. The lesson
   generalises: on any XML pipeline, processor configuration is a
   security boundary separate from parser configuration — a target
   can be XXE-clean and XSLT-wide-open.

## 6. SAML — the identity cross-over

SAML parsers consume attacker-controlled XML *before* authentication,
often with several different libraries in one flow (assertion parse,
metadata import, logout requests). XXE has been demonstrated against
SAML interfaces since Mainka's 2014 work and as blind OOB by Melia
(2017). In an SSO pass, run the §3 ladder against every XML the IdP/SP
accepts from an unauthenticated client — but sequence it with the
signature-wrapping cells in `identity-sso-bug-hunter`: a parser that
resists XXE may still fall to wrapping, and vice versa. Do not let one
negative close the other lane.

## 7. What does NOT pay

- **Billion Laughs / entity-expansion DoS.** Excluded by most programs,
  banned by house rules on production regardless.
- **DOCTYPE accepted, nothing resolves.** No entity expansion, no
  callback = parser is configured; a "accepts XML" observation is not
  a finding.
- **Self-only effects.** Payload that only errors your own request with
  no data, no callback, no differential.
- **Callback with no continuation.** A bare DNS hit *is* a reportable
  blind XXE on many programs, but frame it as exactly that — do not
  dress it as file read. If §4's routes all fail, the honest severity
  is the SSRF-to-nowhere rung, priced accordingly.

## 8. Verified cases (only these may be cited)

- **Google production servers (2014).** Detectify researchers got read
  access on Google production servers via XXE in an XML-uploading
  product (the Toolbar button gallery; $10,000 per the Infosecurity
  Institute's case summary).
- **Facebook OpenID (2014).** Reginaldo Silva's XXE in Facebook's
  OpenID handling escalated from `/etc/passwd` to OOB file
  exfiltration toward internal services; $33,500 — Facebook's largest
  bounty at the time. Corroborated by two independent secondary
  sources read in this pass.
- **Uber blind OOB XXE (2016).** Raghav Bisht: blind out-of-band XXE
  across 26+ Uber domains — the canonical proof that blind ≠ minor.
- **Apache Tika CVE-2025-66516 (VERIFIED against the CVE record /
  NVD data in Round 3e).** XXE via a crafted XFA form embedded in a
  PDF; the flawed code lives in tika-core — affected: tika-core
  1.13–3.2.1, tika-pdf-module 2.0.0–3.2.1, tika-parsers 1.13–1.28.5;
  CVSS v4.0 10.0 / v3.1 9.8; disclosed 2025-12-04; fixed in 3.2.2.
  It expands CVE-2025-54988 with the trap that made it famous:
  upgrading only the PDF module does NOT fix it, because the fix had
  to land in core. Tika hides downstream everywhere (e.g.
  Elasticsearch ingest-attachment, CRM/search products), so any
  in-scope pipeline that extracts text from uploaded PDFs is a
  Tika-shaped target until fingerprinted otherwise — §1's "document
  pipelines" row with a name and a version range. (Feeds the N-day
  mode in `bounty-recon`.)
- **Still secondary (do not cite until its primary advisory is
  read):** SysAid on-prem CVE-2025-2775/2776 — pre-auth XXE chained
  to admin takeover/RCE per a vendor roundup.
- **The trigger screenshot (Nov 2026)** — XXE → internal Redis →
  session data, $10,000, program unnamed and origin unverified. It is
  this skill's motivation, filed here so nobody later cites it as a
  verified case.

## 9. Reporting

Follow `bounty-report-triage`: title = class + surface + proven rung
("Blind XXE in SAML metadata import — OOB exfiltration of server
files", not "XXE found"). Evidence pack: the internal-entity
differential pair, canary logs (timestamped DNS+HTTP), the minimal
impact artifact, and the escalation evidence per rung claimed. CVSS
honesty: reflected config/credential read, SSRF-to-metadata, and
DNS-only blind are three different scores — pick the one the evidence
supports, because triagers for this class know the ladder cold.
