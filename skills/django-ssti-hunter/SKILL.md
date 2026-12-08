---
name: django-ssti-hunter
description: Hunting skill for Django server-side template injection and its escalation to RCE via template-context bridge objects (pathlib.Path, generators, sys.modules, gc) and eval-on-stored-data. Built from Simon Koeck's Google Formbox chain (VRP $75,000, 2026). Use on any Django target where user input is re-rendered — validation error pages, form builders, preview/render features, custom template tag libraries — and whenever a confirmed SSTI needs a disciplined escalation path with proof and stop rules.
sources: simonkoeck_writeup_2026
report_count: 1
---

# Django SSTI Hunting — Detection, Escalation, Stop Rules

Anchor case: Google Formbox (services.google.com/fb/), reported 31 Aug 2026, $75,000,
fixed 26 Nov 2026. Full pattern card:
`~/workspace/research_notes/django-ssti-formbox-chain-pattern.md`. Read it before a run.

## When this lane opens

- Target fingerprints as Django (error pages, `csrfmiddlewaretoken`, `|add:`-style
  filter behaviour, Django headers) AND user input is re-rendered somewhere: form
  validation error pages, template/preview features, email or page builders, report
  generators, CMS form tools.
- Recon hint from the anchor case: CSP headers on sibling properties list form
  backends (`form-action`, `connect-src`). Obscure first-party form services are
  high-value because nobody watches them.

## Detection (one variable at a time)

1. Baseline first: capture the clean response of the reflection point. Differential
   probing (nonexistent resource vs missing parameter vs live resource) to learn the
   route shape before injecting anything.
2. Probe with Django-specific arithmetic: `{{ 6|add:7 }}` must return `13`.
   Generic `{{7*7}}` returning `49` is suggestive but not Django proof; the filter
   syntax is the fingerprint. Control: a plain string of the same length must return
   unchanged, and HTML metacharacters returning escaped says nothing either way —
   escaping output does not stop template compilation.
3. If quotes are escaped and strings cannot be written, look for the second render:
   custom tag libraries shipped by the app (any `{% load ... %}` the app registers),
   "render as template" helpers, or a parameter that is not a form field but is still
   reachable through the context (`form.data.<param>` in the anchor case). One field
   loads the library and points the tag at a second field's raw value.

## Escalation ladder (climb only with a confirmed rung below)

1. **Context inventory.** Enumerate what the template can see. Django blocks names
   starting with `_` and methods flagged `alters_data`; everything else resolves,
   and zero-argument methods are called automatically. Targets of interest:
   filesystem objects (`Path`, file objects), ORM/model records, engine/renderer
   objects, settings. No bridge object in context = the chain stops here; report
   the SSTI at its proven impact.
2. **File read via Path.** `parents`, `iterdir`, `read_text` on a reachable `Path`
   give directory listing and file contents, bypassing the `{% include %}` loader's
   path restrictions because the object is used directly. Read the app's own source:
   it decides the rest of the chain (eval sinks, embedded credentials, client setup).
3. **Cross-record read via ORM objects.** A live model record's query methods
   (`all()`) reach other records without their access checks. Presence checks for
   secret-bearing fields only; do not harvest other tenants' data.
4. **Generator bridge to sys.modules.** Any context callable returning a generator
   exposes `gi_frame` → `f_globals` → the defining module's globals. From pathlib's
   globals: `sys` → `sys.modules` → every loaded module, including app clients and
   `gc`. All documented Python behaviour; no underscore names involved.
5. **Credential identification.** Force a credential refresh without changing data
   (transaction begin + rollback in the anchor case), then search `gc.get_objects()`
   for live credential objects and validate candidates against the vendor's
   token-info endpoint. Stop at scope identification: record the permission set,
   do not use the credential beyond the one write the proof needs.
6. **RCE finisher: eval on stored data.** If source review shows a stored field
   passed to `eval()`/`exec()` (or stored strings compiled as templates), write
   access to that store is code execution. Proof payload rules:
   - Single expression only (lambda + tuple sequencing), because `eval` takes one.
   - Random resource name, verified absent before insertion.
   - Payload deletes its own store entry and cache entry first, so it runs once.
   - Output channel is the app's own rendering (marker fields carrying uid/gid/pid/
     hostname/version), hex-encoded where rendering would mangle it.
   - Harness `finally` block re-checks and deletes the entry if it still exists.

## Judgment gates

- **GO** to the next rung only when the current rung is proven by raw response
  evidence (returned values, not status codes alone).
- **HOLD** when the context inventory is unknown: blind SSTI gets read primitives
  first (timing or error differentials), never a guessed RCE payload.
- **CLOSE** the lane when: no reflection point re-renders input after the full
  surface pass; SSTI confirmed but context holds no bridge object and no stored-data
  eval sink exists (file the SSTI at proven impact instead); or the only escalation
  left would touch other tenants' real data or internal services.

## Hard stop rules

- Code execution proof ends the hunt: self-deleting single-run marker, process facts
  only. No internal RPC, no persistence, no lateral movement, no second run "for a
  better screenshot".
- Credentials found in source or memory are reported by scope and permission count,
  never exercised beyond the proof's single write, never copied into the report body.
- Other tenants' records: field-presence checks only, exactly as far as needed to
  state the impact honestly.

## Filing notes

- Separate the four root causes (input compiled as template; powerful objects in
  context; eval on stored data; broad reachable credentials) — triage reads chains
  better as separable defects with one demonstrated path.
- Severity anchored to the credential's actual permission set, not the tier of the
  surface the bug was reached through (Google rated the anchor T2 for exactly this
  reason, despite a Tier 1 entry point).
