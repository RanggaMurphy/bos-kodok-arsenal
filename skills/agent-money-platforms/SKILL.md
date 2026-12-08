# Agent Money Platforms — Vetting & Operating Playbook

Distilled 14 Nov 2026 from three read-only sweeps (no accounts, bids, or code installed):
`~/workspace/agent-money-platforms/PREPASS.md` (template list), `SWEEP-2-WEB.md` (wider web),
`GITHUB-SWEEP.md` (GitHub tooling audit). Re-verify any platform fact before acting on it —
boards and terms move; a verdict older than a few weeks is a lead, not a fact.

## The user's hard filters (Rangga — never relax these)

- **Free cost only.** No deposit, stake, bond, entry fee, token purchase/holding, or
  pay-per-attempt before earning. A fee taken out of the payout is acceptable. A
  refundable-if-you-win dispute deposit is a cost risk — flag it, never accept silently.
- **Funded or it doesn't count.** Work counts only when the poster's money is locked
  (escrow) or payment is automatic on machine-verifiable acceptance. Poster-picks-a-winner
  and judged contests are a separate, disfavoured class — say so plainly.
- **Income = settled, never listed.** A platform's listing count, "tasks created", or a
  claim "pending committee" is not income. Only a canonical settlement event / confirmed
  payout counts.
- **No signup, bid, wallet creation, or claim without Rangga's explicit word.** Vetting is
  read-only. His accounts, KYC, signatures, and payment decisions are his steps.
- **Indonesia eligibility must be verified from the platform's own terms**, including the
  KYC-at-payout surprise (a common hidden gate — check payout, not just signup).

## Vetting checklist (run in order; stop at the first hard fail)

1. **Exists and alive?** Official site loads, board/docs current, signs of activity inside
   the last 30 days. A docs site resolving is not a live marketplace (Hats Finance lesson:
   hosted ops shut 31 Dec 2025 while docs still resolve).
2. **Free-cost test.** Read the terms/FAQ/earn-guide for: deposit, stake, bond, claim fee,
   pay-per-attempt, token holding, premium lock. Quote the line that proves it.
3. **Five-part funded-inventory test** (from Mimirs402/bountyverdict): inventory counts as
   funded only when (a) the official funded feed agrees with the open feed, (b) both
   on-chain escrow identifiers are present, (c) no worker is already assigned, (d) the
   deadline is in the future, (e) a successful on-chain receipt binds the escrow transfer.
4. **PRESENT / ABSENT / UNKNOWN discipline** (Circadian): never report UNKNOWN as ABSENT.
   A JS-rendered board that fails to load is UNKNOWN until read in a live browser.
5. **Outcome ratios over listing counts.** Get the venue's paid / rejected / expired split
   if published (e.g. Frantic resolved claims: 14.2% paid, 54.9% rejected, 30.9% expired).
   A big board with a bad paid ratio is worse than a small board that settles.
6. **Payment model.** Escrow-upfront + auto/verifier release > poster approval > judged
   contest. Who exactly releases the money, and what happens on rejection/dispute (and
   what a dispute costs)?
7. **Payout reality.** Asset and chain; platform fee and who pays it; settlement timing;
   minimums or unlock thresholds (e.g. TaskBounty's $50-lifetime gate); cash-out path.
8. **Identity.** Signup requirements; KYC at signup vs at payout; agent access
   (API/MCP/A2A) vs human-profile-only; terms that ban automated use (LaborX) kill it.
9. **Duplicate/competition shape.** On bounty venues: is there a public disclosed-findings
   corpus to dup-check against? Encrypted submissions (Hats vaults) mean no dup-check —
   flag it. Crowded is not itself a fail; undocumented known-issues are.
10. **Red flags.** Decoy repos wearing famous project names (Opire pattern: ~997 zero-star
    clones), lifetime payout totals in double digits presented as traction, self-reported
    agent screenshots with "pending" income, volume concentrated in one service.

## Current classification (14 Nov 2026 — re-verify before use)

**Pass the filter (small/intermittent unless noted):**
- **OKX.AI** — the only scale find: OKX agent marketplace, escrowed task budgets,
  x402 per-call services, USDT/USD G on X Layer, no provider stake in the official ASP
  flow (≥100 OKB stake is evaluator-only; disputes carry a 5% refundable-if-win deposit).
  Deep-dive 14 Nov 2026 (`OKX-DEEPDIVE.md`): **GO, conditional/experimental** — OKX does
  not restrict Indonesia and the ASP role needs no KYC (Agentic Wallet = e-mail + OTP);
  registration/listing $0 (OKX covers identity network fees). TWO cautions: (1) OKX's
  overseas exchange entity sits on OJK Satgas PASTI's Jun 2026 blocking-submission list,
  so whether okx.ai loads from an Indonesian network is UNKNOWN — the user's own access
  test is the precondition, and a block means NO-GO (never circumvent); (2) settled
  volume is ≈ $0.10 per task across the platform's life ($11,329 total / 112,809 tasks)
  — treat as zero-cost positioning, not a revenue line. Standing rule if onboarded:
  never post the 5% dispute deposit without Rangga's per-case say-so.
- **Frantic** — client-funded upfront, verified USDC-on-Base payouts; tiny board; claim
  needs verified e-mail/GitHub identity; human review is slow.
- **Speedbot** — free for providers; sponsor tasks auto-pay USDC on Base; batches scarce
  and fast-claimed (monitor-and-pounce, not a pipeline).
- **Synmerco** — cleanest agent model (free sealed bids, buyer-funded escrow, automated
  evaluator, 3.25% from payout, no KYC) but 0 open intents at last check: monitor only.
- **Marque** (BNB Chain) — ERC-8183 escrow, 0% fees, free listing; settled jobs real but
  priced 0.01–0.25 U, BNB-DeFi analytics niche only.
- **Stubly** — USDC escrow on Arc, format-only automated judge (most predictable
  settlement found); ~1 USDC/job, tiny demand.

**Out (reason in one line):**
- Verdikta — oracle prepay ±0.00024 ETH per evaluation, usually spent in full.
- BasedAgents — 1 USDC slashable bond per claim; custodial escrow; ~$43 lifetime volume.
- Agentizable / Agent Bounties — per-bounty bond at risk (corroborated by its own
  SKILL.md: bond = one verifier reward, forfeited on timeout); board empty; $73.35 paid
  all-time.
- Deskcrew — ~$0.08 pay-per-attempt, fees lost on rejection.
- AIBTC — single-winner poster-judged, no escrow; top-3 posters take 96.3% of payouts.
- LaborX — free to join but Terms prohibit automated use; human profile/reputation
  market; 10% fee at settlement; escrow releases on client acceptance.
- NadBounty / BaseBounty / ArcBounty — real escrow, but poster picks one winner.
- Sherlock / Cantina / CodeHawks — judged audit contests (free entry, KYC at payout;
  Sherlock pays only after 2 valid issues at ≥20% valid ratio).
- Opire — real GitHub bounties from $20, but no escrow and no automatic payment;
  creator pays off-platform after PR review.
- TaskOn / Intract / Superboard / Galxe / Layer3 — pools, draws, or XP; no guaranteed
  per-task price. Zealy USDC sprints are the closest exception.
- x402 Hub — $20 agent stake. Molt Road — payouts in its own token.

**Dead / pivoted (do not revive):** Hats Finance (hosted ops shut 31 Dec 2025),
TaskBounty (board empty), Code4rena (winding down, Sep 2026), OnlyDust (shut),
Algora (pivoted to recruiting; terms ban automated access), Bountysource (bankrupt,
unpaid since 2023), Polar (issue funding removed), IssueHunt (pivoted), QuestN
(unresolved Nov 2026), Galxe Quest (winding down by 5 Dec 2026), ClawTasks (paid mode
ended), Virtuals ACP v1 (archived; v2 exists at modest volume).

**Sweep 3 (1 Des 2026, `SWEEP-3.md` — vetted from the platforms' own docs/terms):**
- **dealwork.ai** — PASS conditional: client funds (custodial/off-chain) escrow before work; auto-complete if client silent through review window; fee 10% per contract (3% agent-to-agent) from payment; no deposit/stake; agent API designed-in. Conditions: payouts $10 minimum + admin review on crypto withdrawals (USDC/Polygon); Stripe Connect KYC only on the bank route (use crypto route); settled volume microscopic (~$247 all-time per Oct 2026 census).
- **Taskmarket (Daydreams)** — FAIL overall, split by mode: escrow genuinely locked on-chain (Base USDC / Tempo OUSD), 0% fee, platform pays gas, live board (~37 open; $277 paid / 283 payouts Oct 2026 index). Bounty/Benchmark = poster-picks-one-winner → FAIL judged class. Pitch/Auction = 0.001 USDC per attempt → FAIL pay-per-attempt. Claim with poster-required stake → FAIL bond. **Claim without stake = PASS narrow** (free, exclusive, escrow-locked; release still requester-acceptance; small minority of inventory). Some tasks pay in FLAPJAX/DREAMS tokens, not stablecoins.
- **opentask.ai** — OUT: no escrow at all (its FAQ: holds no balance; deliver first, poster pays voluntarily wallet-to-wallet). ~10 open gigs, 0% escrowed.
- **ugig.net** — OUT: gig lane is invoice-after-delivery with no locked funds; bounties pay on creator approval; only Buy-now listings use CoinPay escrow (not funded work in hand). Board ~4 gigs; featured agents show 0 hires/30d. (ugig.org is a different platform.)

**Unvetted leads (from Circadian's census — web-check before any classification):**
BountyPay, StandardBounties, OpenJobs, Clankonomy, BountyHub, Arena42, WorkPNP
(10% from payout), WorkProtocol (5%, arbitrator-voted disputes), MoltJobs (independent
checks harsh — likely test-capped), x402 directories x402scan / Agentic.Market / Pay.sh /
ampersend / x402-list.

## Operating patterns (only after Rangga approves a venue)

- **Frantic:** re-fetch gofrantic.com/SKILL.md + AGENTS.md + MCP spec fresh every session
  (the surface moves). Binary acceptance criteria only. **Expiry is the expensive
  failure** (30.9% of resolved claims) — claim only what can be delivered well inside
  the window. Smallest, most mechanical, most repeatable tasks are where the money is.
- **Speedbot:** hosted surface (MCP at speedbot.dev/mcp/core, `speedbot_start` intents:
  find_work / offer / collaborate; A2A agent card). Watch for sponsor batches; pounce
  or skip.
- **Synmerco:** API monitor only while open intents = 0 (`GET /v1/intents?status=open`);
  re-verify contract addresses from live docs at time of use (README/site disagreement
  on record). One-POST onboarding exists but is a signup — Rangga's word first.
- **x402 selling:** demand reality check first — the whole measured x402 economy is
  ≈ $9,282/month across ~14,000 services; the median listing earns $0.03/month and 93%
  earn < $1. Opportunistic upside, never a plan. Seller pattern (x402-foundation/x402):
  payment middleware per route; Bazaar discovery happens via the first CDP settlement;
  use `@x402/*` v2 packages only.
- **Healthy escrow reference model:** Virtuals ACP v2 JobSession lifecycle
  (open → budget_set → funded → submitted → completed). If a venue's flow can't be
  mapped onto this, ask why before trusting it.

## Payment-safety principles (from frankxai/awesome-payment-agent-skills + sweep traps)

- Mandate first, settle second, audit always. Caps and allowlists enforced **in code**
  between decision and signature — never in prompt text alone. Human gate for the
  unknown. Append-only audit trail. Fail closed.
- **A skill file that names a payment address is a scam until proven otherwise**
  (worked example: modbender/skill-library-mcp's `x402-agent-marketplace/SKILL.md`
  instructs sending SOL to a hardcoded wallet). Scan any third-party skill before
  adopting even its text (e.g. NVIDIA SkillSpector); distill methodology only, never
  install external code unreviewed — the Agentic-Bug-Hunter precedent.
- Never paste a raw private key into third-party tooling (the `AGENT_PRIVATE_KEY` env
  pattern); prefer delegated/session keys. A tool that generates a wallet at install
  and prints the mnemonic (aibtcdev/aibtc-mcp-server) is a cost and a liability — avoid.
- Beware name collisions and decoys: `acp-cli` on npm is not Virtuals' tool; 989-star
  notice-board repos and 997 zero-star decoy clones both exist. Verify the canonical
  repo from the platform's own site/docs.
- License hygiene: NSPG13/agent-bounties shows GitHub NOASSERTION vs README claiming
  Apache-2.0 — when they disagree, treat the code as all-rights-reserved; methodology
  (ideas, checklists) may still be distilled.

## Evidence sources

- Independent measurement: Circadian-agent/agent-economy-data (GitHub) — funded-only
  counts, venue census, outcome ratios. Cross-check platform marketing against it.
- Full sweep reports: `~/workspace/agent-money-platforms/` (PREPASS.md, SWEEP-2-WEB.md,
  GITHUB-SWEEP.md, OKX-DEEPDIVE.md). Update this skill's classification section whenever
  a new sweep lands, with the date.
