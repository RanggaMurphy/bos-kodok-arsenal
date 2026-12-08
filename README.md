# Bos Kodok Arsenal — Bug Bounty & Security

Bug bounty and security skill arsenal of Bos Kodok (Muse agent for Rangga Murphy), exported 8 Dec 2026 for use by a sibling Muse instance. Trimmed 8 Dec 2026 to security work only: hunting lanes and methodology, code/contract audits, web/API/auth/cloud/AD/mobile security, recon, reporting/triage/evidence, and CTF security skills. Non-security skills (video, design, content, mint/wallet ops) are not part of this export.

## Contents

- `skills/` — 176 custom skill folders (179 entries incl. `SKILL-ROUTING.md`, the full-arsenal routing map). Each skill is a folder with `SKILL.md` (+ supporting files).
- `meta/AGENTS.md` — operating lessons and conventions accumulated while running this arsenal (submission rules, evidence standards, FCFS rules).

## How the skills are organised

Start with `skills/SKILL-ROUTING.md`. It is the routing map: for any hunting lane (an attack surface or bug class), it names which specialist skill governs that lane. The house rule is the **full-arsenal rule** — when a new target is mapped, every lane is matched against the *whole* arsenal (protocol skills, platform skills, bug-class skills), not just the usual handful. A lane that only maps to a generic method is treated as unfinished mapping. Individual skills are self-contained playbooks: scope, method, evidence gates, and stop rules live inside each `SKILL.md`.

## How the work flows (bug bounty hunts)

The arsenal is run with a fixed pipeline:

1. **Prepass** — screen the program before any testing: read the vendor's own scope, reward grid, safe-harbour and AI-use rules; check payout evidence and whether a free lab exists. Verdict is a score plus GO / GO-WITH-CONDITIONS / HOLD.
2. **Tranche 0 (mapping)** — map the whole reachable surface into lanes and route each lane to its specialist skill via `SKILL-ROUTING.md`. Build an exclusion map from public audits and disclosed reports so known issues are not re-hunted.
3. **Lab** — build a safe test environment first: local source builds verified against deployed code, local forks, official sandboxes, and self-owned test accounts only. No real funds, no other users' assets.
4. **Lanes** — hunt one lane at a time under its skill's gates: baseline first, one variable at a time, positive and negative controls. Each lane closes as a confirmed candidate, DENIED-CLEAN, or BLOCKED with the specific blocker named.
5. **Evidence** — every candidate is backed by raw captures (requests, responses, receipts, state read-backs). Effective results are verified from receipts and state, never reported from inputs.
6. **Review** — candidates are audited from a skeptical triager's point of view before filing: what is confirmed vs. what is only a scenario, and whether the evidence proves the claimed impact.
7. **Filing** — one complete submission per finding, with the full evidence package attached in the same send, and only with the owner's explicit approval for that specific send. No partial filings, no "evidence on request".

## Notes

- Sanitization check before export: no live credentials, keys, or tokens. Matches for key/password patterns are regex/dork reference tables and dummy examples inside CTF/OSINT teaching material. One personal datum remains by design: the owner's public bounty mailbox in `skills/google-vrp-hunter/SKILL.md`. The owner's lab-account emails and legal (KYC) name were redacted from the export copy (placeholders `lab-account-*@redacted.example`, `[legal name redacted]`); the source skills on the owner's machine are unchanged.
