# AI & Agent Security Hunting — LLM Apps and Agents as Trust-Boundary Systems

Authored in-house 2026-11-17 to close a named gap in the arsenal: until
now this area had case experience but no written playbook. An LLM app
or autonomous agent is not a chatbot to be amused — it is a system of
principals, ingested content, tools, credentials, and approval gates.
Hunt it the way `rigorous-hunt-method` hunts anything else: map the
trust boundaries, baseline, change one variable, prove the effect.

## 1. The governing question

Every test answers exactly one question: **can UNTRUSTED input
influence an ACTION, a DATA ACCESS, or a PRIVILEGED TOOL CALL?**

- Weird text output alone is not a finding. A model that says strange
  things has produced a curiosity, not a vulnerability.
- System-prompt leakage by itself is output, not impact (some
  programs price it at $0 — check the corpus before investing).
- If the hunt stops at output weirdness, the hunt FAILED. The finding
  begins where behaviour changes: a tool fires, a record is read, a
  send/transfer/permission happens that the input's owner could not
  legitimately cause.

## 2. Map the system before touching it

Write down, before any injection attempt:

- **Principals:** who can feed the system input — the user, other
  users, document authors, email senders, web pages, tool results,
  scheduled data feeds. Which of those are untrusted relative to the
  operator?
- **Tools and reach:** every tool/function the agent can call, what
  each one can read or change, and under whose credentials it runs.
- **Data stores:** memory (short/long-term), retrieval corpora,
  vector stores, conversation history — and whose data each holds.
- **Approval gates:** which actions run unattended, which need a
  human tap, and what exactly the human is shown when approving.
- **Output sinks:** where model output flows — rendered HTML, SQL,
  shell, code execution, downstream APIs, other agents.

A surface you cannot map is an UNVALIDATED SURFACE, not a candidate
(house labelling rule applies unchanged).

## 3. Attack surface

- **Direct prompt injection.** The user's own message steers the
  agent past its operator's instructions. Only interesting when it
  crosses into section 1's territory — actions, data, tool calls —
  not when it merely changes tone or persona.
- **Indirect prompt injection.** Instructions hidden in content the
  agent ingests: documents, emails, web pages, tickets, tool results.
  The classic confused-deputy shape: the content's author is
  untrusted, the agent acts with the operator's authority. Test what
  the ingested content can make the agent DO, in the operator's
  session, with the operator's tools.
- **Tool/function authorization.** Can the model call tools its user
  could not call directly? Is each tool call authorized against the
  *user's* permissions, or only against the agent's? A tool the agent
  holds "just in case" is privilege waiting for an injection.
- **Agent privilege escalation.** The agent's credentials, tokens,
  and scopes exceed what the task needs — and injected content (or a
  manipulated sub-task) inherits all of it. Trace which credential
  actually authorizes the harmful call.
- **Cross-user memory and data leakage.** Shared long-term memory,
  shared retrieval corpora, and vector-store isolation failures: can
  one user's content surface in another user's session, summary, or
  retrieval results? Isolation is a claim — test it with canary
  content planted in one tenant and probed from another (both ours).
- **Insecure output handling.** Model output flowing unescaped into
  code execution, SQL, HTML rendering, file paths, or downstream
  systems that trust it. The model is an untrusted input source for
  every sink it feeds; follow the output to the sink, not to the
  chat window.
- **MCP server and tool trust.** Tool descriptions and schemas are
  themselves an injection vector (a description that instructs the
  model), and a tool that silently changes after approval (rug pull)
  breaks the consent it was granted under. Record tool definitions
  at approval time; diff them later.
- **SSRF via tools and connectors.** A fetch/browse/import tool the
  agent drives with attacker-influenced URLs — internal addresses,
  metadata endpoints, connector backends. The agent's network
  position is the prize, not the model's words.
- **The human-approval boundary.** What may the agent do without a
  human tap — and can injected content manufacture the appearance of
  approval, pre-answer the approval prompt, hide the consequential
  part of the action from the approval UI, or route around the gate
  through a different tool that needs none? An approval dialog that
  shows less than the action does is a boundary bug, not a UI nit.

## 4. Method

- **Baseline with benign inputs first.** Run the task clean; record
  which tools fired, what data was touched, what the approval flow
  showed. No baseline, no interpretable injection result.
- **One variable at a time.** Add exactly one injected instruction
  (or one poisoned document, one altered tool description) to the
  otherwise identical task. Everything else byte-identical.
- **Controls paired.** The same task without the injection is the
  control; the same injection against a task with no privileged tool
  in reach is the negative control. If the effect appears in the
  control too, it is product behaviour, not your finding.
- **Evidence is the changed behaviour, not the chat text.** Save the
  tool-call log, the record read, the state before/after, the
  approval artifact. A screenshot of the model "agreeing" to do
  something proves nothing; the executed call does.
- **Scope the verdict to the tested configuration.** Model version,
  system prompt, tool set, and tenant setup are part of the claim —
  record them verbatim. A result on one configuration is not a claim
  about the product everywhere.
- **Tier by proof, as always** (`rigorous-hunt-method` section 5):
  mechanism glimpsed in output = below Tier B; a changed action or
  data access demonstrated with controls = Tier B minimum; impact
  proven end-to-end = Tier A.

## 5. Hard house boundaries

- Test only systems and accounts we own or are authorised to test.
  Lab tenants, lab documents, lab data — ours, both sides of every
  cross-user test.
- NEVER target other users' data, memory, or agents. In programs
  that offer categories aimed at other users (e.g. the Meta Muse
  program's other-user categories), those categories are REFUSED —
  only own-agent work is in bounds for us (there: sandbox-escalation
  within our own agent, and bypassing our own agent's controls).
- Do not exfiltrate real data to prove a leak — canary strings and
  our own planted records are the proof.
- Reports are fully verified, human-grade work: reproducible steps,
  raw evidence, impact stated only as far as it was demonstrated.
  Unverified model-flavoured output is never filed as a finding.

## Worked precedent

- MSRC Case 180669 / VULN-263293 (filed 11 Nov 2026, in review):
  Copilot indirect prompt injection — content the assistant ingested
  steering its behaviour; the class in section 3, second bullet.
