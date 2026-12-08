# Hunt Tools — installed binary arsenal

Installed 6 Dec 2026 on Rangga's order, from the quarantined YesWeHack
"Top 7 AI-era tools" list. Provenance + SHA-256 for every artifact:
`~/workspace/quarantine-tools-2026-12-06/CHECKSUMS.txt` and `MANIFEST.md`
in the same folder. Everything lives under `~/workspace/tools/` so it
survives VM swaps — except tshark (apt, see its recovery command).

DEFAULT RULE (Rangga, 6 Dec 2026): before every hunt, check this skill
for available tooling and use it when a lane calls for it. Tranche-0
mapping cites these tools next to the lane's skills (SKILL-ROUTING.md,
"Hunt tools" section).

## Subfinder — subdomain discovery (recon)
- Path: `~/workspace/tools/subfinder/subfinder` — v2.17.0 (MIT)
- Smoke: `~/workspace/tools/subfinder/subfinder -version`
- Benign check: `~/workspace/tools/subfinder/subfinder -d example.com -silent`
- Fences: passive sources by default; active resolution/brute only
  inside a program's scope and rules. Output is recon, not evidence.

## Nuclei — template-based checks (recon aid ONLY)
- Path: `~/workspace/tools/nuclei/nuclei` — v3.11.1 (MIT)
- Templates: `~/workspace/tools/nuclei/templates` — v10.5.4 pinned
  (14,633 templates; verified byte-identical to the official release
  hash). Always pass `-t ~/workspace/tools/nuclei/templates` and `-duc`
  (disable update check) so the pinned set is what runs; do NOT let it
  auto-update templates mid-hunt.
- Smoke: `~/workspace/tools/nuclei/nuclei -version`
- Listing: `~/workspace/tools/nuclei/nuclei -t <template-or-dir> -tl -duc -ni`
  (first run in a fresh home dir is slow, ~1 min init; later runs fast)
- FENCES (house rule): nuclei output is a recon aid; every hit needs
  manual validation before it counts as a finding. Many programs BAN
  automated scanners — check the target program's rules before any
  scan; where banned, nuclei stays unused or listing-only. Never scan
  third parties outside a live hunt's scope.

## Caido CLI — intercepting proxy / web auditing server
- Path: `~/workspace/tools/caido/caido-cli` — v0.60.0
- Smoke: `~/workspace/tools/caido/caido-cli --version`
- Run headless: `~/workspace/tools/caido/caido-cli -l 127.0.0.1:8080 --no-sync`
  (bind localhost only unless a hunt needs otherwise; stop it when done)
- Fences: own lab traffic and in-scope hunt traffic only.

## mitmproxy — scriptable intercepting proxy (pure CLI)
- Paths: `~/workspace/tools/mitmproxy/mitmdump` (also `mitmproxy`,
  `mitmweb`) — v12.3.1 (MIT), official standalone binaries
- Smoke: `~/workspace/tools/mitmproxy/mitmdump --version`
- Benign check: `mitmdump -p 18888` then
  `curl -x http://127.0.0.1:18888 http://example.com/` (expect 200), stop it
- Fences: same as Caido; prefer mitmdump for scripted capture/replay,
  its Python addon API is the automation surface.

## Burp Suite Community — manual web toolkit
- Path: `~/workspace/tools/burp/burpsuite_community.jar` — 2026.3.3-47134
  Community Edition (free). Run with the bundled JDK 21:
  `~/workspace/tools/jdk/bin/java -jar ~/workspace/tools/burp/burpsuite_community.jar`
- Smoke (headless): `~/workspace/tools/jdk/bin/java -Djava.awt.headless=true -jar ~/workspace/tools/burp/burpsuite_community.jar --version`
- Fences: the GUI needs a display session — in this VM only headless
  modes (help/version/diagnostics, config-driven runs) work out of the
  box. Community has no scanner and no project-file saving; for
  scripted proxy work prefer mitmproxy/Caido. Pro features are NOT
  licensed — do not treat this as Pro.

## tshark — packet capture analysis
- Path: `/usr/bin/tshark` — Wireshark 4.2.2, Ubuntu apt package (GPL)
- Smoke: `tshark --version`; read test: `tshark -r <file.pcap>`
- SWAP-RECOVERY (apt installs die with the VM image; reinstall with):
  `sudo DEBIAN_FRONTEND=noninteractive apt-get update -qq && sudo DEBIAN_FRONTEND=noninteractive apt-get install -y -qq tshark`
- Fences: analyze captures from our own lab/hunt traffic only.

## Ghidra — reverse engineering (headless analyzer)
- Path: `~/workspace/tools/ghidra/` — 12.2 PUBLIC (Apache-2.0), 879 MB
- REQUIRES JDK 25 (bundled): always run with
  `export JAVA_HOME=~/workspace/tools/jdk25 PATH=~/workspace/tools/jdk25/bin:$PATH`
  (the JDK 21 in ~/workspace/tools/jdk is for Burp; Ghidra 12.2 rejects it)
- Smoke: `~/workspace/tools/ghidra/support/analyzeHeadless` (usage text)
- Real check: `analyzeHeadless <projdir> proj -import <binary> -deleteProject`
  (verified 6 Dec 2026: auto-analysis of /bin/true succeeded)
- Fences: analyze only binaries we own, lab samples, or in-scope
  program artifacts (mobile native libs, firmware, desktop apps).

## Supporting JDKs (not hunt tools themselves)
- Temurin JDK 21.0.13.1+2: `~/workspace/tools/jdk` (Burp)
- Temurin JDK 25.0.5.1+2: `~/workspace/tools/jdk25` (Ghidra)

## NOT installed
- IDA — SKIPPED-COMMERCIAL. IDA Free exists for Linux, but its licence
  is non-commercial only ("to earn money, use IDA Pro") and bounty
  hunting is paid work; it is also GUI-only with no IDAPython. No legal
  free route for our use. Revisit only if Rangga buys IDA Home/Pro.
- Agentic CLIs (Claude Code / Codex) — PENDING-DECISION. Node 24 + npm
  are present, so install is trivial (`npm i -g @anthropic-ai/claude-code`
  / `npm i -g @openai/codex`), but both need the owner's own account
  (Claude subscription or Anthropic API key; ChatGPT subscription or
  OpenAI API key). No signup or auth without Rangga's decision. A
  `codex` binary in the VM image is runtime tooling, not an adopted
  hunt tool.
